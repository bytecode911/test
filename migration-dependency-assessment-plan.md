# Spring Boot 2.3.x/Java 8-11 → 3.5.7/Java 17 — Full Dependency Assessment & Agentic Rollout Plan

## 1. Objective
Extend the assessor backlog agent from "consuming service only" to a full org-wide graph — upstream, downstream, and shared libs — so story points reflect real blocking dependencies, not just each repo's own code.

## 2. Dependency Graph Scope
- **Nodes**: every repo/artifact — consuming services, internal shared libs, third-party libs
- **Edges**: *resolved* depends-on (not just what's declared in pom.xml/build.gradle)
- **Node attributes**: current Java/Boot version, javax vs jakarta exposure, readiness status (`READY` / `IN_PROGRESS` / `NOT_STARTED` / `NO_PATH`), fan-in (# downstream), fan-out (# upstream)

## 3. Tool Stack & Setup

### 3.1 Resolved dependency extraction
Don't parse pom.xml directly — resolve the real tree:
```bash
# Maven
mvn dependency:tree -Dscope=compile -DoutputFile=deps-tree.txt
mvn dependency:tree -Dscope=compile -DoutputType=dot -DoutputFile=deps.dot   # for graph tooling

# Gradle
./gradlew dependencies --configuration compileClasspath > deps.txt
```

### 3.2 Graph storage & query — jQAssistant + Neo4j
jQAssistant scans Maven/Gradle projects and writes dependency + structural metadata straight into a Neo4j graph, queryable via Cypher.

```xml
<plugin>
  <groupId>com.buschmais.jqassistant</groupId>
  <artifactId>jqassistant-maven-plugin</artifactId>
  <version>2.x.x</version>
  <executions>
    <execution>
      <goals><goal>scan</goal><goal>analyze</goal></goals>
    </execution>
  </executions>
</plugin>
```
```bash
mvn jqassistant:scan jqassistant:server   # browse at localhost:7474
```
Fan-in query (who depends on a shared lib):
```cypher
MATCH (dependent:Artifact)-[:DEPENDS_ON]->(lib:Artifact {name:'internal-shared-lib'})
RETURN dependent.name
```
There's a maintained automated wrapper for this exact combo: `JohT/code-graph-analysis-pipeline` on GitHub. Needs Java 17+ to run itself (Java 21 for the newest Neo4j) — run it on a separate toolchain from the Java 8 repos it's scanning.

### 3.3 Migration readiness — OpenRewrite dry-run
OpenRewrite's Spring Boot 3 recipes chain: Java 17 upgrade → Boot 3 upgrade → Jakarta EE namespace migration. Always dry-run first — it writes a reviewable patch without touching files:
```bash
mvn -U org.openrewrite.maven:rewrite-maven-plugin:RELEASE:dryRun \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-spring:RELEASE \
  -Drewrite.activeRecipes=org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_5
# review: target/rewrite/rewrite.patch — file/line count = your readiness signal
```
Apply once reviewed:
```bash
mvn rewrite:run -Drewrite.activeRecipes=org.openrewrite.java.spring.boot3.UpgradeSpringBoot_3_5
```
The rename is type-aware (javax.servlet → jakarta.servlet, but javax.sql.DataSource untouched correctly). Two known post-migration blockers to check manually: `WebSecurityConfigurerAdapter` removal (custom Spring Security configs), and any third-party dependency that only ships javax bytecode with no jakarta release — this is the most common stall point and needs a version bump or replacement, not a rename.

### 3.4 Downstream mapping — a correction
GitHub's dependents/"used-by" view is public-repos-only — it's not computed for private repos or GitHub Enterprise Server. Don't rely on it for internal downstream lookups. Instead: once every repo's tree is loaded into Neo4j (3.2), downstream is just a reverse-edge Cypher query — no extra tool needed.

### 3.5 Artifact → source repo resolution
- **Sourcegraph** — search for `<artifactId>X</artifactId>` as a self-declared coordinate across the org to find the owning repo
- **JFrog Artifactory REST API** — secondary source for publish-time consumer/used-by metadata

## 4. Story Point Scoring (condensed — full version in the earlier framework doc)
```
Base = f(javax_import_count, deprecated_api_count, config_key_diff_count,
         test_framework_delta, module_loc)  →  Fibonacci band (1,2,3,5,8,13,21)

Upstream adjustment:
  all deps READY        → ×1.0
  some IN_PROGRESS       → ×1.0 + flat 2-3pt coordination ticket (separate, linked)
  NOT_STARTED, owned by us → ADD upstream repo's own Base score as a linked ticket
  NO_PATH                → RED flag — spike, not a story
```

## 5. Agentic Architecture (aligned with bytecode911-agent-toolkit)
Same shape as your existing toolkit: event bus + orchestrator, manual-approval mode before automation, Jira ticket lifecycle, spec-driven registry.

| Agent | Job | Connects to |
|---|---|---|
| Discovery | Enumerate repos | GitHub, Sourcegraph |
| Graph Builder | Run jQAssistant + dependency:tree | Neo4j |
| Readiness | OpenRewrite dry-run, extract signals | — |
| Resolver | Internal artifact → source repo, recurse upstream (memoized) | Sourcegraph, Artifactory |
| Scoring | Apply the formula in §4 | — |
| Prioritization | Sort by fan-in, open/update tickets | Jira |

## 6. Claude Skill Packaging
```
spring-boot-migration-assessor/
  SKILL.md                     # the procedure: recipes, Cypher queries, formula
  scripts/
    graph-builder.sh
    readiness-scan.sh
    scorer.ts
  agents/                      # one subagent per row in §5
    discovery-agent.md
    graph-builder-agent.md
    readiness-agent.md
    resolver-agent.md
    scoring-agent.md
    prioritization-agent.md
  references/
    scoring-formula.md
    tool-commands.md
```
Skill = versioned procedure. Subagents = isolated workers so a large scan doesn't flood the orchestrator's context. MCP = the actual connections (GitHub, Sourcegraph, Artifactory, Jira, Neo4j) — same pattern Radar already uses. Your existing `skill-creator` skill can scaffold the `SKILL.md` shell.

## 7. Rollout Steps
1. [ ] Pilot on RAC-591 (`iuw-operations-review-service`) + 2-3 known repos — validate OpenRewrite dry-run diff counts against RAC-591's actual effort
2. [ ] jQAssistant scan across all 35+ repos into one shared Neo4j instance — real fan-in/fan-out before any scoring exists
3. [ ] Layer in readiness tags (§3.3) per node
4. [ ] Wire the Scoring Agent — story points + linked upstream tickets
5. [ ] Prioritized backlog by fan-in → Jira, same lifecycle Radar uses
6. [ ] Wrap as Skill + subagents, manual-approval first, automate once trusted
