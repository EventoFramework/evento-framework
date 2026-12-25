# Evento Framework — status snapshot

Last updated: 2026-12-25 (session 14).

## Unreleased: Spring Boot 4.1.4 and the base image (2026-12-25)

Security updates, no code change. Spring Boot 4.1.2 -> 4.1.4 (Tomcat 11.0.27 -> 11.0.30) in every module. The server image
moves to the `eclipse-temurin` digests of 2026-12-21, which carry 25.0.5.1 on amd64 and arm64: the stage with Adoptium's
JRE is gone. The JREs of both platforms match by SHA-256 (`libjvm.so`, `modules`) Adoptium's archives of November, from
before its security incident of 2026-12-24. Spring Boot 4.2 (Dependabot #366, whose build fails) is left out.

Open: cut 3.0.7 with `scripts/release.sh patch`, then move the image tag where the server is deployed.

## 3.0.6: Dependabot updates, libraries published again (2026-11-19)

One release branch with the four green Dependabot PRs (#350 npm, #349 Gradle group, #348 actions, #347 JUnit 6), and
`eventoVersion` aligned to 3.0.5: 3.0.5 was bumped by hand instead of with `scripts/release.sh`, `eventoVersion` stayed at
3.0.4, and Maven Central and GitHub Packages refused the libraries as a second 3.0.4 (nothing overwritten). The release
itself is cut with `scripts/release.sh patch`, which bumps the three version sources together and checks them. #345 (cosign-installer 3 -> 4, cosign 3) is left out: cosign 3
writes the new bundle format by default, and the release's `sign-blob --output-signature/--output-certificate` may stop
producing the .sig/.pem assets; to be tried on its own, with the release steps adapted.

## 3.0.5: the server image on a patched Java runtime (2026-11-19)

CVE-2026-114938 (Java SE compiler, CVSS 8.1, Oracle 2026-11-17) is fixed in Temurin 25.0.5.1+2 (Adoptium, 2026-11-18),
which no `eclipse-temurin` image carries yet. The server Dockerfile replaces the runtime with Adoptium's x64 JRE, checked
by SHA-256 (`ADD --checksum`); a `uname -m` test keeps the base runtime on arm64, for which Adoptium has no 25.0.5.1 build
yet (both paths built locally: amd64 reports 25.0.5.1, arm64 25.0.4.1). No code change; version bumped to 3.0.5.

Open: arm64 image still on the affected runtime; drop the stage once the base image carries 25.0.5.1 or later.

## 3.0.4: observers skip events they do not handle (2026-11-05)

#342, merged with admin on the user's say-so: `consumeEventsForObserver` follows projectors and sagas, no claim, no task and
no checkpoint of its own for an event without a handler. On a real bundle with eight observers and 21 consumers, WAL fsyncs
per unhandled event went from 24.6 to 2.2, and on a spinning disk end-to-end speed from 3.4 to 34 events/s (then limited by
ingest). Events an observer does handle still cost a claim and a checkpoint; not measured: full order flows, large databases.

Open: evento-www, evento-todo and evento-doc still on 3.0.3.

## 3.0.3 released and deployed (2026-11-04)

Tag v3.0.3: the console in the Signal brand, #337 (payloads and dates), #338 (Aggregate telemetry) and the pending
Dependabot PRs (#339, #335, #333), merged with admin on the user's say-so. Maven Central, the signed jar on the GitHub
Release and `eventoframework/evento-server:3.0.3` published. evento-www #9 and #10, evento-todo #5 and #6 merged and
deployed by the user with `deploy/deploy.sh`; evento-doc #5 live on GitBook through its sync. Wiki, organization avatar,
the repository's social preview and the GitBook theme updated by hand.

Open: GitBook refused the custom font upload, so its text stays in Inter, and the site is on the Basic plan after a
downgrade. The public console now shows real event payloads, including what visitors type in todos; that names are
encrypted on the public demo was not checked, because its store was empty after the deploy.

## Signal rebrand: console, site, docs (2026-11-03)

Direction "Signal" chosen by the user. Console
on `feat/gui-signal-brand`, site on evento-www `redesign/signal`, images of this README in `docs/assets`; user docs and
wiki follow. One color table in `evento-gui/.../services/utils.ts`, which also generates the chip, card and shape CSS.
The site shows the console through animated panels, no videos, by the user's choice.

Open: after a live theme switch in Flows some edges vanish until a reload (also on the published console, not
introduced here; `cy.forceRender()` does not help). The telemetry charts still use two y-axes.

Two server bugs found while capturing the docs on a local 3.0.2 stack, fixed in their own PRs: #337 (the console's
event and snapshot payloads, written as a Jackson 2 node's bean properties since Spring Boot 4, and its dates, ISO
strings multiplied by 1000) and #338 (nothing called `sendAggregateServiceTimeMetric` since `f6f9155d`, so the Aggregate
telemetry charts read zero).

## 3.0.2 released (2026-10-28)

Tag v3.0.2 (`scripts/release.sh patch`): the neutral shipped server id only, no wire/schema/API change.
Maven Central, the signed jar on the GitHub Release and `eventoframework/evento-server:3.0.2` published;
CI and CodeQL on main green. evento-www #6 (demo image + get-started) and evento-todo #4 (tests green)
on 3.0.2, demo redeployed: checks=passed, todo READY. The marketplace runs 3.0.1 (broker and bundle);
3.0.2 changes nothing for it, since it sets its own server id.

## No adopter names in public material (2026-10-28)

PR #330 merged: the shipped `evento.cluster.node.server.id` is `evento-server`, with an upgrade note
in CHANGELOG [Unreleased] for anyone who pinned the old id; adopter names replaced by "a
manufacturing-execution system" / "a marketplace". evento-doc #4, evento-www #5 (the demo sets
`evento-demo-server`) and evento-research #2 merged; the public repos and release notes scan clean
(git history and old tags not rewritten). Demo redeployed: checks=passed, todo READY. The new default
ships in 3.0.2 (not cut yet). The marketplace's code is on 3.0.1; its broker upgrade is pending.

## 3.0.1 released (2026-10-28)

PR #328 and #327 merged (admin, on the user's say-so), CHANGELOG dated, `scripts/release.sh patch`: tag
v3.0.1. Maven Central (all libraries at 3.0.1), Release workflow (signed jar on the GitHub Release, image
`eventoframework/evento-server:3.0.1` on Docker Hub/GHCR), CI and CodeQL on main green. Still open, merges
the classifier refused without the user: evento-research #1 (papers), evento-www #3 (licence wording +
paper A PDF on 3.0.1), evento-doc #3 (produces as a contract, flow weights). The live demo, the
marketplace and the MES trial are still on 3.0.0. The V5 socketTimeout follow-up is not in 3.0.1.

## Declared events end to end, 3.0.1 (2026-10-28, PR #328)

The user asked whether multi-event commands are parsed and checked, and how flows/graph react. They were
not modelled: catalog, graph and performance model knew one event per command handler (its return type,
the first in `produces`), each with probability 1. Fixed in PR #328 (not merged): `produces` enforced at
dispatch; `RegisteredHandler.producedEvents` (additive, no capability: brokers since 2.4.0 skip unknown
properties); `core__handler__produced_event` (V8); per-command produced counts in the invocation telemetry,
0 included, aggregates and services, aged mean = edge weight to each event's event-store station
(probability, count > 1, or 1 unmeasured); one branch per declared event in all five model views; cycle
guard (`/api/flows` recursed for ever on a flow back to its own command); payloads compared by name
(lazy loads across sessions, no value equality). Console: graphs draw every produced event; throughput
propagation extracted to `flow-analysis.ts` with node:test cases. Docs: ARCHITECTURE, CHANGELOG;
evento-doc branch `docs/produced-events-3.0.1` (commit only, publish with 3.0.1). Paper A: the model
paragraph says how a declared decision is weighted. Tests: full suite 1093/0; PG ITs Schema (V8) 10,
AggregateFence 20, MultiServerCatalog 7 (new produced-events test), all green.
**Next:** merge #328 (user), tag 3.0.1 (with the V5 socketTimeout fix if done), publish docs, replace the
site's paper A PDF.

## Papers and research repos on 3.0 (2026-10-28)

- Paper A (evento-research PR #1, branch `paper-a/evento-3.0`): RECQ's "one event per command"
  restated as "one declared decision per command" (DomainEvents + `produces`, atomic, emit set
  read from the declaration); event store presented as CPES only (group commit, aggregate fence,
  optimistic concurrency; APES gone from the paper); licence (client libraries Apache-2.0, server
  Apache-2.0 + Commons Clause); archived release **v3.0.1**, not tagged yet. Builds 37 pp, clean
  (needs the CTAN `llncs` package on TEXINPUTS/BSTINPUTS: TeX Live 2020 on the Windows host lacks it).
- Evento PR #328: a DomainEvents handler's events are now checked against `produces` at dispatch
  (undeclared event = command fails). The paper's exactness claim relies on it: merge, then tag
  3.0.1 (with the V5 network-timeout fix if done by then), then replace the site's paper A draft PDF.
- Paper B: the Axon arm's runtime numbers (p95, rps, memory) withheld, Axon Server ToS.
- **Open, user decision:** the public `recq-rigor-study` repo holds Axon Server k6 results
  (`runs/*arm_c_axon*/metrics/perf.json`, `reports/k6-summary.json`, `logs/k6.log`) since June:
  removing them needs a history rewrite + force push, or making the repo private.
- evento-server-enterprise: description and README now say DEPRECATED, archived again.
- evento-www PR #3: research page licence wording.

## Marketplace in production on 3.0.0 (2026-10-28)

One window, no compatibility mode: the marketplace's PR #117 (3.0 code) and #118 (rollout fixes found
by a read-only check of the host: its deploy verb ignored COMPOSE_FILE, so the 3.0 override was
layered in; the prod profile refused the event-store password and the unset console password, so the
script rotates the former and creates the latter in the host's .env) merged; pre (dumps, secrets,
bus cert, market stopped, broker 2.5.2 -> 3.0.0 prod profile), deploy of the 3.0 image, post (45
stored iam events encrypted, 1 deleted account forgotten, 0 addresses in clear, 24 wrapped subject
keys, 21 consumers healthy, projectors at head). Market down ~4 minutes. Pre-window dumps (personal
data in clear) still on the host: delete once the user has signed off.

**Follow-up for Evento (3.0.1):** on the 4.3 GB store the first broker boot crashed in V5 (aggregate
fence): CREATE INDEX CONCURRENTLY waited for other snapshots longer than the JDBC socketTimeout (30 s,
application.properties), the client gave up, the container restarted and the idempotent step found the
index built and valid. Harmless, but the schema initializer should lift the network timeout
(Connection.setNetworkTimeout(0)) for the online steps instead of relying on a restart.

## 3.0.0 released (2026-10-27)

Apps on 3.0.0 (same day): the marketplace (PR #117 of its repo; in production on 2026-10-28, see above) moves to 3.0.0 with a hardened bus (token, TLS, payload
allowlist + a guard test over its 800+ payload classes), crypto-shredding of deleted accounts
(iam events @PersonalData, key deleted by an observer after UserDeletedEvent) and a one-window prod
script (pre / deploy / post). Verified end to end on a prod-profile
3.0 broker. The MES trial branch is on 3.0.0 (local). **Follow-up for Evento:** read-your-writes
waits for every projector of the bundle (ProjectorConsistencyGate), so one slow projector (the
marketplace's search indexer) delays every consistent query; scope the gate to the projectors
that feed the answering projection (or let a query name them) before recommending it to large
bundles.

`scripts/release.sh major` on main 06bb4a67 (CI green): commit 6f1039bb, tag v3.0.0. All workflows
green: Maven Central (libraries at 3.0.0 on repo1), Release (signed boot jar on the GitHub Release,
multi-arch signed image `eventoframework/evento-server:3.0.0` = `latest` on Docker Hub and GHCR,
GitHub Packages). Pre-release check: 0 open PRs, 0 issues, 1 open alert (#40 CII badge). Docs
(evento-doc PR #1, docs/enterprise-2.6 -> master, GitBook) and site (evento-www PR #1 -> main, image
build) merged after publication, site deployed (www only). Live demo moved to 3.0 the same day:
evento-todo (PR #1, #2) on the Spring Boot starter 3.0.0 / Boot 4.1, showing read-your-writes,
@PersonalData + "Forget me", DomainEvents ("Check all"), Page + streamed CSV export, @Revision with an
upcaster, evento-test fixtures (14 tests; they found a saga NPE on events without metadata);
evento-www (PR #2) runs evento-server 3.0.0 in the prod profile (bus token + personal-data master key
created in the server's .env by deploy.sh, self-signed bus cert by deploy/bus-tls.sh, git-ignored),
/demo page lists the 3.0 features; evento-doc (PR #2) Security page shows that compose as the complete
prod example, last three 2.x references removed. Verified live: checks=passed, TLS on, create / check
all / export / forget me, console guest 403 on writes. An Invoker argument is serialized (telemetry):
pass no lambdas or writers to @InvocationHandler methods. Still open for the user: the marketplace branch with the business time-zone fixes is not pushed; trial branches of the
marketplace and the manufacturing-execution system can move from rc13 to 3.0.0.

## 3.0.0 ready on main, not tagged (2026-10-27)

User: everything on main, release only when told ("aspetto tutte le correzioni"). State:
- main = a9145f62 + #321 (README count). 0 open PRs. Docs (docs/enterprise-2.6) and site
  (licensing/apache-client-libraries) ready on their branches, not merged: they announce 3.0 as
  available, so they go with the tag.
- Two broker races found through flaky CI and fixed: #287 a bundle stopped right after its Hello
  left a phantom connection (Hello bind/register vs disconnect cleanup, now under the session
  monitor; BundleClientFailbackIT failed ~1/10 CI runs); #319 two bundles registering at once lost
  a registration (ClusterRegistry computeIfAbsent+add vs removeIf compaction, now compute /
  computeIfPresent; ClusterRegistryTest reproduces it at round 1 on the old code).
- Dependabot backlog drained (#286, #304, #317, #320): it opens 10 PRs per ecosystem and refills;
  dependabot.yml now groups minor+patch per ecosystem, ignores majors of spring-boot-dependencies
  (boot3Test stays on 3.5), typescript (Angular 22 peers <6.1) and eslint (eslint-plugin-import).
- Docs/site/README: benchmarks added to How Evento Is Tested (Evento-only numbers, never Axon
  Server), no references to earlier versions except the upgrade guide, compatibility and CHANGELOG;
  test count "over 1,000" (the suite has 1,046; 1,135 had counted lab result files).
- Final verification on main a9145f62 = 3.0.0-rc13: full suite with JDBC ITs green (1,046 tests,
  2 skipped), lab chaos S00-S18 20/20 OK, mixed-version runs as expected (S03 INCONCLUSIVE = no
  call in flight at the kill), marketplace 1385/1385, MES 153/153 first run.
- Lesson: stopping a background lab task left its child scripts running; two lab rounds then
  fought over one stack (fake S16 failure, Gradle NoSuchFileException). Check ps before a new run.
- Code-scanning alerts: 1 open, #40 CII Best Practices (badge "In Progress": the maintainer must
  complete the bestpractices.dev questionnaire). Dismissed with a reason: #4/#79 gradle-wrapper.jar
  (false positive, wrapper-validation in CI), #76 faketime `FROM ${BASE}` (won't fix: lab-only image
  built from the digest-pinned lab Dockerfile), #2 branch protection and #41 code review (won't fix:
  single maintainer, stricter rules would block every merge and the release push). Fixed: #74, #43,
  #75. A dismissed alert's comment cannot be edited: reopen it, then dismiss again.
- To release: on main, `scripts/release.sh major` (bumps to 3.0.0, tags v3.0.0, triggers the
  publishing workflows), then merge the docs and site branches.

## 3.0.0 release preparation (2026-10-27)

User: release 3.0.0 once every test passes, with the Dependabot PRs closed and the fewest open
vulnerabilities. Security work before the merge:
- GUI: npm audit 7 -> 0 (Angular 22.2.3/22.2.4, vite override ^8.3.5, uuid ^11.1.1 under xcode).
- Java: Spring Boot 4.1.2, `at.yawk.lz4:lz4-java` 1.12.1 (org.lz4 1.8.0 abandoned). OSV on the runtime
  classpaths of the server and the published libraries: 0 of 153 (only test classpaths keep some, e.g.
  Boot 3.5 in boot3Test, Testcontainers' commons-compress).
- Images: Temurin 25.0.4.1, every base pinned by digest (the lab and benchmark ones were floating).
- Scorecard alerts left open are process/settings ones (code review, branch protection, CII badge,
  wrapper jar), not code.
Verified on rc11 (= the release code): full suite with JDBC ITs and EventoServerContainerIT 1135/0
failures (21 skipped = lab scenarios + benchmarks, run separately); lab chaos S00-S18 all OK; mixed
2.5.2/3.0 runs all as expected (S03 all-3.0 one INCONCLUSIVE: no call in flight at the kill, as in
the previous round); the marketplace and the manufacturing-execution system pass all their tests.
- Fresh-stack tip: the Postgres healthcheck turns healthy while the init server still runs; wait for
  "init process complete" before starting services.

## rc10 verified on the two real applications (2026-10-26)

- 3.0.0-rc10 = rc9 + the event-time fix (9cd2a1ba), published locally; server image built from
  4c79c489. The marketplace (with its own business-time-zone fixes on top) passes all its tests;
  the manufacturing-execution system passes 153/153 on a fresh stack. Nothing pushed in either app.
- Tip for fresh stacks: wait until both Postgres containers have finished their first init before
  starting the services; the healthcheck reports healthy during the init server's run.

## rc9, Java 25 baseline, time-zone fixes (2026-10-26)

- ClassGraph 6 ships Java 25 class files (UnsupportedClassVersionError on JDK 21, checked with
  -PtestJdk=21). User chose to keep it: client libraries now target Java 25 (93579f3c,
  `clientJavaRelease = 25`, JDK 21 CI job removed, README/CHANGELOG/COMPATIBILITY, docs, site).
- 3.0.0-rc9 published locally for the two real applications, and a server image built from the
  same commit. Both suites pass on rc9; the one test failing in the marketplace is its own
  (calendar days vs a fixed duration, one hour apart the week after a DST change).
- Time-zone audit (user): es__events stores UTC wall time in `timestamp` columns but the server read
  them through the JVM zone -> 9cd2a1ba (LocalDateTime + UTC, deleted_at in UTC, console search
  bounds were crossed, EventTimeZonePostgresIT on Europe/Rome). Snapshots (JVM zone both ways),
  performance tables (epoch millis), JDBC consumer store (timestamptz / MySQL TIMESTAMP) are fine.
- ghcr.io/eventoframework/evento-server is a private package: EventoServerContainer now defaults to
  Docker Hub (57b97698). EventoServerContainerIT needs EVENTO_TEST_SERVER_IMAGE=<local image> until the
  dev version has a published image.
- Full suite with EVENTO_RUN_JDBC_IT=true: green except that IT without the env var.

## Dependabot updates taken into 3.0 (2026-10-26)

User request: "fai tutte le pull request, tutte le modifiche dovranno essere nella versione 3".
On `enterprise/2.6-readiness`, no merge into main: the 24 Dependabot PRs close themselves once
#281 is merged.
- Most bumps were already on the branch (Netty 4.2.19, slf4j 2.0.20, pg 42.7.14, HV, Actions,
  capacitor, cytoscape, angular-eslint, eslint-plugin-jsdoc). mermaid, marked-katex and
  jasmine-core are no longer GUI dependencies: those PRs are obsolete.
- b19a55d3: ClassGraph 6.0.0, Jackson 2.22.4, Flyway 13.11.1, ASM 9.11.1, Gradle wrapper 9.8.2.
  **ClassGraph 6 scans nothing by default** (enableClassLoaders/enableNonSystemModules needed),
  dropped `ClassInfo.loadClass()` (Class.forName(name, false, loader) now) and its
  getAllAnnotationInfo includes meta-annotations (use getDirectAnnotationInfo). New
  `ComponentScanTest`: before it the bundle unit tests stayed green while every IT said "no
  handler". Fat jar of evento-lab-ms-command checked: all handlers found.
- d3c24fce: Ionic 9; NgModule API lives in `@ionic/angular/lazy`, imports switched. Build, lint and
  a headless render of the login page OK. Warning: IonicModule deprecated (provideIonicAngular),
  to migrate before Ionic 10.
- Full suite green after the fix (821 run in that invocation, 0 failures).
- Market and the MES trial worktrees were tested on rc8 (ClassGraph 4.8): rerun them on the next
  rc before release.

## Evento 3 presented as a whole, tests referenced (2026-10-26)

User request: reference the tests in the docs, the repo and the website; the site says v3 is
available with a generic feature recap, no changelog against older versions; the docs drop the
history too. All on branches, nothing deployed, no release (the user releases next week).
- evento-doc `docs/enterprise-2.6` 2a4a77b: new `evento-3.md` (feature recap) and
  `testing-and-verification.md` (1,130 tests, 19 chaos scenarios + invariants, rolling upgrades,
  HA consumers 3x3, a marketplace and an MES named only generically); every page in the present
  tense (no "(3.0)", "Since 2.5.0", "Changed in v2"); `upgrading-to-2-5.md` removed. Versions kept
  only in licensing, compatibility, the 3.0 upgrade guide and dependency snippets.
- evento README 15848735: "Evento 3" recap + "How Evento is tested" replace the per-version
  sections; the licence line on releases up to 2.5.x stays (legal).
- evento-www `licensing/apache-client-libraries` 71cbe07: hero "Evento 3 is available", one
  feature section + "Tested to break" section (links docs `/evento-3`, `/testing-and-verification`),
  2.x sections and 2.4.6 comparisons removed; get-started says Java 21+ for the bundle, server 25.
  `npm run build` green. Not deployed.
- Do not publish Axon numbers; do not name the two production systems publicly.

## Enterprise readiness vs Axon 5 (branch `enterprise/2.6-readiness`, 2026-10-16)

User request (Italian): verify a competitor analysis against Axon 5.4 / Axoniq on the code, decide
the strategic points, roadmap. Analysis only, no code changed. Written to
[`ENTERPRISE-2.6.md`](ENTERPRISE-2.6.md): gap table with ids (L/S/C/J/O/A/F/R), decision records
D1..D10 (all "da decidere"), 3-phase roadmap with checkboxes. Key findings: `LICENSE.txt` adds
restrictions the AGPL forbids; G6 also bites without failover (`getLockId()` → `null` = no lock,
no verify); client libs compile with `--release 21` except one `Entry` name clash (bundle 1, server
3); deadline drops already exist at the broker (N3); `evento-bundle` pulls `log4j-core`.
Next: user decides D1, D9, D2 first; then work item by item on this branch.

**Session 2 (same day): implemented the decided items** (user: licence b, Java b, security ok, Spring
starter ok, OTel ok but opt-in with no overhead, test fixtures ok). Not committed. Plan updated
(`ENTERPRISE-2.6.md`, "Stato al 2026-10-16"), CHANGELOG `[Unreleased]`, ARCHITECTURE §2/§6(24-25)/§7/§10/§14,
CLAUDE.md.
- Licence: per-module `LICENSE.txt`, `licenses/`, `NOTICE.txt`, `CLA.md` (draft, needs a lawyer), POM SPDX.
- Java 21: `clientLibraries` + `clientJavaRelease` in root `build.gradle`, `-PtestJdk=21`, CI job.
- Logging: client libs on SLF4J only; log4j configs moved to test resources; okhttp removed.
- Server: `SecurityProfileGuard` (`evento.server.security.profile`), `BusTlsProperties` (`evento.server.bus.tls.*`).
- Bundle: `setAuthToken` (was missing!), `setRestrictPayloadTypes`/`setAllowedPayloadPackages`,
  `setBasePackageName`, `stop(Duration)`, `CorrelatingGateways`; `PayloadTypeAllowlist` live validator.
- New modules (Apache-2.0, release 21, `gradle/evento-library.gradle`): `evento-test`, `evento-opentelemetry`
  (OTel API 1.66.0), `evento-spring-boot-starter` (tests on Boot 4.1.1 and 3.5.16 via `boot3Test`).
- Open: projector/service fixtures, starter health/metrics, server-side spans, event e2e trace test,
  reflections removal, website/evento-doc licence pages, OIDC (S4).

**Session 3 (same day): committed in 10 pieces, then the "open" list.** Every intermediate commit compiled
(`testClasses` in a worktree each). Then: `ProjectorFixture`/`ServiceFixture`; server command spans
(`CommandTracing`) + `TracingEventFlowIT`; starter Micrometer meters, opt-in connection readiness,
`EventoBundleStartedEvent` (published on enable, not on `start()`); ClassGraph `ComponentScan` replaces
Reflections; console OIDC (`evento.server.web.auth=oidc`, `OidcRoles`, `AuthController`, GUI SSO button).
Sibling repos, local branches only, nothing pushed or deployed: `evento-www` `licensing/apache-client-libraries`
(licensing page + footer), `evento-doc` `docs/enterprise-2.6` (Licensing, Spring Boot starter, OpenTelemetry,
Testing with Fixtures, Security, GUI Auth OIDC; Quick Start Java 21). OIDC not tried against a real provider.

**Session 4 (same day): the rest of the open list, committed piece by piece.**
- Audit trail (`com.evento.server.web.audit`): Spring Boot audit with `LoggingAuditEventRepository` (one
  `key=value` line per event on logger `evento.audit` + in-memory ring for `/actuator/auditevents`, ADMIN only),
  `AdminAudit` around each console write (outcome recorded when the bundle answers), own authentication /
  authorization listeners (Basic successes and anonymous refusals left out). `DELETE /api/bundle/{id}` now ADMIN.
  GUI: only 401 signs out; admin actions use `apiWrite` and show a toast on 403.
- `ConsoleApiTest`: every console controller under the real security chain, services mocked. Found the
  page-size check answering 500 (Tomcat `BadRequestException`); now `ResponseStatusException(400)`.
- `TracingAgent.traceSend` hook; `OpenTelemetryTracingAgent` opens a CLIENT span per command/query sent,
  ended on the reply; `TracingEventFlowIT` checks request → send → server → aggregate → projector.
- `hibernate-validator` dropped from `evento-bundle` (unused).
Still open: CLA legal review; `evento-test-broker` (needs A2); push/deploy of this branch and the sibling
branches (user's call); decisions D2, D8, D9, D10; roadmap items F4, C1, O2, O3, B1, R1/R2…

**Session 5 (2026-10-19): decisions closed, enterprise features split out.** All of D1-D10 decided (D2 a,
D8 a, D9 a = everything ships as 2.6.0, D10 b). The user wants the console's enterprise features under the
commercial licence, so OIDC and the audit trail moved to the private repo `EventoFramework/evento-server-enterprise`
(auto-configuration on the new SPI `com.evento.server.web.spi`: `ConsoleSignIn`, `AdminActionListener`;
`AdminActions` runs console writes). The branch history was rewritten before its first push so that code never
appears in the public repo (old history: local branch `backup/2.6-before-enterprise-split`, never push it).
Session-3/4 notes above describe classes that now live in the enterprise repo. Next: C1 (aggregate_seq fence,
also validating the lock), then B1 against Axon Server.

**Session 6 (2026-10-19): C1, the aggregate fence (closes G6).** `es__events.aggregate_seq` + partial unique
index `es__events_aggregate_seq_uidx (aggregate_id, aggregate_seq)`, added online by
`AdvisoryLockedSchemaInitializer.applyAggregateFence` (script `db/upgrade/es-events-aggregate-seq.sql`). The
story query reads the version in the same round trip (`KeyedAggregateStory.aggregateVersion`); the broker
appends with `BrokerEventStore.appendAggregateEvent(..., version)`; a taken version →
`AggregateFenceException`, answered to the caller as `AggregateConflictException` (evento-common; no automatic retry; keyed losers replay). Stale cached story (APES) → refetch.
Tests: `AggregateFencePostgresIT` (12), new case in `IdempotentCommandPostgresIT` (runs on CPES and APES;
fails with 8 stored events when the fence is disabled). Docker Desktop is available on the dev host now, so
the JDBC ITs run locally (`EVENTO_RUN_JDBC_IT=true`). Docs: CHANGELOG (upgrade note: schema change; lockless
concurrent commands now fail instead of forking), ARCHITECTURE §4.6, CLUSTER-READINESS G6, evento-doc
"Upgrading to 2.6". Next: B1 (benchmark against Axon Server); a server-side retry on fence conflict would let
the per-aggregate lock go (WAN round trips), to weigh with B1.

**Session 6, continued: B1, the benchmark against Axon (`benchmarks/axon-comparison`).** Standalone Gradle
build (composite on this repo): Evento CPES/APES (caller bundle → server → aggregate bundle), Axon Framework
5.4 on JPA (pool 10 and 64), Axon 5.4 + Axon Server 2026.1.7. Scenarios create/spread/hot, closed loop at
1/8/32/128 in flight, CPU pinning (infra 0-3, apps 4-7), fresh stack per scenario. Public report
`results/REPORT.md` (Italian, with units); Axon Server results only in `results-private/` (git-ignored,
Axoniq ToS forbid disclosure: never commit or publish them). The benchmark found three bugs, all fixed:
the version read as text (`ORDER BY aggregate_seq` sorted "9" after "10"), responses starved behind requests
on the bus business executor (everything timed out at 128 in flight), Snowflake ids throwing when the clock
steps back (APES refused a few commands a minute on WSL2). Results vs Axon JPA: Evento never collapses and
never refuses; Axon JPA leads slightly at 8 in flight on create, collapses from 32 (pool exhausted), is
5-15× slower on spread/hot. Next: the user weighs D2 (b) / a server-side retry against the private Axon
Server numbers; CI on PR #281.

**Session 7 (2026-10-19/20): optimistic concurrency, group commit, B2.** User: "implementa percorso
ottimistico e group commit, poi rifai B1; CPES e APES sceglibili, performance al massimo; sempre facilmente
clusterizzabile; se CPES è migliore usalo come default". Profiling (phase timers from /actuator/prometheus,
container CPU, pg_stat) showed concurrency limits, not hardware: lock pool 10 / 7.5 ms (~1300 cmd/s), CPES one
fsync per event under es-lock (~430), then the 32-thread bus executor (~2500). Done: optimistic aggregate
commands on the fence with retries under the lock and local contention detection (`AggregateContention`),
group commit (`AppendBatcher`, one statement per batch, CPES consecutive numbers under one es-lock), bus executor
32/CPU, CPES code default. B1 create @128: CPES 3907, APES 3852 cmd/s (Axon Server private numbers: below).
Keyed duplicate expiring optimistically -> in progress (G5 contract), found by the IT. Next: B2, the HA multi-AZ
benchmark (`docker/compose.ha.yaml`, `scripts/run-ha.sh`, `report-ha.py`): primary + synchronous standby, two
servers in two AZs, toxiproxy RTT, shared aggregates across servers; decides whether APES is still worth it.
B2 done (2f499bd0, `results/REPORT-HA.md`). Run 1 showed AZ b starved on the hot aggregate (polling waiters
never caught the key between the other server's back-to-back holds): fixed in 95cb2eb7, waiters queue in
PostgreSQL (`pg_advisory_lock` under `lock_timeout`, at most half the lock pool), now 29/29 cmd/s. Run 2: under
synchronous replication CPES pays the RTT under es-lock, APES 2-3x faster at low concurrency or 10 ms RTT,
equal at 0 ms/128 in flight; CPES better p99 on spread@128. Verdict (corrected after checking
CLUSTER-READINESS): APES stays selectable and is faster under synchronous multi-AZ, but with more than one
server it is still unsafe for consumers (69 ms read window vs id-to-commit time, several clocks, G20), and B2
measured commands only; CPES stays the default and the cluster mode. User: "depreca APES se non porta più
vantaggi" -> done: `EventStoreMode.APES` @Deprecated(since 2.6), boot WARN `es_mode_deprecated`, and a way out:
a CPES boot moves the sequence above the newest APES id under es-lock (`continueSequenceAboveApesIds`, ERROR if
an id is from the last minute: APES server maybe still running), tested in `GroupCommitPostgresIT` (commit
39f72560, subject amended without the "!" at the user's request, force-pushed with lease). evento-doc
(`docs/enterprise-2.6`, 7789266): event store modes page rewritten (APES deprecated, how to switch), upgrading
to 2.6 sections 6-8 (lockless aggregate commands, capacity defaults, APES), advanced options, cluster pages,
getLockId.

**Licence change (2026-10-20).** User: "fanculo la enterprise mode, fai tutto open source, l'unico vincolo è che
nessuno può rivendere Evento senza autorizzazione (niente SaaS del server, niente consulenze che citano Evento),
anche le architetture RECQ; rendi open anche le feature di evento-server-enterprise". Choices (asked): Apache-2.0
+ Commons Clause for server/GUI/rest, client libraries stay Apache-2.0, RECQ via a trademark policy (ideas are not
protectable by a code licence), OIDC/audit inside evento-server. Done: `com.evento.server.web.oidc` / `.audit`
with their tests (oauth2-client dependency; boot verified on Postgres in basic and oidc mode, audit line and
`/actuator/auditevents` checked), `LICENSE.txt` rewritten (what is allowed / needs authorisation),
`licenses/Commons-Clause-1.0.txt`, AGPL text removed, module LICENSE files, `LICENSE-COMMERCIAL.txt` now an
authorisation agreement, `TRADEMARKS.md` (draft), CLA, README/CONTRIBUTING/SUPPORT/MAINTAINERS/CLAUDE.md,
CHANGELOG, ARCHITECTURE, ENTERPRISE-2.6 L5, CII sheet (`floss_license` now unmet for the server). evento-doc
15860a3 (licensing page, GUI auth, upgrade §9), evento-www 1d8cf79 on `licensing/apache-client-libraries` (not
deployed), evento-server-enterprise README marked retired (6a11437; archiving the GitHub repo is the user's
call). The new terms apply from 2.6.0; 2.5.x and earlier keep their licences (LICENSE.txt, README, CHANGELOG,
evento-doc, site). Open: lawyer review (licence reading, TRADEMARKS, CLA), trademark registration.

**History rewrite (2026-10-20, asked by the user).** The 11 commits (2022, 2025) authored and committed under the
user's former employer address now carry `Gabor Galazzo <gabor.galazzo@gmail.com>` (git filter-repo mailmap on a
mirror; trees identical on all 60 branches/tags). Force-pushed every branch and tag; `main` through a temporary
`allow_force_pushes=true` on its classic protection, restored at once (protection compared equal before/after).
Every commit hash and tag changed: hashes quoted in older notes above and in commit messages before the rewrite
point to the old objects (filter-repo translated those in commit messages). Old objects stay reachable on GitHub
through `refs/pull/*` (read-only) and in the local `refs/remotes/pr/*`, local-only branches (`backup/*`,
`cluster/*`, worktrees); the mirror backup was deleted at the user's request, and
`EventoFramework/evento-server-enterprise` archived on GitHub (private, read-only). Renaming does not change
ownership of that code.

**Readiness items (2026-10-20).** User: "fai F4 e O2, poi R2", then the list O3, F11, F1, A2, L3. Done, each
verified: F4 Flyway (`evento_es_schema_history`, V1 = 2.6.0 schema, V2-V5 the online steps as Java migrations,
baseline 0 for older databases, session lock because Flyway's transactional lock hung CREATE INDEX CONCURRENTLY,
failed steps repaired on the next boot, V3-V5 re-checked every boot; lab: an after-versioning database migrated
in place); O2 `ConsumerLagMetrics` (lab: stopped projector 80 events behind, back to 0); R2 `COMPATIBILITY.md`;
O3 `evento.server.request{kind,payload,outcome}`; F1 bundle-side expiry and optional `maxInboundRequests`, not
cached by either exactly-once cache; F11 `evento.es.idempotency.retention` (off by default) + bundle outcome
retention; A2 server published as library (`evento-server-library-*.jar`, release lookup made exact),
`evento-test-broker` (`EventoTestBroker`, in-process broker + in-memory store) and `EventoServerContainer` in
`evento-test` (real image, IT passed against a local build). L3: only `ADOPTERS.md` (empty); adopters cannot be
written, they must be found. Commits 3b674a16, 670ad6de and the A2 one; evento-doc 99e9ea5, f92eea7, 1f88c1d,
e1f934b. Left for the minimum: R1 (merge PR #281, tag 2.6.0). Docs updated (ARCHITECTURE §4.6 "Choosing
CPES or APES", §4.8 table with the new settings, CLUSTER-READINESS, lab config-reference/L0/L4/command-latency). Full suite + Postgres ITs green (891 tests). Open: APES spread@128 p99 ~1 s
(unexplained, consistent across RTTs); Axon harness still shows "Entity was missing" at 128 on spread.

**Session 8 (2026-10-20): the release becomes 3.0.0; the "Cosa manca" list.** User: points 7 (Q4), 10 (Q2),
11 (Q3) yes; 8 (nested payloads) won't be fixed, say so; 12 (APES p99) not needed, APES deprecated; release is
3.0; deadlines/scheduling delegated to Quartz in the domain (no scheduled events or deadline manager); F10 yes;
F6 multi-tenancy to analyse. Done: Q2 761dd0c1, Q4 d9df035c (server race: Hello after disconnect), S15 b7c822ce,
N15 f857228e, N4 821300de, G21 d7c1cbae, G17 40fd63fb (V6 admin relay), 3.0 + D4 prod default 0b837814 (feat!),
F9 several events per command 44814c10 (`DomainEvents`, `produces`, capability `events:1`, atomic append in one
transaction holding es-lock), F10 crypto-shredding (`com.evento.common.personaldata`, `es__subject_keys` V7,
`SubjectKeyRequestHandlers`, `PersonalDataController`; `SerializedObject` now throws on a serialization failure
instead of a null payload). evento-doc: nested payloads limit, `scheduling-with-quartz.md`, upgrade guide
renamed `upgrading-to-3-0.md`, aggregate command handler (several events), `personal-data.md`. F6: not in the
framework (analysis in ENTERPRISE-2.6.md: tenant as domain concept or silo; server-enforced isolation is costly
and is the use the licence reserves). Multi-tenancy doc page written (evento-doc `multi-tenancy.md`). Next: R1 (merge PR #281, tag v3.0.0) when the
user asks; spike D2 (b). End of session: CI of PR #281 green on 7f194a2e (all jobs), PR mergeable, review required;
ENTERPRISE-2.6.md checklists brought up to date (R1 as 3.0.0, F9, nested payloads, gap tables).
Then, asked for "every possible test": whole Gradle build with every IT (PG 16/17, MySQL 8.4, server image
built from the branch) 1088 green; GUI build + lint green (no specs); the 19 chaos scenarios on the lab with
`LAB_TAG=v3`. S04 regressed (consumer rows wiped after a server resumed from a pause, 3/4 runs), caused by
the Q4 fix: fixed in 2d688350 by claiming presence on the new `BusEvent.NodeEstablished` (first message after
the Hello) instead of NodeJoined, and making a closed connection's Hello touch nothing; S04 4/4 clean, S00,
S02, S03, S07, S13 unchanged; suite 1091 green. Summary `evento-lab-cluster/results/V3-SUMMARY.md` (5cd40ad4).
S14 inconclusive at kills 150/500/1000/3000 ms (window too short in 3.0; S18 covers it).
Pre-release review ("anything that would force a patch right away"): mixed versions on the lab with images
built against v2.5.2 (servers first, bundles first, rolling upgrade on a 2.5.2 database) all as expected
(5ae42a6b); GUI: unused mermaid/KaTeX/Karma removed, npm audit fix, 0 known vulnerabilities in production deps
(the 43 Scorecard advisories were all npm, GUI tooling); Dependabot patch bumps taken (PG JDBC, SLF4J, Flyway,
ASM); V1 migration header said 2.6.0 (fixed while no released server has applied it); upgrade guide completed
(client dependencies, features needing 3.0 servers, events:1, ADMIN, `latest` images); doc/site snippets set
the dev profile and name 3.0.0; the public demo (evento-www docker-compose.prod.yml) pinned to server 2.5.2,
since `latest` 3.0 would not start there; PR #281 title/body rewritten for 3.0.0; publication dry run of the
10 libraries OK. Suite 1091 green. Open for the user: SECURITY.md support window for 2.5.x, moving the demo to
3.0, Dependabot majors (classgraph 6, ionic 9) and GitHub Actions bumps on main, dismissing the CodeQL CSRF
alert (false positive: Basic is stateless, OIDC has CSRF). Full suite (whole evento-server included) + Postgres ITs: 997 tests green.

**Session 9 (2026-10-21/22): Dependabot + CSRF, then 3.0 tried on market.** Dependabot: Actions, Gradle 9.8.1,
Netty 4.2.19 taken; ClassGraph 6 (needs JDK 25, client libs stay on 21, kept 4.8.199) and Ionic 9 (drops
`IonicModule`, needs a standalone migration of the console) declined with a comment on the PRs. CSRF now on in
Basic mode except for requests carrying `Authorization` (11b994f0). The re-test found a startup race (a command
right after start() could get "no handler"): per-connection notification lane, discovery before enable,
`evento:barrier` request (b9b5a90c). Whole Gradle build with every IT 1098 green, client libs on JDK 21 green; the
chaos/compat re-run was killed by Claude Code's memory reaper and NOT re-run yet (do it only when asked, alone).
Market (`D:\Gabor\SW_DEVELOPMENT\StartUps\market-evento3`, local branch `chore/evento-3.0-trial`, bc428ffb, not
pushed): compiles on 3.0 with no code change, 1382 tests green; startup against a 3.0 server on an empty DB showed
the barrier gave up at registrationTimeout (5 s) while the discovery of 670 handlers took 8.5 s, so the seeders
failed: barrier now bounded by defaultRequestTimeout + `event=barrier_timeout` WARN + `SlowDiscoveryIT`
(dde7f58f); re-checked with rc2: seeders and projections OK. Artifacts published from the `.evento-bisect`
worktree (version edited to 3.0.0-rc2, uncommitted) to `scratchpad/m2-rc`. Possible follow-up: batch the
catalog writes of a discovery (8.5 s for one bundle on a fresh catalog).

Then the MES (a local checkout, local branch `chore/evento-3.0-trial`, from 2.2.1;
only change: `jakarta.validation-api` in its common module). Its SDK end-to-end suite (153 tests, 11 services
run on the host against a docker stack `mes-trial` with server image `evento-lab-cluster/server:v3h`) failed
56 on the first pass with 2.2.1 and 74 with 3.0 rc3. Causes found and fixed in Evento, in order:
(1) ab0697c1: lock affinity kept every pool connection (17 consumers, pool 8) -> bound maxHeld;
(2) consumers at the head polled every ~50 ms (since 2.x; ~730 tx/s at rest) -> `HeadNotifier` (server, reads
the head every `evento.es.head.poll.ms`) sends `evento:events-appended` with the appended event names,
`HeadSignal` (bundle) wakes only the engines that handle one, capability `head:1`; at rest ~70 tx/s;
(3) bundle departures were cleaned up on Netty event loops (handshake timeouts when 11 services restart) ->
`AutoDiscoveryService` leave executor + one coalesced payload sweep;
(4) every event cost one checkpoint write per consumer -> unhandled events' position written with the next
handled one / at batch end (`EventConsumer.handles`, `SagaEventConsumer.handles`), and a lock is released at
cycle end while the pool has no slot left. MES side (commits b8cf7d411, 275feea21): testcicd fixed for Gradle 9
(outputLocation + testClassesDirs: it ran nothing), maintenance service added to the CI env, createPlant waits
for the projection, microsecond timestamps (KPI projector, selection test), postgres `init: true`,
master-data pool 24. Result: 153/153 on the first pass, empty databases, 4m39s. Published as 3.0.0-rc7 to
scratchpad/m2-rc from the `.evento-bisect` worktree (uncommitted version edits).
Replicated consumers checked afterwards (user): targeted notices left the lane holder's position behind on
events it does not handle, so a read-your-writes query on another replica waited the fetch delay -> such
notices now wake the other engines 500 ms late, coalesced; replicas sharing a pool ran it dry with kept locks
-> a kept lock also yields when HikariCP has no idle connection (9767e275, replica IT in AbstractJdbcConsumerIT
on PG and MySQL). New scenario `MsHighAvailabilityConsumersIT` (evento-lab-ms-it, PG, EVENTO_RUN_JDBC_IT):
3 contexts x 3 replicas, the lane holder (from pg_locks) killed twice per context mid-stream, every event once
and in order per context (4b9378b6).
Then (user: "testa e correggi") the whole lab again. v3c found S04 (and S03 in the rolling upgrade) missing
consumer rows after a fail-back and S07 EU/AM slow during the APAC partition, both from the startup barrier
inside every session's registration: fixed by waiting for it in start()/enable() only (13d0911c), plus a
grace before a departure's cleanup, evento.server.leave.grace-ms 30 s (644d4ae1); OutboundStream.cancel made
idempotent (semaphore overflow seen in DirectStreamIT). v3e on the final code: every scenario as in v3, S04
4/4, S07 100 %, all mixed-version runs as expected (results/V3-SUMMARY.md). Gradle with every IT: 1130 green.

## Payload versioning / upcasting (branch `feat/payload-versioning`, stacked on `feat/query-streaming`, 2026-10-16)

User request (Italian): an enterprise feature to version payloads and use the new versions;
the user's own idea was "create a new class and call it V2", asking for the right strategy and
what Axon does. Axon 4: `@Revision` + `SingleEventUpcaster`/`EventMultiUpcaster` chain on the
raw representation, read time, store never rewritten; Axon 5.2+: `EventTransformation`
(`from(MessageType)` → `to(MessageType)`, separate `rename`, `split` in 5.3), and handling-time
payload conversion first. Chosen (ARCHITECTURE §4.10, decisions 21–23): revision per class +
upcaster chain at read time, with the "V2 class" as a rename step (old class deletable, old
command/query names still routed to the renamed handler). Not done: split, downcasting,
saga-state / view upcasting, metadata changes.

Done: `com.evento.common.versioning` (`Revision`, `Revisions`, `Upcaster`, `Upcasters`,
`UpcastException`); `SerializedObject.revision`; `ConsumerProcessor.setUpcasters` (fetch + DLQ
retries); `BundleInboundDispatcher` upcasts commands/queries, aggregate event streams and
snapshots; aliases via `RegisteredHandler.forPayload`; `CAPABILITY_REVISION` + `RevisionGuard`;
`EventoBundle.Builder.addUpcasters/setUpcasters`. Tests: `UpcastersTest` (common),
`RevisionGuardTest` (bundle), `PayloadVersioningIT` (lab, real TCP: projector, aggregate from
events and from snapshot, events written now, old command and query names).

User docs (asked by the user): evento-doc branch `docs/2.6-query-path-versioning` (sibling repo,
not pushed) adds Payload Versioning and Upcasting, Streamed and Paged Queries, Read Your Writes,
Upgrading to 2.6, the 2.6 memory-bound server properties, and links from @QueryHandler / Query
and View; this repo's README gains two 2.6 sections linking those pages. Bump the dependency
snippets in evento-doc to 2.6.0 at release.

Next: user review → push/PR (stacked on the query-path PR) and the evento-doc PR together.

## Query path overhaul (branch `feat/query-streaming`, 2026-10-15, not committed yet)

User request (Italian): queries must not fill the broker's memory; stream large answers both
through the broker (default, backwards compatible) and point-to-point for systems that support
it; `Page` next to `Single`/`Multiple` (and a stream type); no caching of queries ("straight");
local short-circuit of a bundle's own queries keeping tracing/logging as if through the server;
read-your-writes. Routing by context deliberately **postponed** (user: the same reasoning would
apply to commands). Bundle-side query-result caching was **not** done (contradicts "straight").

Done, all in `CHANGELOG.md [Unreleased]` and ARCHITECTURE §3, §4.2, §4.9, §6 (15–20), §8, §9, §14:

1. Straight reads at the broker (`queryPayloadTypes` in the registration, event fetches too):
   no dedup, no reconnect buffer; callers re-send lost reads (`resendSentBefore`). Dedup cache and
   reconnect buffer bounded in bytes (Spring properties `evento.server.bus.dedup.*`,
   `reconnect-buffer.max-bytes`).
2. Transport: `CompositeByteBuf` reassembly, slice-based chunking, wrapped encoder output;
   end-to-end DEFLATE replies (`PayloadEncoding`, `Request.acceptEncodings`).
3. `Page`/`PageRequest`, `Streamed` (lazy), `QueryStreamBatch`.
4. Local query short-circuit (`BundleClient.answersLocally`), same byte path as remote.
5. Read-your-writes: broker returns event seq + context; `ConsistencyToken` (per context),
   `sendTracked`, `QueryOptions.after/readYourWrites`, `ProjectorConsistencyGate`.
6. Streams via broker: `StreamData/Credit/Cancel/Redirect`, `stream:1` capability, `SerialLane`,
   credit-based flow control, `QueryGateway.stream` → `QueryStream`.
7. Direct streams: `DirectStreamServer`/`Client`, ticket in `Hello.authToken`, broker fallback.

New tests: `StraightQueryIT`, `CompressedReplyIT`, `LocalQueryShortCircuitIT`, `StreamRelayIT`,
`DirectStreamIT` (server bus); `ForwardingDedupCacheTest`; `BundleCorrelationTrackerResendTest`;
`PayloadEncodingTest`, `CodecVersionToleranceTest` additions; `ChunkReassemblerTest` additions;
`QueryResponseCodecTest`, `ConsistencyAndOptionsTest` (common); `ReadYourWritesIT`,
`QueryStreamingIT` (lab).

Next: user review → commit in logical pieces (Conventional Commits) → evento-doc pages
(streaming, pages, read-your-writes, direct streams) → GUI/dashboard for the new broker
meters → a benchmark of broker heap vs answer size (plain vs streamed vs direct) for the thesis.
Open design points: streams do not survive a session change (they fail, by design); RYW with
async `ON_START` handlers waits for quiescence; tracing of a lazy `Streamed` covers the handler
call, not the iteration.

## 2.5.2 released: replies lost on a close right after the write (2026-10-13)

- CI on `main` failed after 2.5.1: `BundleClientFailbackIT.aLargeReplyWrittenDuringTheDrainArrivesWhole`
  got `peer disconnected: big-1`. Not a flake: `MessageInboundHandler` dispatches frames to the
  business executor while the close became `DISCONNECTED` at once on the event loop, so the
  broker's disconnect cleanup could run before an already-received reply was routed (the end of a
  fail-back drain closes right after the last write). Fixed in #254 (`InboundDeliveries`: the
  disconnect waits for pending responses, 2 s grace); `NettyTransportIT` reproduces it
  deterministically. Merged with `--admin` (user's call), released as **v2.5.2**; all release
  workflows green; doc/site snippets and the upgrade guide point to 2.5.2; demo server on 2.5.2.
- evento-todo (`e865299`) on `evento-bundle` / `consumer-state-store-jdbc` 2.5.2 (no code change;
  Spring Boot 3.5 BOM still resolves Netty 4.1.135 and Jackson 2.21.4). Demo rebuilt it from the
  repo (`docker compose build --no-cache todo && up -d --no-deps todo`); smoke test through
  demo.eventoframework.com: create list, query, add todo, delete, no errors in either log.


- **v2.5.1** (dependency-only patch carrying #253): CHANGELOG entry + SECURITY.md, then
  `scripts/release.sh patch`. All workflows green: Maven Central, GitHub Packages, signed boot
  jar / GitHub Release, image `eventoframework/evento-server:2.5.1` (= `latest`).
- **README**: new "Cluster Mode (2.5)" section linking the docs.
- **evento-doc** (`6558916`, pushed to `master`, GitBook syncs): `evento-server/evento-server-cluster`
  is now a section (README + bundle failover/fail-back, exactly-once commands, cells and locality,
  cluster configuration, upgrading to 2.5); Advanced Options, bus configuration, Context,
  Invoker, Saga, Cluster Status, server setup updated; snippets at 2.5.1. Source of truth for
  the content: CHANGELOG 2.5.0 + `evento-lab-cluster/docs/` (Italian) — keep them in sync.
- **evento-www** (`a7a9558`, deployed with `deploy/deploy.sh`): home "Cluster mode" section with
  the lab numbers, hero badge → `#cluster`, get-started snippets 2.5.1.
- **Demo** (`gui.`/`demo.eventoframework.com`): server pulled to 2.5.1 (catalog re-key at boot,
  31 ms); evento-todo moved to 2.5.2 later the same day (see the 2.5.2 entry).
  The compose uses `:latest`, so a plain `docker compose pull evento-server && up -d --no-deps
  evento-server` on the host is the upgrade path.

## Dependency sweep (PR #253, merged into `main`, 2026-10-13)

- The 25 open Dependabot PRs were consolidated into #253 (merged with `--admin`: `main` needs
  1 approving review, which the author cannot give) and closed with a pointer to it.
- Now on: Gradle 9.7.1 (wrapper jar regenerated), Spring Boot 4.1.1 (also the
  `evento-lab-cluster` modules, which Dependabot does not scan), Netty 4.2.17.Final,
  Jackson 2.22.2, Flyway 13.4.0, OkHttp 5.5.0, ClassGraph 4.8.194, JUnit launcher 6.1.3,
  Lombok 1.18.48 (`evento-bundle` now uses the root `lombokVersion`); GUI Angular 22.2.2
  (framework + build/cli), typescript-eslint 8.71.2, Capacitor 8.5.3, marked 18.1.1,
  mermaid 11.17.2, eslint-plugin-jsdoc 64.5.4; Actions setup-java 5.7.0,
  wrapper-validation 6.3.0, CodeQL 4.37.6.
- **Lockstep groups** (bumping one alone fails CI, so batch them): the Angular framework
  packages + `compiler-cli` (exact peer pin → `npm ci` ERESOLVE); `@typescript-eslint/*` +
  `typescript-eslint`; CodeQL `init`/`analyze`/`upload-sarif`. When npm refuses an incremental
  bump, drop those families' entries from `package-lock.json` and `npm install` once.
- Verified: full CLAUDE.md suite locally on JDK 25.0.4, `assemble testClasses`, `ng lint`,
  `ng build`; CI on #253 all green (build-and-test, jdbc-integration-tests, gui-build, CodeQL).
- Not updated: ARCHITECTURE.md's "Gradle" line is a v2.0.0-rc1 snapshot (Boot 3.5.5, Jackson
  2.18.2) and was already stale.

## 2.5.0 release preparation (branch `feat/evento-lab-cluster`, 2026-10-09)

- **Verdict: ready for a minor release (2.5.0)**, not yet merged, tagged or published. Next:
  merge into `main`, then `echo y | scripts/release.sh minor` from `main`.
- CHANGELOG rolled: `[2.5.0] — 2026-10-09` with an "Upgrade notes" section (servers together,
  first-boot migrations and their cost on a large `es__events`, pool sizing / `max_connections`,
  new properties, multi-address fail-over + fail-back default, derived idempotency keys, outcome
  store opt-in, JDK ≥ 25.0.3, N3 deadline drops); fresh empty `[Unreleased]`; compare links for
  2.1.0..2.5.0 added. SECURITY.md current version → 2.5.0.
- Suite with `EVENTO_RUN_JDBC_IT=true` on JDK 25.0.4.1 (standard list with the full
  `:evento-server:test`, every `evento-lab-cluster` module, `netty41Test`), run twice from
  `cleanTest`: **761 tests, 0 failures, 20 skipped** both times (S00..S18 gated on
  `EVENTO_LAB_CLUSTER`, `CommandLatencyBenchmarkIT` on `EVENTO_RUN_BENCH`). `assemble -x test`
  (CodeQL's build) green; GUI `npm ci`, `ng lint`, production build green (the GUI output is
  gitignored and built by release.yml, nothing to commit).
- Publication: only transport-api, transport-netty, common, bundle, consumer-state-store-jdbc
  publish (Central + GitHub Packages); no lab module has `maven-publish`. New public classes are
  all in those jars.
- Upgrade smoke (Docker, PG 17): `server:before` (= v2.4.6) + 2.4.6 lab bundles wrote 14 events
  and the old catalog; the new server migrated it at boot (N1 re-key 29 ms, PK, idempotency
  column/index), the 2.4.6 bundles re-registered and ran create / add item / complete (saga +
  payment service) on old and new aggregates; then 2.5.0 bundles: keyed retry answered by
  `idempotent_replay`, outcome store row written. Second boot: no-op. A 2.4.6 server still boots
  on the migrated DB (catalog writes would fail, as documented).

## Command latency, phase by phase (branch `feat/evento-lab-cluster`, 2026-10-09)

- **Instrumentation (permanent):** `evento.server.command.phase{phase,keyed}` timers + DEBUG
  `event=command_phases` (logger `com.evento.server.es.phases`), via `CommandPhaseMetrics` and
  `BusLifecycle.RequestTiming` / `TimedRequestHandler`; bundle side `EventoBundle.getLatencies()`
  (`BundleLatencies`, `LatencyHistogram`, no Micrometer); lab `GET /lab/latency`,
  `EVENTO_PHASE_LOG_LEVEL`. Tests: `CommandPhaseMetricsIT`, `LatencyHistogramTest`.
- **Measured** (`evento-lab-cluster/docs/command-latency.md`, raw data `results/command-latency/`):
  local (`CommandLatencyBenchmarkIT`, opt-in `EVENTO_RUN_BENCH=true`) p50 7.2 ms client RTT (append
  with fsync 3 ms; JDBC RT 0.48 ms); 8 in flight 19 ms (append queues on CPES `es-lock`). Lab (S00
  6/min/region, keyed): add item p50 EU 97, AM 595, APAC 1008 ms = ~6–7 WAN round trips + sync
  replication. Two of them are Hikari `isValid` on borrow (idle > 500 ms): with
  `-Dcom.zaxxer.hikari.aliveBypassWindowMs=60000` APAC add item 1128 → 847 ms.
- Next (ranked in the doc): no borrow validation (config), unlock after reply, verify folded into
  the append on the lock connection, lock+story in one statement, snapshot lookup folded into the
  story query, `es-lock` not held across the sync-replication wait (G9).

## G5 inbox + key round trips (branch `cluster/idempotency-inbox`, 2026-10-09)

- **Outcome store for keyed service commands** (bundle side, inbox pattern):
  `EventoBundle.Builder.setServiceCommandOutcomeStore`, `JdbcServiceCommandOutcomeStore`
  (`evento_v2_service_outcome`, Flyway V2), `ServiceCommandOutcomes.recordWith` to record in the
  handler's transaction. Closes the last G5 window (handler ran, event not stored).
  `ServiceOutcomeReplayPostgresIT` (failed append; server death + lease takeover).
- **Key checks in round trips the command already makes**: keyed aggregate 2 ES statements = unkeyed
  (was 4); keyed service 2 vs 1 unkeyed (was 6). `IdempotentCommandPostgresIT` counts them at the driver.
- **Lab `after-inbox`**: S00 496/496, p50 AM 667–704 ms / APAC 1135–1220 ms (after-g5n16 834–879 /
  1359–1472); S03/S07 0 payments twice (S03 hit the window once, answered from the store); S14 0 keys
  twice (4/4 retries 2xx at 2000 ms); **new S18** hits the window on purpose: 3 hits, 0 re-executions,
  3 with `EVENTO_SERVICE_OUTCOME_STORE=off`. Numbers: `results/AFTER-SUMMARY.md` §"Re-run with the
  service outcome store", COMPARISON.md `after-inbox` column.
- **G1 reworded as a design choice** everywhere (each server routes to its own bundles; regional
  connectivity; the cell is the intended topology; a mesh is an option, not a fix owed).
- Open: outcome store per cell (a retry routed to another cell would miss it); effects outside the
  handler's DB need the key passed on; keys/outcomes never expire; mixed-version roll-out windows
  (pre-G5 servers, and pre/post round-trip-change servers); APAC p99 wider in this one S00 run.
- Next: N4 lane affinity, N15 deadline-bound `lock_timeout`, repeat S08 (N17), S15 staleness gate,
  key/outcome retention.

## G5 + N16 measured on the Docker lab (`after-g5n16`, 2026-09-30)

- Full suite with `EVENTO_RUN_JDBC_IT=true` (transport-api/netty, server, common, bundle, JDBC state
  store, lab, lab-ms-it, every evento-lab-cluster module): **716 tests, 0 failures, 18 skipped** (the
  scenario classes, gated on `EVENTO_LAB_CLUSTER`).
- `:after` rebuilt from the working tree; S00, S02, S03, S05, S07, S13, S14 (+ kill 2000/150 variants),
  S16 re-run on fresh stacks. S03/S07/S13/S14 also on `:before` (`before-g5n16`, 2.4.6 + current lab).
  Numbers: `results/AFTER-SUMMARY.md` §"Re-run with idempotency keys"; side by side in COMPARISON.md.
- **N16 works end to end:** S03 8/8 APAC JVMs and S13 7/7 EU JVMs failed back without restarts (last
  55.7 s / 53.3 s after the server was ready); handlers before gateways; 0 failed / suspended /
  reactive; no leaked probe sessions; no `no handler for`.
- **G5 works end to end:** S14 (kill 3000 ms) 0 keys twice, 4/4 stored retries 2xx via
  `idempotent_replay stage=before_lock`; S03/S07 0 duplicate events and payments. At 2000 ms no command
  reached the append on a fresh stack (keyed commands are slower on a cold stack), kept as
  `after-g5n16-kill2000`. Residual window (service handler ran, event not stored) not hit.
- Costs: keyed commands from remote cells pay ~1 RTT more (S00 p50 APAC 1.36–1.47 s vs 1.16–1.18 s).
  No regressions in S02/S05 (0 deadlocks, lock pool never exhausted); S16 unchanged (N4 still open).
- No framework or harness change was needed; docs, FINDINGS, CLUSTER-READINESS, L5 and slides updated.
- Next: N4 lane affinity, N15 deadline-bound `lock_timeout`, repeat S08 (N17), S15 staleness gate.

## N16 fail-back review fixes (branch `cluster/failback-fixes`, 2026-09-29)

- Adversarial review of N16 addressed: startup gate opening mid-drain no longer kills sagas /
  observers (enable latched + deferred, notifications pass the drain); reactive switch on a
  "no handler" reply (callers wait only the jitter range extra, not a window); `CLOSING`/`CLOSED`
  final (no zombie supervisor after `stop()`); probe connect cannot leak a channel; 3 refused
  switches suspend fail-back until a READY on endpoint 0; server answers probes only when ready
  (Spring readiness); drain counts replies until written; `RequestNotSentException`; probe logs
  at DEBUG; probe event loop released on give-up.
- Tests: `BundleClientFailbackIT` (14 cases), `ProbeConnectionIT` (3), `BusProbeReadinessTest`
  (2), `StartupDuringFailbackIT` (evento-lab, 1). Docker lab still not re-run.

## N16 fail-back (branch `cluster/failback`, 2026-09-29)

- `ConnectionSupervisor` probes endpoint 0 while READY elsewhere (TCP + transport `Ping`, never
  `Hello`), fails back after a 30 s stability window + jitter (+ one window for handler-less
  bundles), draining in-flight work first. Config on `BundleClientConfig` / `BundleClient.Builder`
  / `EventoBundle.Builder.setFailback*`; lab env `EVENTO_FAILBACK_WINDOW_S`. Details: ARCHITECTURE
  §4.3, CHANGELOG [Unreleased].
- Tests: `BundleClientFailbackIT` (7 real-TCP cases), `BundleClientConfigFailbackTest`.
- S03 and S13 now wait for and observe the fail-back; **not yet run on the Docker lab**.
- Residual: per-bundle (not per-cell) return, so a cell is briefly split (G1); no fail-back
  behind a single-address VIP.

## Completeness review of the lab (2026-09-29, latest)

- **Checked and passing:**
  - One generic consumer class per role (`OrderProjector`, `CatalogProjector`, `PaymentSaga`,
    `NotificationObserver`), split only by `setComponentContexts`. No per-region class is left
    outside `results/_archive-role-based/`.
  - `ALL` is a single global lane: two competing replicas, fan-out to 3 regional DBs.
  - S00..S17 each have `before/` and `after/` `report.md` + `summary.json`.
  - Slide numbers match `summary.json` (S00 acks 227/319 → 492/492; S06 curve; verdicts 58/16/4/2
    → 73/5/0/2).
  - All 16 Mermaid blocks parse with mermaid 11 (a negative control was rejected).
  - 259 relative links in `evento-lab-cluster/**.md` and `.claude/*.md` resolve.
  - The standard test suite (CLAUDE.md) plus the `lab-*`/`order-*` module tests: BUILD SUCCESSFUL;
    301 tests re-executed, 0 failed, 10 skipped (the rest were up to date).
- **Fixed:**
  - The slides and the guide number L0..L5 differently: the slides group by scenario, the guide by
    topology. The mapping is now in the levels slide and in `docs/slides/README.md`.
  - The slides were not linked from `evento-lab-cluster/README.md` or `docs/README.md`.
  - The "Status after fixes" section of `CLUSTER-READINESS.md` still said "to be re-run". It now
    points to `results/COMPARISON.md`.
- **Open (bigger):**
  - Per-region replicas. Only `order-command-eu-b` (profile `replica`, S02) and the two `ALL`
    lane replicas run more than one JVM for the same lane. Regional query and saga lanes have one
    JVM each, and no scenario kills one and checks lane takeover inside a cell. A
    `replicas`-profile set (`order-query-*-b`, `order-saga-*-b`) and an S02-style run would close
    this.
  - The functional gaps listed below (G1, G5/N14, N4, N15, N16, N17, S15).

## Cluster-mode guide (2026-09-29)

- `evento-lab-cluster/docs/` (Italian): `README.md` (index, reading path, bundle × level matrix),
  `L0-single-server.md`, `L1-server-ha.md`, `L2-cells.md`, `L3-multi-region-contexts.md`,
  `L4-db-failover.md`, `L5-limits-roadmap.md`, `config-reference.md`, `contexts.md`,
  `chaos-scenarios.md`. Mermaid flowchart + sequence diagram per level; configuration shown as
  compose fragments of the same images (L3 copied from `docker/compose.yaml`); every limit links
  to `results/<S>/{before,after}/report.md`. Linked from `evento-lab-cluster/README.md`.
- Documented but **not measured**: the async ES promotion (S08 with `S08_PROMOTE=es-pg-apac`) and
  the per-region `ALL` lanes alternative (B in `docs/contexts.md`, configuration only:
  `EVENTO_BUNDLE_ID=order-query-catalog-<cell>`).

## Full chaos run on `:after` + before/after comparison (2026-09-29)

- **All 18 scenarios S00..S17 (S15 included)** ran on `LAB_TAG=after`; each has
  `evento-lab-cluster/results/<S>/after/`. Summary: `results/AFTER-SUMMARY.md`; side by side:
  `results/COMPARISON.md`. S03, S07, S08, S12 and S13 were re-run on `:before` with the changed
  harness, so every pair is comparable.
- **Fixed end to end:** G2 (S03 APAC 44/44, first ack 10.3 s), G3 (S05 0 deadlocks), N11 (S07
  EU+AM 41/41 during the APAC partition, `:before` 0/16), G4 (S14 0 failures after ≥ 25 s), G7/N12
  (S04), G8 (0/7 fresh starts need the repair, `:before` 7/7), G9 (S00 492/492, 9.35 appends/s; S06
  6.55/s at 300 ms against 1.65), G13 (S13 C/B), G14 (S10), G15/G16/N10 (S11), N3 up to the append.
- **Still broken:** G1 (S01), G5 (S14 8 keys stored twice), N4 (S16 lane hops, fan-out 10.2 s), the
  fetch staleness gate (S15), and the new ones:
  - N14 (High): saga retries after `BrokerChangedException`/partition run the payment twice (S03,
    S07).
  - N15 (Medium): commands commit after the caller's deadline while waiting on `es-lock` (S06:
    31).
  - N16 (High): no failback after endpoint failover; cells stay on remote servers.
  - N17 (Low): ES promotion outage 15.1 s vs 7.6 s.
- **Lab defects found and fixed (L19..L24):**
  - L19: S12 idle-CPU noise.
  - L20: S07 idle-lane stall.
  - L21: S13 had no cluster-name variant; S03's in-flight check.
  - L22: placement restore before each scenario.
  - L23: lb misrouting after a failed re-attach.
  - L24: promoted ES replica waited for itself as sync standby. This lab defect, not G3, was
    behind the `:before` S08 "no write".
- **Next:**
  - idempotency key (G5/N14);
  - deadline-bound `lock_timeout` on the append (N15);
  - a fail-back probe (N16);
  - lane affinity (N4);
  - repeat S08 3× per image set (N17).

## Full chaos run on `:before` (2026-09-29)

- **All 18 scenarios S00..S17 (S15 included)** ran on `LAB_TAG=before`; each has
  `evento-lab-cluster/results/<S>/before/`. The summary is in
  `evento-lab-cluster/results/BEFORE-SUMMARY.md`.
- **Confirmed on 2.4.6:** G1, G2, G3, G4, G5, G7, G8 (every one of 5 fresh starts, 2–3 JVMs each),
  G9, G13, G14, G15, G25, N3, N10, and the fetch staleness gate.
- **Not observed:** G10 (the global volume is capped by G9), G11, G6 forks.
- **S00:** 227/319 acked (71 %), p50 AM ~26 s, APAC ~30 s, 5.2 appends/s. `:after`: 498/498.
- **S16:** lane takeover 7.7 s (`:after` 5.2 s).
- **New findings:**
  - N11 (High): a silent APAC partition stopped appends cluster-wide for 90 s (S07).
  - N12 (High): a stale NodeLeft wiped a shared bundle id's consumers in every cell (S04 B), and
    the repair cannot converge.
  - N13 (Medium): handshake supersede loop after the pause.
- **Harness fixes (L14..L18):**
  - L14: saga and observer handler rows are now in the repair check.
  - L15: S11 GUI attribution.
  - L16: the driver's repair ran WSL bash.
  - L17: S14's G5 verdict needs an ambiguous command.
  - L18: S15 skews the clock behind, with a libfaketime image (`docker/faketime/Dockerfile`,
    `S15_IMAGE`).
- **Next:**
  - the same S01..S15 on `:after`, with priority on S07 (N11), S04 (N12, N13), S08 and S14;
  - the SQL trace for N9.

## Per-bundle lab integrated on Docker (2026-09-29)

- **Images:** `:after` (working tree) and `:before` (`FRAMEWORK_REF=e7b823fe`, 2.4.6) built from the
  same lab sources; `Contexts.WILDCARD` is the literal `"*"` again so the lab compiles against both.
- **`:after` stack:** all 36 containers healthy at the first `up`, **no catalog repair needed**
  (`REPAIR_CATALOG=false`, G8 closed end to end); 17 consumer ids per context, `EUROPA`/`AFRICA`
  from one JVM, one `order-query_CatalogProjector_1_ALL` lane (at most one lock holder per sample),
  fan-out once to all 3 regional DBs, lb routing for 7 regions, in-cell reads, WAN toxics,
  replication and the connection budget (120 peak vs 200) verified:
  `evento-lab-cluster/results/_integration/after/checks.md`.
- **Scenarios on `:after`:** S00 (`after-smoke`) 498/498 acked at the load that saturated `:before`
  (p50 AM 0.72 s, APAC 1.12 s), I1..I6 pass; S16 and S17 pass with every observation as expected.
- **`:before` stack:** starts; `endpointFailover`, `expectedClusterName`, `zone` unavailable; G8
  lost 2 JVMs' consumer rows and `repair-catalog.sh` was still needed:
  `results/_integration/before/checks.md`.
- **Harness fixes:** `repair-catalog.sh --check` silently passed on a pre-N1 query (L10), I7's
  catalog read (L11) and its gateway expectation (L12). New `scripts/integration-checks.sh`.
- **New findings** (`evento-lab-cluster/FINDINGS.md`): N6 consumer registration lags health by up
  to ~25 s; N7 `evento_v2_consumer_state.updated_at` never updated on commit; N8 send-only bundles
  have no `core__bundle` row; N9 remote-cell commands still cost ~7-9 RTT after G9; N10 pre-fix
  dashboard collapses consumers per component.
- **Next:** remaining scenarios on `:after` and `:before` (S01..S15), SQL trace for N9, the small
  framework fixes N7/N8.

## Review fixes on the cluster framework work (2026-09-29)

- **Handshake:** a Hello is validated before any registration (`HandshakeHandler.validate` /
  `reply`); a rejected one no longer publishes NodeJoined/NodeLeft for a live instanceId (that
  wiped its catalog via the presence release, G7). Zones are token-tagged, recorded after
  registration and forgotten only by the session that set them.
- **`PgDistributedLock`:** one permit per lock-pool connection (`maxConnections` ctor arg), so
  `tryAcquire` never waits and `acquire(key, maxWait)` keeps to `maxWait`; abort+close on a
  failed post-grant attempt (no more lost pool slots); keys colliding with `hashtext('es-lock')`
  are remapped; `lock_acquire_timeout` WARN only when the lock's own bound ran out.
  `evento.lock.acquire.timeout.ms` is a Spring property now.
- **N3:** `before_append` drop only for aggregate commands; service events are always stored once
  the handler ran (forward waits the command's own timeout). Deadlines on the monotonic clock
  (`Frame.receivedAtNanos`, `BusLifecycle.monotonicMillis()`). Docs say callers normally see
  `RequestTimeoutException`, not `RequestExpiredException`.
- **Ops:** pools 20 (min-idle 5) + lock 10; PG >= 12 checked at boot; CPES append without
  `MATERIALIZED`; `spring.sql.init.mode=never` fails fast on a pre-N1 catalog, with shipped
  `db/upgrade/*.sql`; presence stale-after vs heartbeat checked, 2 scheduler threads; WARN on the
  shipped `evento.cluster.name`. GUI component page handles the 409 candidate list. Lab compose
  pins the lock pool to 16 to stay comparable with archived runs.

## Lab bundles merged; completeness check (2026-09-29)

- **`lab/bundles` merged** into `feat/evento-lab-cluster` (it had been finished in its worktree
  but never merged, which is why `AfricaOrderProjector` & co. were still on the lab branch). The
  role-switched `evento-lab-cluster-app` (EVENTO_ROLE, one projector class per region,
  `RegionOrderProjection`, `GlobalOrderProjector`) is gone; the lab is now `lab-api`,
  `lab-support` and five bundles (`order-command|query|saga|observer|gateway`), each deployed by
  env only. Regions are contexts of one `OrderProjector` via `setComponentContexts`; the literal
  context `Contexts.GLOBAL = "ALL"` has one lane (`order-query_CatalogProjector_1_ALL`) fanning
  prices out to the three regional app DBs with a per-target `last_seq` guard.
- Follow-ups: `Contexts.WILDCARD` now points at `Context.WILDCARD` (not the deprecated alias);
  CLUSTER-READINESS folder layout updated to the as-built modules.
- Standard suite + all lab-cluster module tests green (`CatalogStoreIT` on real Postgres;
  S00..S17 scenario tests skip without a running lab).
- **Still open (bigger):** images not rebuilt / scenarios not re-run on the bundle topology;
  no `after/` results for any scenario (only `before/` for S00, S01, S05, S06, S11, S12);
  S16/S17 never run; no complexity-tiered docs, diagrams or HTML slides under
  `evento-lab-cluster`; the old containers (`region-*`, `cell-core-*`, `saga-*`) from the
  pre-split image may still be running and must be torn down before `scripts/up.sh`.

## Multi-region cluster: framework batches 1 and 2 on `feat/evento-lab-cluster` (2026-09-29)

- **Batch 1 merged** into the lab branch (merge commits, no rebase): `cluster/consumer` (G10,
  G11), `cluster/es-locks` (G3, G6 PK, G9, G14, G15, G19, dedicated lock pool),
  `cluster/discovery` (G7 presence table, G8, G16, telemetry sweep), `cluster/client-failover`
  (G2, G4, G13, G22), `cluster/locality` (G12). Conflicts were the changelog, the discovery
  services (now take the shared `PgDistributedLock` bean) and `MultiServerCatalogIT` (moved to
  the Testcontainers 2.x `PostgreSQLContainer` of Boot 4.1's BOM).
- **Batch 2:** N1 (components keyed per bundle, `core__component.id = bundle:name`, in-place
  migration in `AdvisoryLockedSchemaInitializer`, GUI links by `componentId`); `Context.WILDCARD`
  with `Context.ALL` deprecated (it is `"*"`, not a context named `"ALL"`); N3 (caller deadline
  = frame arrival + `Request.timeoutMillis`, drops at queued / lock_wait / before_forward /
  before_append, `RequestExpiredException`, `evento.server.requests.expired{stage}`).
- Per-gap status: `.claude/CLUSTER-READINESS.md` "Status after fixes". Architecture: §4.6–4.8,
  decisions 12–13.
- **Next:** rebuild the lab images from this branch and re-run the scenarios (the lab app itself
  is being refactored to per-responsibility bundles with contexts from config in the
  `lab/bundles` worktree); still open: G1, G5 (idempotency key), G6 fence, N4 (global lane
  placement), G17, G25.

## 2.4.6 prepared — watermark holes + broker identity check (2026-09-05, latest)

Both changes came out of one production incident on a marketplace (12 projectors
in WATERMARK mode, evento 2.4.5), diagnosed the same day:

- **Burned sequence numbers pinned the watermark.** 7,582 numbers burned by rolled-back
  inserts on 09-03 left the first hole at 2239510; all twelve projectors sat at 2239509
  for two days with read models current and every restart replaying 124k events each —
  which OOM-killed the 2 GB broker at the next deploy. The same pin had happened on 08-29
  and been cleared by a manual seed. Fix: `InFlightTracker.recordAbsent(batch)` closes the
  numbers a batch proves missing, called right after each fetch. Five new tests in
  `WatermarkCheckpointTest`. Operationally the stuck checkpoints were moved with a guarded
  `UPDATE evento_v2_consumer_state` (script kept in the market repo, `deploy/`).
- **Split-brain onto another project's broker.** With the real broker dead for 22 s the
  bundle's reconnect resolved `evento-server` (shared Docker network, same service name in
  the demo stack) to the demo's broker and registered there: 1h40m of production events in
  the demo store, projectors "head reached" against an empty store, counter sales failing
  with AggregateNotInitialized. Fix: `expectedServerInstanceId` checked at handshake
  (`ConnectionSupervisor.performHandshake`), refused before registration, run loop keeps
  dialing. `BundleClientIdentityIT` over real TCP. The deployment fix was pinning the app
  to the broker's container name; the framework fix makes the same mistake loud.
- Follow-ups NOT done here: an interval structure for `completedAboveWatermark` if
  burned ranges ever get large (today: a `TreeSet<Long>` per number); a bus auth token on
  brokers that share a network; the broker's `-Xmx2g` and `evento_es_fetch_concurrency=8`
  under a 12-projector replay.
- Release: changelog rolled to [2.4.6] before tagging; cut with
  `echo y | scripts/release.sh patch` once the full suite is green.
 Branch `next` merged to `main`; v2.0 rewrite complete.
`evento-cli` **and** `evento-parser` modules deleted; deployment/autoscaling surface removed.

## v2.4.5 released — the Netty-4.1 fix is out; whole stack aligned (2026-08-06, latest)

**v2.4.5 cut** via `echo y | scripts/release.sh patch` (release.ps1's confirm prompt can't be
answered from a non-interactive harness; the bash twin is identical). Changelog rolled to
[2.4.5] *before* tagging, per the new convention. All three tag workflows green (Release with
signed jar assets, Maven Central, CI). **The release.yml Actions bumps flagged after the
2026-08-01 sweep (login/build-push/metadata/gh-release) got their first real tag exercise and
worked** — that watch-item is closed.

- **Downstream aligned to 2.4.5**: evento-doc snippets (`6662aa3`), evento-www get-started
  (`9aa86c5`), evento-todo (`8225f63`). Docs bumped urgently on purpose: they pointed at
  2.4.4, which breaks unpinned Boot apps.
- **The demo now runs 2.4.5 UNPINNED on Boot's managed Netty 4.1.135** — the netty.version
  override was deliberately removed, so the live demo is the consumer-side regression proof
  for the 4.1-compat fix (alongside the framework-side `netty41Test`). Verified: build
  resolves 4.1.135, bundle READY and stable (0 reconnects/90s), demo 200.
- Redeployed via deploy.sh + the (still-manual) `compose pull evento-server`; server image
  now 2.4.5. During the server-container swap the bundle briefly cycled
  READY→RECONNECTING(post_session) and the server logged one `duplicate key … core__bundle_pkey`
  — **transient restart-window churn only**, self-healed, zero recurrence. If that error ever
  shows *steady-state*, treat it as a real discovery-registration bug, not noise.

## ⚠️ 2.4.4 breaks Boot apps (Netty 4.1 BOM) — fixed on main, needs 2.4.5 (2026-08-05, latest)

**Found during the live redeploy: evento-bundle 2.4.4 cannot start inside a Spring Boot app
that doesn't pin Netty.** Boot's BOM manages `io.netty:*` down to 4.1 regardless of what
`evento-transport-netty` declares, and the 2.4.4 deprecation migration used the 4.2-only
`MultiThreadIoEventLoopGroup` — the demo crash-looped with `NoClassDefFoundError` the moment
its image was rebuilt against 2.4.4. **The framework's CI can never see this**: it resolves
Netty 4.2 directly; the downgrade exists only in consumer apps.

- **Live demo fixed first** (evento-todo `6cc252d`): `ext['netty.version'] = '4.2.16.Final'`
  — the documented 2.4.4 workaround. Demo verified healthy (bundle READY, projector head
  reached, https://demo.eventoframework.com 200).
- **Framework fixed on main** (`0b835c38`, unreleased — **cut 2.4.5**): event-loop
  construction back on 4.1-compatible `NioEventLoopGroup` via `NettyEventLoops` (deprecation
  suppressed there with the rationale). `WRITE_BUFFER_WATER_MARK` stays — exists in 4.1.
- **Permanent guard: `:evento-transport-netty:netty41Test`** — full transport suite with
  `io.netty:*` forced to 4.1.124.Final, wired into `check` AND added explicitly to ci.yml
  (its "Run core tests" step lists test tasks; `check` never runs). Verified both ways:
  fails with the exact NoClassDefFoundError on the broken code, passes on the fix.
- **The rule this pins: transport code must stay Netty 4.1-source/binary-compatible** until
  the framework can demand a 4.2 baseline from user apps. Watch for it in future
  "modernisation" passes — this was exactly one.
- Redeploy itself (the original ask): `deploy/deploy.sh` rebuilt www + todo;
  **evento-server needed an explicit `compose pull`** — neither deploy.sh nor
  reset-demo.sh pulls `:latest`, so the server container had been running a stale image and
  would have stayed stale forever. Worth adding a pull to deploy.sh someday. Site verified
  serving the 2.4.4 snippets; server on the fresh image (`-XX:+ExitOnOutOfMemoryError`
  entrypoint visible in `docker ps`).

## v2.4.4 released; docs/site/demo aligned (2026-08-05, earlier)

**v2.4.4 is out** (user-cut via the repaired release script; all release workflows green;
artifacts confirmed live on Maven Central — the demo resolves them). Ships the
PgDistributedLock race fix, the esbuild GUI build, and the deprecation/Gradle-10 work.

**Version-reference sweep across the four repos** (the framework's own README badges are
dynamic off `version.json`, nothing to do there):

- **CHANGELOG.md had drifted badly**: `[Unreleased]` held everything since 2.4.0 — five
  releases went out without rolling it. Now split by actual tag content (`git log` between
  tags): parallel consumers/capacity/codec-leniency → 2.4.0; OOM-zombie + stale-fetch +
  discovery-FK fixes → 2.4.1; **2.4.2 is a re-cut of 2.4.1 after its release pipeline run
  failed** (no code delta — worth remembering when reading tag history); startup gate →
  2.4.3; lock fix + toolchain → 2.4.4. SECURITY.md supported row → `2.x (current: 2.4.4)`.
  **Roll the changelog as part of every release from now on.**
- **evento-doc** (`f513b8f`): the 5 copy-paste dependency snippets (quick-start gradle+maven,
  tutorial setup, both JDBC state-store pages) were pinned at 2.3.1 → 2.4.4. Historical
  "since vX" notes deliberately untouched; compose examples track `:latest`. The 2.4.3
  startup-gate feature was already documented (projector/README.md).
- **evento-www** (`f6fce09`): `src/pages/get-started.astro` snippets 2.3.0 → 2.4.4 (the two
  spots its CLAUDE.md lists under "facts to keep accurate"). dist/ is gitignored — stale
  local builds there are noise. Astro build verified.
- **evento-todo** (`929c782`): evento-bundle + consumer-state-store-jdbc 2.3.0 → 2.4.4 in
  build.gradle, README 2.2.2 → 2.4.4. `gradlew build` + aggregate tests green against the
  Central artifacts.
- **⚠️ The live site/demo are NOT redeployed by these pushes.** thoth-3 (87.98.218.66,
  `/opt/evento-www`) updates only when `deploy/deploy.sh` runs there (git pull + compose
  up --build; the todo image builds from the public GitHub repo, evento-server pulls
  `:latest`). No SSH from this session — the user must run the deploy.
- Note: `../evento-todo-list` is a second clone of the same evento-todo remote (dirty, 2
  files) — left untouched; work in `../evento-todo`.

## GUI on the esbuild application builder — webpack removed (2026-08-05, latest)

`d632b7a5`: the deferred follow-up from the warning sweep, done. `ng update --name
use-application-builder` + manual follow-through; all angular.json targets now on
`@angular/build:*` and `@angular-devkit/build-angular` (webpack) is out of devDependencies.

- **The one trap, exactly as predicted: output layout.** The application builder defaults to
  a `browser/` subfolder under outputPath — with CI green — which would have broken the boot
  jar's embedded GUI at runtime. `outputPath.browser = ""` pins files back at
  `evento-server/src/main/resources/public/` root. If this migration is ever redone, that is
  the line that matters.
- karma stays as the test runner: builder → `@angular/build:karma` (its `polyfills` must be an
  **array**), karma.conf.js drops the build-angular framework/plugin (builder injects its own).
  Bootstrap verified headless (0 specs, same as before).
- Dead protractor surface deleted (e2e target pointed at a nonexistent builder): e2e/ folder,
  jasmine-spec-reporter, ts-node, @types/jasminewd2; also karma-coverage-istanbul-reporter
  (never loaded by karma.conf.js).
- **Numbers:** prod build 64s → 16s local / 8.7s in CI; initial bundle ~2 MB → 265 kB raw /
  61 kB transfer (~115 lazy chunks — Ionic components now code-split). npm ci deprecation
  warnings 10 → 3; survivors are karma 6.4's own glob@7/rimraf@3/inflight, frozen upstream.
  When the app grows real specs, `@angular/build:unit-test` (vitest) clears those too.
- Validated: zero build warnings, public/-root layout (index.html, assets/, svg/, i18n),
  brand palette still wins the cascade in the built styles, headless render (login + i18n),
  lint clean, fresh CI run green. ci.yml/release.yml unchanged (they call `npm run build`).

## CI warning sweep — logs now clean (2026-08-05, earlier)

Went through the latest green CI logs hunting warnings; three commits (`f91fea1d` gui,
`bb8361a1` deprecations, `7d280bc8` gradle) cleared every solvable one. Verified against the
fresh post-push CI run: zero NG8113, zero Sass deprecation, zero javac deprecated-API notes,
zero "Deprecated Gradle features", zero direct-dep npm deprecations.

- **gui**: NG8113 unused imports trimmed (3 components). **The Sass fix mattered more than it
  looked**: `global.scss`'s deprecated `@import "theme/variables"` was a *double emission* of
  the brand tokens, and its position was the only thing letting the brand beat Ionic core.css's
  default `:root` palette (styles-array entry loads *before* ionic css, so it always lost).
  Ionic css + tokens now load via angular.json's styles array in explicit cascade order;
  verified in the built bundle (single `#002121` primary, after Ionic's `#0054e9`).
  `platform-browser-dynamic` removed (main.ts → `platformBrowser`, dev `aot:true`, test.ts →
  `platformBrowserTesting` + explicit `@angular/compiler`); `@angular/animations` (no imports)
  and `@types/cytoscape` (stub) dropped. Runtime-validated headless (login renders, i18n ok).
- **Netty 4.2 API**: `NioEventLoopGroup` → `MultiThreadIoEventLoopGroup(NioIoHandler.newFactory())`,
  watermark options → single `WRITE_BUFFER_WATER_MARK`, in both transports.
  `BundleClientIT`'s TLS test → `netty-pkitesting` `CertificateBuilder`; needs
  `setIsCertificateAuthority(true)` or the builder throws and **the test's no-provider
  Assumption silently converts the failure into a skip** — it sat skipped=1 in the "green" run
  until the result XML was read. 8/8 run now. Watch that Assumption if the test "passes"
  suspiciously fast.
- `PerformanceStoreService`: deprecated `JdbcTemplate.query(sql, Object[], mapper)` → varargs.
- **Gradle 10 prep**: all 27 Groovy space-assignments (`group 'x'` etc.) converted;
  `--warning-mode all` clean. **This broke both release scripts** (caught next session):
  `scripts/release.sh` + `release.ps1` read/bump the root version with patterns anchored on
  `^version 'x.y.z'`, which the sweep rewrote to `version = 'x.y.z'`. Fixed in `d3fb013c` —
  patterns now tolerate either style so the pair can't be broken by this again; bump
  normalises to the `=` form; validated end-to-end (dry run to the confirm prompt reads
  2.4.3 → computes 2.4.4). Lesson: `build.gradle`'s version line is parsed by tooling
  outside Gradle (release scripts; `dev-local.sh` survived only because awk splits on
  quotes) — grep `scripts/` before touching its shape.

**Known-unsolvable warnings left in CI logs (all upstream):** lombok + Jazzer `sun.misc.Unsafe`
notes; npm transitive deprecations (rimraf/glob/inflight — they come with the webpack-based
`build-angular:browser` builder); the 3 hono/MCP moderates inside `@angular/cli`; npm
`allow-scripts` policy notes. **The one worthwhile follow-up: migrate `angular.json` from the
deprecated `build-angular:browser` (webpack) to `@angular/build:application` (esbuild/vite)** —
Angular 22.1 already ships the toolchain (rolldown/oxc/lightningcss landed in the lockfile);
that migration clears the builder deprecation AND the transitive npm warnings, but it changes
bundling behaviour (styles order, allowedCommonJsDependencies, output layout feeding
`evento-server/src/main/resources/public/`) so it deserves its own session with runtime checks.

## PgDistributedLock release() race fixed + Dependabot queue emptied (2026-08-05, earlier)

**Issue #216 closed** (`d15325eb`, `fix(common)`, on `main` unreleased): under concurrent
publishing through one key (`EventStore` funnels all service commands through `"es-lock"`),
`release()` intermittently threw `IllegalMonitorStateException: No lock held for key` from a
thread that legitimately held the lock — thrown from `lockedArea`'s `finally`, it also replaced
the critical section's real outcome (successful `publishEvent` reported as a 500) and skipped
`pg_advisory_unlock`, leaking the session-level advisory lock. Root cause: `release()`
decremented the wrapper's queue count and unmapped it in **two separate steps**, so a concurrent
`acquire()`'s `compute` could join a wrapper about to be unmapped. As old as the class; 2.4.x's
`BusBusinessExecutor` just pushes enough concurrency through it to hit the window in practice.

- New `exitQueue(key)`: decrement + removal inside one `locks.compute` (same bin lock as
  `acquire`'s `compute`). A holder's own +1 keeps the count above zero between acquire and
  release, so its wrapper can never be unmapped underneath it. Also applied to the rollback
  paths of `acquire()`/`tryAcquire()`, which had the same non-atomic pattern.
- `lockedArea`/`tryLockedArea` release via `releaseWithoutMasking`: a release failure is
  suppressed onto an in-flight exception or logged (`event=lock_release_failed`) after a
  successful critical section — cleanup can no longer turn applied work into a reported
  failure (which invites a retry of work that already happened).
- With the race fixed, `release()`'s null-wrapper branch genuinely means
  release-without-acquire, and skipping the PG unlock there is correct.
- `PgDistributedLockTest` (evento-common, embedded mode — null DataSource, no PG): the
  8-thread × 5000-iteration single-key hammer was **verified failing on the pre-fix code**,
  and pins mutual exclusion via an unsynchronized counter. Distributed half stays covered by
  `PgDistributedLockIT` (jdbc module). **Ships in the next release** — the reporter is on
  2.4.3, which still has the race.

**Dependabot sweep: 15 PRs + the issue → both queues empty.** Merged green directly
(squash + `--admin`, branches deleted): docker/login-action 4.6.0 (#201), docker/metadata-action
6.2.0 (#215), classgraph 4.8.186 (#202), mysql-connector-j 26.7.0 (#203 — Oracle moved the
connector to server-aligned calendar versioning; 9.7.0 → 26.7.0 is one release, all bugfixes;
`jdbc-integration-tests` green), hibernate-validator 9.1.3 (#204).

**The Angular-family lesson recurred exactly as documented** (third time): #205/#207/#208/#210/
#211/#212 each failed `gui-build` with ERESOLVE (`peer @angular/core@"22.1.0"` — exact-version
peers). Landed as one commit via `ng update @angular/core@22.1.0 @angular/cli` on
`chore/gui-deps-2026-08` → **#217** (merged, all 5 checks green), folding in the four green npm
PRs too (#206 @ionic/angular → 8.8.17, #209 jsdom 30, #213 language-service, #214 ionicons 8.1.0)
since each npm PR invalidates the others' lockfile. All 10 closed with pointers to #217.
Note for next sweep: plain `npm install`/`npm update` could NOT untangle the exact-version peer
web against the existing lock even with all package.json entries pre-bumped — go straight to
`ng update`, it needs a clean tree and handles the family + lockfile coherently.

- **Angular 22.1 swapped its build pipeline to rolldown/oxc-parser/lightningcss** (vite-based).
  The lockfile's os-scoped optional-dep diff is large but additive with full platform matrices
  (linux-x64 gnu+musl present — the Windows-regeneration check from the 2026-07-25 sweep passes).
  `@angular/cli` now ships an MCP server: its `@modelcontextprotocol/sdk` → `hono` chain carries
  **3 moderate audit findings, dev-time only, upstream-blocked** (the only "fix" npm offers is
  downgrading the CLI). `npm audit fix` cleared brace-expansion + fast-uri (both high) en route.
- Validated with prod `ng build` + `ng lint` locally (Node 24 / npm 11); `gui-build` green in CI.

## Startup gate is now opt-in: `@Projector(waitForHeadReached)` (2026-07-28, latest)

**Behaviour change:** the bundle no longer waits for projectors to reach the event-stream
head before enabling. Default is `waitForHeadReached = false` on `@Projector` — the bundle
enables immediately after registration, sagas/observers start right away, and projectors
align in the background (the existing `Projector head reached: …` log marks catch-up).
Annotating `@Projector(waitForHeadReached = true)` restores the old gate for that projector:
the bundle stays disabled until every gating projector (per context) is aligned, including
the async-handler drain before the gate releases.

- `Projector` annotation: new `waitForHeadReached()` attribute (default `false`).
- `ProjectorEngine`: new `waitForHeadReached` constructor arg; only gating engines touch the
  alignment counter (older constructor overloads default to `true`, preserving their contract).
- `EventoBundle.startProjectorEnginesV2` now returns the gating-consumer count and releases
  the enable gate immediately when it is zero.
- `AsyncLabProjector` opted in (`waitForHeadReached = true`) so
  `bundleIsNotEnabledUntilAsyncHandlersHaveFinished` keeps asserting the drain-before-enable.
- New `evento-lab` IT `StartupGateIT` (package `com.evento.lab.gate`): latch-blocked
  projectors prove both timings (default enables while behind head; opted-in holds until aligned).

**Discovery bug fixed en route:** `EventoBundle` scanned with `Reflections.forPackages(...)`
only, which selects classpath *roots* containing the package — every class sharing those roots
was scanned too, so two bundles in one jar/source-set could never be isolated (the new gate test
bundles picked up `AsyncLabProjector` and failed executor validation; the async ITs symmetrically
picked up the gate projectors). Added `filterInputsBy(FilterBuilder.includePackage(basePackage))`
so `setBasePackage` means what it documents. Note the behaviour change: components in sibling
packages outside the base package are no longer discovered (e.g. `ConnectivityIT`'s two-bundle
scenario now registers genuinely distinct handler sets).

## Dependabot: 5 Actions bumps landed, queue empty again (2026-07-27, latest)

All five open PRs merged green (5/5 checks each), squash + `--admin`, branches deleted:
`actions/upload-artifact` 6.0.0→7.0.1 (#199, `e7f9d0fa`), `gradle/actions/wrapper-validation`
5.0.2→6.2.0 (#198, `01b7618f`), `docker/login-action` 4.2.0→4.5.1 (#197, `bad0f319`),
`docker/build-push-action` 7.2.0→7.3.0 (#200, `9538fde4`), `softprops/action-gh-release`
3.0.1→3.0.2 (#196, `fd819392`).

**No repeat of the two failure modes from the last sweep.** Base commits were all `93d66c4b`,
a real ancestor of `main` — not orphaned history. And each PR bumped *every* occurrence of its
action (login-action ×2, build-push-action ×2, upload-artifact ×3 across `ci.yml` + `fuzz.yml`),
so nothing was left half-bumped. Both are worth re-checking on every sweep; they are the two
things that have gone wrong before.

**The two majors were safe for our usage.** `upload-artifact` v7 breaks on an internal ESM port
plus a new opt-in `archive` param whose default preserves v6 behaviour — we only pass
`name`/`path`/`retention-days`. `wrapper-validation` v6's release notes are almost entirely
about `setup-gradle` caching; we invoke it with no inputs at all.

**⚠️ Three of these were not actually validated by PR CI.** #196, #197 and #200 touch only
`release.yml`, which runs on tag push — PR CI never executes it, so green meant "nothing else
broke", not "the bump works". Same shape as the older *frontend never built in PR CI* lesson.
They get their first real exercise on the next `v*` tag; **`docker/login-action` and
`docker/build-push-action` are the two to suspect if that release fails.**

Merging these three also re-touched `release.yml` right beside the cache change below (#200
lands adjacent to the removed `cache-to`). Verified on `main` afterwards: `cache-to` still
absent, both `cache-from` lines intact, no `cache:` keys in either tag-triggered workflow.

## Actions cache quota exhausted — tag-scoped caches were write-only (2026-07-27)

GitHub reported the repo out of Actions cache space: **11.41 GB across 127 caches**, over the
10 GB per-repo ceiling, at which point GitHub LRU-evicts — so `main`'s genuinely useful caches
were being thrown away to make room for garbage.

**Root cause: an Actions cache is scoped to the ref that wrote it.** `release.yml` and
`maven-build-and-push-repository.yaml` run only on a fresh `v*` tag, and a tag ref never
recurs — so every cache those workflows saved was unreadable by the next release, for ever.
The evidence was unambiguous: **100% of the 3.34 GB `buildkit-blob` cache sat on tag refs**
(`refs/heads/refs/tags/v2.3.1|v2.3.2|v2.4.0`, ~1.1 GB each), **zero on `main` or any PR**.
Total dead weight 3.95 GB over three releases, ~1.3 GB per release, growing monotonically.

**Cleanup.** Deleted 109 caches (11.41 GB → **2.65 GB**, 127 → 18), all provably unreachable:
82 on the three release tag refs, 27 on PR merge refs (verified all 17 PRs closed first). Kept
all 18 `main` caches — those are the only ones CI reads back. Note the `cache/usage` endpoint
is **eventually consistent**: right after the deletes it still reported 11.38 GB while a fresh
`actions/caches` list showed 18. Verify with the list endpoint, not `usage`.

**Fix (this session), in four jobs across two workflows:**
- `release.yml` docker job: dropped `cache-to: type=gha,mode=max`. A `mode=max` export of the
  two-platform (amd64+arm64) build is what produced the 1.1 GB/release. `cache-from` is kept —
  it costs nothing and still lets the `-cf` variant reuse layers **within the same run**.
- Dropped `cache: gradle` / `cache: npm` from the tag-triggered `boot-jar`, `docker` and
  `maven-packages` setup steps, plus the fourth instance in
  `maven-build-and-push-repository.yaml` (same defect, easy to miss — it is a separate file).

**Zero build-time cost**, and that is the whole point: these caches were never being *read*,
so removing the writes cannot cause a miss that was not already happening.

**`ci.yml`, `codeql.yml` and `fuzz.yml` keep their caching, deliberately** — they run on
branches and PRs, where the writing ref recurs and the cache is genuinely reused.

**The rule worth remembering: never enable dependency caching in a tag-triggered workflow.**
It is pure quota burn, it is invisible (no warning, no failed step), and it degrades the
caches that *do* work by pushing the repo into LRU eviction. Artifacts were never the problem
here — only 0.10 GB live across 206; the 455 expired ones (2.11 GB) are already uncounted.

## OOM zombie-broker hardening + discovery FK fix (2026-07-27)

Production incident (market deployment, 2026-07-27 ~03:58–07:00 UTC): the broker OOMed
while serving `EventFetchRequest`s, the error killed Netty **worker event-loop threads**,
every `catch (Throwable)` swallowed it, and the process survived as a zombie — the boss
loop kept accepting TCP and force-closing each channel ("registration task was not accepted
by an event loop", 304 times at the client's ~30s retry cadence) for three hours. Because
the JVM never exited, `restart: on-failure` never fired; recovery required a manual
restart. This is the same failure family as the 2026-07-25 congestion-collapse entry below:
work is never cancelled when its caller's deadline passes, and retries make the overload
self-sustaining.

**Changes (all in `main`, unreleased):**
- `FatalErrors` (evento-common, `com.evento.common.utils`) — cause-chain walk for
  `VirtualMachineError`; `escalateIfFatal` halts with exit code 3 (same as
  `ExitOnOutOfMemoryError`), gated by `-Devento.fatal.halt` (default on). Called FIRST in
  the catch-alls in `BusLifecycle` (maintenance + local-handler), `BusEventBus.publish`,
  `ConnectionRegistry` (supersede-close + closeAll).
- `EventoServerApplication.main` installs a default uncaught-exception handler delegating
  to `FatalErrors` — this is the hook that would have fired for the event-loop deaths.
- All three evento-server Dockerfiles: `ENTRYPOINT` now passes
  `-XX:+ExitOnOutOfMemoryError`.
- `EventStoreRequestHandlerBridge`: staleness gate `evento.es.fetch.max.age.ms` (default
  30000, ≤0 disables, unstamped requests exempt) checked *after* permit acquisition —
  requests that aged out in the semaphore queue are the ones whose callers already retried.
  Logic pinned in `EventStoreRequestHandlerBridgeTest.isExpired` tests.
- `Consumer.component`: dropped `cascade = ALL` (a consumer delete cascaded a REMOVE to the
  shared `core__component` row → FK violation `core__consumer_component_component_name_fkey`
  on every reconnect). Component lifecycle already belongs to discovery/`BundleService`.

**Deliberately not done:** no cap/streaming of fetch-response size (the per-batch ~4-5×
copy amplification stands, bounded only by the permit count); `DEGRADED.canSend()` still
`true`, so writes to an unwritable channel still queue unbounded in Netty's outbound
buffer (`BackpressureHandler` remains a state mirror). Both are candidates for the next
capacity pass.

## Request-path capacity: growth-first pool, typed timeouts, saturation meters (2026-07-25)

Came out of a production incident on a bundle doing a bulk catalogue import: 20 concurrent
writers against an 8-core server fell from 16 writes/s to **0.07 writes/s** with ~250
`local_handler_threw … TimeoutException` per hour. CPU sat under 1%, both databases were
idle, `int_lock` was empty, no query was blocked. Removing the load and sending a single
command returned in 0.1s — nothing was wedged. Re-running the same job at **8** concurrent
writers sustained 25 writes/s with zero timeouts. Less concurrency, more throughput.

**Root cause.** `busBusinessExecutor` was `new ThreadPoolExecutor(core=cores×2,
max=cores×8, new ArrayBlockingQueue<>(1024), CallerRunsPolicy)`. A `ThreadPoolExecutor`
starts a thread beyond `core` only when the queue is **full**, so with a 1024-deep queue the
pool never left 16 threads — `max=64` was unreachable under precisely the load it was
configured for, and `CallerRunsPolicy` never engaged either. Because every request carries a
30s client deadline and *nothing cancels work when it expires*, the queue filled with
requests whose callers had gone: the server stayed fully busy producing responses nobody
read. That is congestion collapse, and retries make it self-sustaining.

**Changes.**
- `BusBusinessExecutor` + its `GrowthFirstQueue` (Tomcat's approach): refuse the offer while
  the pool can still grow, so it reaches `max` before queueing; `submittedCount` is tracked
  in `execute`/`afterExecute` to avoid `getActiveCount()`'s pool lock on every submission.
  Queue default `1024 → 256` — deeper than `deadline ÷ service time` is dead work.
- `RequestTimeoutException` / `TooManyPendingRequestsException` in `com.evento.transport`.
  `EventoServerAdapter.request` reconstructs them from `ResponseError.exceptionClassName()`
  instead of flattening every failure to `IllegalStateException`. This mattered in the
  incident: ~20 commands reported as failures had in fact been **fully applied** — the
  timeout was the caller giving up, not the handler refusing. Callers can now report 504
  rather than 500, and avoid double-applying on retry.
- `BundleClient.request` enforces `BundleClientConfig.maxInFlightRequests` (default 2048),
  failing fast rather than queueing work that will expire unsent.
- Meters `evento.server.bus.executor.{pool.size,max,active,queue.depth,saturated}`;
  `saturated` is the alerting signal. Expiries moved `INFO → WARN`, and the bundle-side line
  gained `byType={...}` — the old line reported a count and nothing actionable.

**Not changed, deliberately.** `evento.es.fetch.concurrency` stays at 4. It is very likely
the binding constraint on a consumer-heavy cluster (a fair semaphore, so no number of bus
threads raises it), but it guards heap against concurrent `EventFetchRequest` result sets
and the OOM it was added for is real. Raise it against measured headroom, not on principle.
Documented as a capacity knob instead.

Docs: `CHANGELOG.md` (Unreleased), `README.md`, ARCHITECTURE §12, and a new public page
*Evento Server → SetUp Evento Server → Throughput and Capacity* in `evento-doc`.

## Async consumers — complete, Phases 1–4 shipped (2026-07-25)

New feature: `@EventHandler(executor = "name")` dispatches an event to a named, bounded
`ConsumerExecutor` registered on the bundle builder
(`.addConsumerExecutor(ConsumerExecutors.virtual("read-model", 64))`), so idempotent /
overwrite handlers consume **in parallel** instead of one event at a time. Default
(`executor = ""`) is unchanged inline behaviour — no existing test needed modifying.
Full plan, deviations and negative-control results in
[`ASYNC-CONSUMERS-PLAN.md`](ASYNC-CONSUMERS-PLAN.md) §12.

**The load-bearing idea: the checkpoint advances when a task *starts*, not when it
finishes.** `ConsumerExecutor.submit` returns a future that completes at task start, and
the consume loop awaits it before committing. That single choice supplies the backpressure
(the loop can never run more than `capacity` events ahead of completion, so no unbounded
prefix of the event store is ever enqueued) and bounds the crash-loss window to the set of
*running* tasks rather than a queue depth. Submit is time-boxed (5 s default): on
saturation the cycle ends at the last started event and releases the consumer lock —
important because the JDBC `ConsumerLock` pins a pooled connection for the whole cycle.

**Three consequences that will bite operators, all documented in the annotation javadoc:**

- **At-most-once for the in-flight window.** Idempotency protects against duplicates, not
  loss. A graceful stop drains (supervisor → engine drain → `BoundedConsumerExecutor.shutdown`
  awaits quiescence); a `kill -9` loses whatever was running.
- **Connection-pool sizing gains a second term.** On top of ARCHITECTURE §12's one
  connection per active consumer (`LockHandle` pins it), every concurrently-running
  transactional handler holds one too. Size for
  `consumers + Σ(capacity of transactional executors) + headroom`. Under-sizing surfaces as
  acquisition timeouts, which `isTransient` flags transient and — see next point — dead-letter
  immediately.
- **`retry = -1` (the annotation default) is coerced to `0` under an executor**, because
  retry-forever inside a task pins a concurrency permit and starves the executor. So an
  async handler with default settings dead-letters on first failure, transient ones
  included. Set an explicit `retry` for anything touching a remote dependency. Phase 2's
  degraded-flag backoff is what will stop an outage burning the stream into the DLQ.

**Interceptor-managed transactions survive unchanged**, and the reason is now a documented
invariant on `MessageHandlerInterceptor`: for one event, `before → handler → after/onException`
always run on **one thread**, and under async that is the executor's task thread, never the
fetch loop's. `ThreadLocal`-backed transaction managers therefore behave identically inline
and in parallel; each retry attempt still gets its own before/after pair, so its own
transaction. Two new obligations on implementors (also in the javadoc): the instance is now
entered concurrently, so per-invocation state must be in `ThreadLocal`s not fields; and
unbind in a `finally`, because the framework's DLQ write happens on the same thread right
after `onException` returns. `AsyncConsumerIT.interceptorAndHandlerShareOneThreadSoThreadLocalTransactionsWork`
pins all of it.

**Two bugs this fixed/avoided along the way:**

- **The bundle-enable race.** `ProjectorEngine` signals head-reached when
  `consumedEventCount < fetchSize`, and that is what triggers `eventoServer.enable()`. Under
  async, "consumed" means "started" — so without a drain the bundle would be enabled, and
  start serving queries, against a read model still being written. `drainAsyncHandlers()`
  now runs before the alignment counter is decremented. This is the highest-value
  regression test in the set; note it only becomes sensitive with a handler delay well
  above the enable round-trip (1.5 s in the IT — at 200 ms it passed even with the drain
  removed).
- **Observers were already doing this, badly.** They dispatched to an unbounded
  `newVirtualThreadPerTaskExecutor` and already checkpointed on submit, so an observer
  catching up from a cold checkpoint submitted its whole backlog as fast as it could fetch
  it. `ConsumerEngineConfig.inMemory` now wires a bounded executor
  (`DEFAULT_OBSERVER_CONCURRENCY = 32`). **This is the only behaviour change for existing
  bundles.** `observerExecutor(Executor)` still exists as a compat overload wrapping
  `UnboundedConsumerExecutor`. Observer dead-event replay also moved from async to inline
  (operator-driven and low-volume; sharing the executor would let a replay storm starve
  live consumption).

**Sagas are excluded** — `@SagaEventHandler` has no `executor` attribute, so parallel saga
dispatch is unrepresentable rather than rejected at runtime. Saga handlers are a
read-modify-write on shared state.

### Phase 2 — operability

- **Degraded backoff.** Async handlers fail on their own threads, so their failures never
  surfaced as the fetch loop's `hasError` — a downed dependency was met by the loop pulling
  at full speed and dead-lettering the whole stream. `ConsumerProcessor` now keeps a
  per-consumer **transient-failure streak** (raised by `isTransient` causes, cleared by the
  first clean completion, deliberately *not* raised by permanent failures — a poison event
  is no reason to slow the stream), and both engines back off on the channel-error curve
  while it is non-zero.
- **Counters.** `ConsumerExecutorStats` (`admitted`/`rejected`/`completed`/`failed`/
  `inFlight`) behind a `default` `ConsumerExecutor.stats()`; **`rejected` is the one to
  alert on** — it is the executor announcing it is the bottleneck. Consumer status gained
  `asyncInFlight` / `asyncSubmitTimeouts` / `asyncTransientFailures` / `asyncExecutors`
  (additive and wire-safe: `AdminPayloadCodec` sets `FAIL_ON_UNKNOWN_PROPERTIES=false`).
- **No Micrometer in the bundle** — it is an `evento-server` dependency, and pulling it into
  `evento-bundle` would push a transitive dep onto every user app. The server can bind the
  SPI counters in Phase 3.

### The JDBC / virtual-thread question is now measured, not assumed

`VirtualThreadJdbcConcurrencyIT` (Testcontainers Postgres, `EVENTO_RUN_JDBC_IT=true`):
**32 transactional handlers, `peak=32/32`, 303 ms vs 8000 ms serial, on an 8-core box** —
full capacity at 4× the core count, so no carrier pinning (JDK 24's JEP 491 plus pgjdbc /
HikariCP off `synchronized`). `ConsumerExecutors.pooled` is no longer the recommended
default for transactional handlers.

**Keep this one:** the first run failed at `peak=16` and it was *not* pinning — Hikari opens
connections lazily, and establishing 32 costs far more than a 250 ms handler, so early
handlers finished before late ones held a connection. Pre-warming gives 32/32. The
operational read-across is real: **a freshly started async consumer is throttled by a cold
pool, not by its executor capacity**, until the pool ramps. Tune `minimumIdle` if a
consumer's catch-up burst matters.

### Phase 3 — visibility, and the bug it nearly shipped

`@EventHandler.executor` now travels `RegisteredHandler` → `BundleDiscoveryInfo` →
`AutoDiscoveryService` → `Handler` entity (+ `schema.sql` column with an
`ALTER TABLE … ADD COLUMN IF NOT EXISTS` for live upgrades) → `HandlerDto` → GUI. The
component catalog shows an `Executor:` chip per handler; Cluster Status → Consumers gains a
*Parallel* row (executor names, in-flight, saturation, transient failures) that renders only
when the consumer actually has async handlers. The consumer-status counters needed no server
work — `ConsumerController` returns the message directly. Note `executor` is **refreshed, not
backfilled**, unlike `line`/`componentPath`: a redeploy can move a handler between inline and
async, so backfill semantics would pin the first value seen and show stale data forever.

**⚠️ The repo-wide lesson (now ARCHITECTURE §15): never add a derived getter to a wire DTO.**
A convenience `isAsync()` on `RegisteredHandler` made Jackson emit an `async` property; the
transport `payloadCodec` deserializes with `FAIL_ON_UNKNOWN_PROPERTIES` **enabled** (unlike
`AdminPayloadCodec`/`ObjectMapperUtils`, which disable it), so the server rejected the whole
`BundleDiscoveryInfo` with `decode failed for BundleDiscoveryInfo … Unrecognized field
"async"`. The bundle still started, connected, enabled and consumed perfectly — **only its
handler metadata silently vanished from the dashboard**, with nothing in the bundle logs.
Every pre-existing test passed, because none asserted that discovery *arrived*.
`AsyncConsumerIT.discoveryNotificationDecodesWithTheNewField` now guards it.

**Follow-up: both transport codecs are now lenient** (`fix(transport)`). `JacksonCborCodec`
and `JacksonCborPayloadCodec` disable `FAIL_ON_UNKNOWN_PROPERTIES`, matching what
`AdminPayloadCodec` and `ObjectMapperUtils` already did — so all four agree. This makes
mixed-version fleets work in both directions: a newer peer's extra fields are skipped, and
an older peer's missing fields fall back to the defaults the records' `@JsonCreator`
constructors already normalise. It matters most on the message codec, where a version skew
would have broken the **handshake** itself.

I had originally noted strictness as deliberate gadget-chain defence — that was wrong.
`FAIL_ON_UNKNOWN_PROPERTIES` is not a security control: the defence is `MessageTypeRegistry`
/ the `PolymorphicTypeValidator`, which bound *which types* may be instantiated. Skipping an
unrecognised property on an already-whitelisted type instantiates nothing. Both whitelists
are untouched. `CodecVersionToleranceTest` (evento-transport-api) pins newer-peer,
older-peer and round-trip.

### Phase 4 — the two guarantees given back

Phases 1–3 traded ordering and at-least-once for parallelism. Phase 4 offers each back
independently, so a consumer buys the guarantee it needs and keeps the throughput.

**`CheckpointMode.WATERMARK`** (`setCheckpointMode`, or `setComponentCheckpointMode` per
projector) persists the highest *contiguous completed* sequence instead of the dispatch
frontier, so in-flight events are replayed after a crash rather than lost. The design turns
on separating two cursors that `ON_START` conflates: the **fetch cursor stays on the
in-memory dispatch frontier** while only the *persisted* checkpoint lags. Fetching from the
lagging checkpoint — the obvious implementation — would reprocess the in-flight window on
every single cycle. The commit runs on the consume-loop thread inside a `finally` so all
four exits are covered (end of batch, saturated-executor return, consumer-disabled
short-circuit, thrown `TransientConsumerException`); handler threads only record
completions, which keeps the optimistic-version dance single-threaded. A dead-lettered event
counts as completed — it is resolved, and treating it otherwise would let one poison event
pin the watermark forever. A *stuck* handler does pin it, so the processor warns past
`watermarkLagWarnThreshold` (10 000). Note the dashboard's "last event" now trails true
progress by the in-flight window under this mode.

**`ConsumerExecutors.partitioned(name, lanes)`** is the bigger practical win: same-aggregate
events apply in sequence order while different aggregates run in parallel, which covers
read-model projectors that are *not* idempotent but are per-aggregate sequential. Deliberately
an **executor type rather than an annotation flag** — the consume loop always passes the
aggregate id as ordering key, `submit(task, orderingKey, waitFor)` is a `default` that ignores
it, and only the partitioned impl acts. Opting in is one config line, no handler change, and
third-party `ConsumerExecutor` impls are unaffected. A busy lane **refuses admission rather
than queueing**, preserving both invariants the design rests on (admission means "started";
no unbounded internal queue) — so a burst on one hot aggregate serialises, which is the
guarantee working, not a defect. Size lanes well above the expected count of
concurrently-active aggregates; keyless events spread round-robin.

### Micrometer binding (the last open item, now closed)

Bundles push a `ConsumerStatsMessage` on the existing admin notification channel — the same
one carrying performance metrics and consumer registration — and
`ConsumerMetricsRegistry` (`com.evento.server.bus.spring`) binds it to Micrometer, so the
counters land on `/actuator/prometheus`.

**Push, not poll.** The counters live in bundle-side objects (executor permits, per-consumer
trackers) the server cannot see; having it request them per scrape would turn one scrape
into a round-trip per consumer across the cluster. Interval defaults to 30 s
(`setConsumerStatsInterval`), and a bundle with **no** executor registered pushes nothing at
all, so applications that never opted into parallel consumption pay nothing.

- `evento.consumer.executor.{capacity,in.flight,admitted,rejected,completed,failed}`
  tagged `bundle,instance,executor`; **`rejected` is the alerting signal.**
- `evento.consumer.async.{in.flight,submit.timeouts,transient.failures}` tagged
  `bundle,instance,consumer,component`.
- **Meters are removed on `BusEvent.NodeLeft`.** Without that a rolling restart leaves a
  live series per dead instance for ever — the usual way this kind of gauge becomes a
  cardinality leak. `ConsumerMetricsRegistryTest` pins the removal.
- The registry is injected into `BundleAdminNotificationListener` as an `ObjectProvider`, so
  a context without a `MeterRegistry` (the listener's own wiring test scans only its
  package) still wires. Telemetry must never be why the notification channel fails to start.

**Nothing outstanding on this feature.**

## Dependabot backlog swept (2026-07-25)

**Outcome: backlog empty.** 17 PRs triaged, then a further 14 raised mid-session by the
weekly run. All resolved — nothing Dependabot-related is left open.

### The recurring lesson: Dependabot splits units that must move together

Three separate failures this session had one shape. Dependabot tracks each dependency (or
each *action step path*) independently, but several of ours are one logical unit whose
members pin each other. Every split PR is red on its own, and no combination of them
resolves — the fix is always one commit covering the whole family:

| Unit | Why it cannot split | Landed as |
| --- | --- | --- |
| `codeql-action/init` + `analyze` | share one run; init stamps a config file analyze reads back | #186 |
| The Angular family | runtime packages peer each other on an *exact* version (`peer @angular/core@"22.0.8"`) | #193 |
| `typescript-eslint` + `@typescript-eslint/{eslint-plugin,parser}` | meta-package and plugins pin each other | #193 |

The Angular case is the nastiest: Dependabot raised `common`/`router`/`animations`/
`platform-browser-dynamic`/`cli` but **never raised `core`, `compiler`, `forms`,
`platform-browser`, `compiler-cli` or `@angular-devkit/build-angular` at all**, so merging
every PR it offered still would not have produced a resolvable tree. When a bump fails with
`ERESOLVE` naming a sibling package, bump the whole family in one commit and regenerate the
lock.

**Regenerating `evento-gui/package-lock.json` needs a cross-platform check.** `npm ci` runs
on Linux in CI; regenerating on Windows can drop Linux optional binaries. Diff platform
entries against the previous lock before committing — #193 kept all 32 (esbuild, rollup,
parcel-watcher, glibc *and* musl) and lost only `@parcel/watcher-win32-ia32`, which nothing
resolves. Also re-verify after any rebase: a textually merged lockfile can be incoherent.

### The other structural finding

The dominant finding on the original 17 was structural, not per-dependency:
**11 of the 17 were based on orphaned history.** Their parent was `8b21c506
chore(release): 2.3.0`, which is no longer an ancestor of `main` — `main`'s history was
rewritten after 2026-07-18. Git therefore fell back to an ancient merge base
(`dabdf736`) and GitHub computed their diffs as ~300 files *added*; merging any of them
would have replayed deleted history over `main`. This is what `mergeable: UNKNOWN` on
every npm/github-actions PR actually meant. They were fixed with `@dependabot recreate`,
not merged. **If `main` is ever rewritten again, expect the same failure mode and
recreate the open Dependabot PRs rather than trusting their diffs.**

- **Merged** (all were correctly based on `59f249aa`, all five checks green): log4j-slf4j2-impl
  2.24.3→2.26.1 (#158), jackson 2.18.2→2.22.1 (#160), postgresql 42.7.11→42.7.13 (#168),
  jazzer-junit 0.24.0→0.30.0 (#169), gradle-wrapper 9.3.0→9.6.1 (#166). `CLAUDE.md`
  toolchain line updated to Gradle 9.6.1 to match.
- **netty 4.1.124→4.2.16 (#167)** conflicted after the above merges (its branch carried the
  stale adjacent `jacksonVersion` line); rebased so 4.2 gets a clean CI run on top of the
  other five. 4.2 is a minor in name only — new IoHandler/EventLoop architecture — so it
  was deliberately merged last and left to full CI rather than admin-bypassed blind. It
  passed the full suite, including the real-TCP transport ITs, and is now on `main`.
  **`evento-transport-netty` is the module to check first if anything transport-shaped
  regresses.**
- **Recreated** against current `main`, then merged once green: #174, #172, #164, #163,
  #162, #161. #164's "failure" was misleading — setup-node 7 was fine, the red check was
  the known-intermittent `BusLifecycleDisconnectIT`.
- **`codeql-action` needs `init` and `analyze` bumped in one commit** (#159 → #186, merged).
  This one is worth remembering because it recurs. The two steps share a single CodeQL run:
  `init` writes a config file stamped with its own version and `analyze` reads it back, so
  bumping either alone fails the job with

  ```
  Loaded a configuration file for version '4.37.3', but running version '4.36.0'
  analyze post-action step failed
  ```

  Dependabot tracks the two step paths *independently* and will happily raise them as
  separate PRs (it did exactly that again as #186 `init` / #180 `analyze`), so neither PR
  can go green on its own. The fix is to put both SHAs in one commit. `scorecard.yml`'s
  `upload-sarif` is pinned separately and is genuinely independent — it does not share a run
  with the `codeql.yml` pair.

  Process note: pushing that fix onto the Dependabot branch, combined with an
  `@dependabot recreate`, made Dependabot close #159 and supersede it with #186 on the same
  branch — the commit survived, but the PR number changed underneath. If a hand-fix on a
  Dependabot branch is needed again, either push *or* recreate, not both.
- **Closed as upstream-blocked**, with `ignore` rules added to `.github/dependabot.yml` so
  they stop reappearing: apexcharts 5→6 (#170, `ng-apexcharts@2.4.0` latest still peers
  `apexcharts@^5.10.3`) and eslint 9→10 (#173, `eslint-plugin-import@2.32.0` latest still
  peers `eslint@"…||^9"`). Neither is fixable from this repo. Remove the ignore entry when
  the blocking package ships support.
- **ngx-translate 17→18 migrated** (#171 + #165 → #194, merged). Both packages had to move
  together (`http-loader@18` peers `core@">=18.0.0"`), and v18 **removed `TranslateModule`**.
  The `gui-build` log looked far worse than the fix: the missing export cascaded into
  `NG8004` (no `translate` pipe) and `NG8001` on unrelated `ion-*`/`app-*` elements — one
  root cause across 19 files. `TranslateModule.forRoot({...})` in `AppModule.imports` became
  `provideTranslateService({...})` in `AppModule.providers` (same config shape;
  `provideTranslateHttpLoader` is unchanged in v18), and every other `TranslateModule` in an
  `imports` array became the standalone `TranslatePipe` / `TranslateDirective`.

  Two things to know if this is ever revisited:

  - **`AppComponent` is the trap.** Its template uses both the pipe and the directive, and
    under v17 it inherited them from the `forRoot()` call sitting in `imports`. Moving that
    call to `providers` silently removes them, so `AppModule` must now import both
    explicitly. Every *other* module is fixed by the mechanical substitution, so this is the
    one that gets missed.
  - **`src/assets/i18n/*.json` use flat dotted keys** (`"catalog.payload.title": "Payloads"`),
    not nested objects. v18's `getValue` accumulates the compound key when a segment does not
    resolve, so flat files still work — but a resolution change here would render every
    string as a raw key *with a green build*. Compilation does not prove i18n works: verify
    at runtime (a headless render of `ng serve` showing `login.submit` → "Sign in" covers
    loader fetch, provider wiring, flat-key lookup and the pipe in a migrated NgModule).

## Both screenshot-session bugs closed (2026-07-24)

The two bugs recorded on 2026-07-23 during the docs screenshot session are resolved:

- **Server: rolling restarts wiped live bundle registrations — FIXED** (`fix(server)`
  commit on main). Root cause was three cooperating defects, worse than the originally
  suspected registration/discovery race: (1) the bundle row records the instance that
  auto-registered it and `onNodeLeave` reclaims the whole registration (handlers,
  components, consumers, bundle) when that instance departs, but `onNodeJoin` never
  transferred that ownership — so during a rolling restart (replacement joins before the
  old socket dies) the stale departure deleted the rows the live instance had just
  registered; (2) `onNodeLeave` locked `DISCOVERY:<instanceId>` while `onNodeJoin` locks
  `DISCOVERY:<bundleId>`, so leave could interleave with join for the same bundle; (3)
  `ConsumerService.registerConsumers` built `Consumer` rows from `getReferenceById` lazy
  proxies — a missing component row blew up the flush (`ObjectNotFoundException
  'OrderObserver'`) and the outer catch silently dropped the whole registration. Fixes:
  ownership transfer on join (null `instanceId` still marks manually published bundles,
  never reclaimed), per-bundle lock + live-instance guard on leave, and up-front
  component resolution with ephemeral recreation in `registerConsumers` (consumer maps
  are keyed by component name, type implied by the map; discovery backfills metadata).
  Regression tests: `AutoDiscoveryServiceLifecycleTest` (drives the service through the
  captured bus subscriber), `ConsumerServiceRegistrationTest`. The
  `ObjectOptimisticLockingFailureException` on payload deletes during concurrent
  leave/join should also disappear now that leave/join serialize per bundle.
- **GUI: `/component-catalog` and `/bundle-list` "render skeletons forever" — NOT A
  BUG.** Reproduced, then root-caused as an automation-environment artifact: the
  screenshot sessions ran in a Chrome window that Windows marked occluded (display
  asleep), so `document.visibilityState === 'hidden'` and Chrome stops servicing
  `requestAnimationFrame`. Ionic's tab transition is rAF-driven, so `ionViewWillEnter`
  never fires while hidden and the page sits on "(0)" skeletons; `/payload-catalog` only
  "worked" because its fetch had happened while the window was still visible. In a
  visible browser (headless Chrome over CDP against the same production build) full
  load, SPA nav to both pages, and revisits all populate correctly; no app change
  needed. Real users are unaffected (a hidden tab resumes when it becomes visible).
  The two remaining stale doc screenshots (`image (54).png`, `image (57).png`) were
  re-captured headless from the real 2.3.1 stack and pushed to evento-doc. Lesson for
  future browser automation on this box: the display sleeps while the user is away —
  drive the GUI with headless Chrome (`--headless=new --remote-debugging-port`) instead
  of the desktop Chrome extension, or the tab throttles.

## Prod hang: unbounded channel-close wait wedged bus workers (2026-07-22)

A production evento-server 2.2.1 (market deployment) stopped serving event fetches for 3 days:
`bus-business` workers were stuck forever in `DefaultPromise.awaitUninterruptibly` under
`ServerChildTransport.close()` ← `ConnectionRegistry.register()` (the `hello_will_supersede`
path). The close promise of the half-dead superseded channel was never completed, so the worker
blocked indefinitely; leaked workers took open DB transactions (`idle in transaction` on
`es__events`) and Hikari connections with them → pool (default 10) exhausted → every client
`fetchEvents` failed remotely with `HikariPool-1 - Connection is not available`. Full thread dump
from the incident: market prod server `/opt/market/backups/evento-server-threaddump-20260722.txt`.

- **Fix (this session):** `Transport.close()` no longer waits unboundedly — both
  `NettyServerTransport$ServerChildTransport.close()` and `NettyClientTransport.close()` use
  `close().awaitUninterruptibly(connectTimeout)` and log `child_close_timeout` /
  `client_close_timeout` on expiry (close op stays scheduled; we just stop waiting). Regression
  IT `childCloseReturnsWhenEventLoopIsWedged` wedges the child's event loop with a latch and
  asserts close returns bounded (old code hangs → caught by `@Timeout`).
- `ConnectionRegistry.register` keeps its synchronous close (ConnectionRegistryTest asserts the
  superseded transport is terminal on return); worst case is now a bounded `connectTimeout`
  stall, not a permanent wedge.
- **Open question:** WHY the close promise never completed is still not root-caused (dump shows
  wedged workers, but the event-loop-side stack wasn't captured). If it recurs, dump BOTH
  bus-business and `nioEventLoopGroup` threads.
- **Ops mitigation applied on the market prod DBs** (not framework): postgres
  `idle_in_transaction_session_timeout='5min'` on both the evento and market databases.

## Consumers tab dead since v2 — listener never wired (2026-07-22, later)

"Cluster Status → Consumers is blank" turned out to be a framework bug, not a GUI one:
**`BundleAdminNotificationListener` was never instantiated on any v2.x server**, so consumer
registrations AND all bundle performance telemetry were silently dropped since the v2 rewrite.
Commits `2e51daa5` (server) + `04cf632c` (bundle) + `e65e8844` (gui). Verified live against the
full multi-bundle deployment (11 bundles, evento-bundle 2.2.1): consumers now appear.

- **Two independent DI kill-switches** on the listener: (1) `@ConditionalOnProperty` still used
  the pre-rename `evento.server.bus.v2.enabled` prefix nothing sets; (2)
  `@ConditionalOnBean(BusLifecycle.class)` on a component-scanned class evaluates during the
  scan, before `@Configuration` `@Bean` definitions register → deterministically false (Spring
  restricts `@ConditionalOnBean` to auto-configs for this reason; it was redundant anyway).
  Wire-level ITs stayed green because they subscribe to `BusEventBus` directly, "no Spring" by
  design — new `BundleAdminNotificationListenerWiringTest` (ApplicationContextRunner + real
  component scan) closes that blind spot.
- **Destructive GET removed:** `ConsumerController.findAllConsumers` used to `clearInstance()`
  rows whose instance wasn't currently available — listing consumers during a bundle reconnect
  permanently wiped registrations. Now a pure read; cleanup lives in
  `AutoDiscoveryService.onNodeLeave`.
- **Bundle re-registers on reconnect:** consumer registration was one-shot at startup; now also
  re-sent on every transition to READY (idempotent upsert server-side). Old 2.2.x bundles still
  need a process restart after a server DB wipe.
- **Debug techniques that cracked it:** `jcmd <pid> GC.class_histogram | grep <Bean>` proved the
  bean absent in the live JVM; `git diff v2.2.1..HEAD -- <wire classes>` proved 2.2.1↔HEAD wire
  compat; classpath + `build\classes` timestamps proved the running process had the "fixed" jar.

## GUI graph readability at scale (2026-07-22)

Field-tested the GUI against a big real application (~10 bundles, hundreds of
handlers) and fixed the two graph views that fell apart at that size. Commits
`127b571d` (feat) + `bf3bcd0d` (fix), both `evento-gui` only.

- **Application Graph unreadable (text soup):** every label rendered at every zoom,
  and d3-pack squeezed the world into a fixed 1600px canvas so handler bubbles
  collapsed to a few px. Now: `min-zoomed-font-size` culls labels under ~8 on-screen
  px (they fade in per region as you zoom — bundle names scale with radius and act as
  overview landmarks); the pack canvas side derives from total leaf area
  (`4·√Σr²`, floor 1600) so bubbles keep their intended 45–120px radii at any app
  size; container fonts/padding scale along.
- **Handler search in the Application Graph:** floating type-ahead (matches payload +
  component name, shows `payload — component · bundle`), Enter/click flies to the
  handler and **pins** the hover highlight (enlarged bubble, label forced readable at
  any zoom via font+wrap-width scaling, downstream orange / upstream teal paths).
  Dismiss: background tap, searchbar clear, or Escape. Hover logic refactored into
  pin-aware `reveal`/`unreveal` helpers. New i18n key `application.graph.search`.
- **Flows view blurry after zoom on big flows** (`evento-graph.ts`, so also bundle/
  component diagrams): root cause was the marching-ants RAF loop — restyling all
  `.flow` edges every frame makes Cytoscape invalidate its texture caches
  (`onUpdateEleCalcs` → "any change invalidates the layers"), which permanently
  starves the progressive re-rasterization that sharpens nodes/labels after a zoom.
  Fix: ants pause during viewport changes + 800ms after (idle frames let caches
  refine; resuming only touches edge caches), and flows with **>500** flow edges skip
  the animation entirely (static dashes).
- Gotcha worth remembering: any per-frame `eles.style(...)` tick on a Cytoscape graph
  silently disables its texture-cache refinement — throttle/pause it or big graphs
  stay low-res forever.
- Verified via `ng build --configuration production` (output lands in
  `evento-server/src/main/resources/public/`). Not yet visually re-verified on the
  full-size app beyond the pre-fix screenshot — worth a quick look next session.

## GUI redesign (2026-07-15 → 18) — plan in `.claude/GUI-REDESIGN-PLAN.md`

Premium UX/UI pass on `evento-gui` preserving the brand (colors/logo/fonts).
**All phases (1–6) done and on `main`.**

- **P1 foundation**: `--evento-*` design tokens (spacing/radius/shadow/type/motion),
  self-hosted Inter + Roboto (@fontsource), full light/dark theming
  (`ThemeService` signals, `ion-palette-dark`, persisted toggle).
- **P2 shell**: accessible router-driven header nav (aria-current, keyboard),
  skeletons, empty states.
- **P4 read-only pivot**: bundle Unregister removed; consumer dead-queue replay
  is the only remaining server mutation.
- **P5 graphs — mxGraph fully removed, replaced by Cytoscape.js + dagre**.
  Shared engine `components/graph/evento-graph.ts` (per-connected-component
  dagre layout + stacking, mx-style elbow edges with distributed ports and
  24px jetties, marching-ants flow edges, context menus, theme-reactive).
  Application graph rebuilt on d3 circle-packing (betweenness-centrality
  sizing, hover grow + up/downstream color highlight). Event-store node keeps
  the legacy database-cylinder shape (inline SVG). Hard-won gotchas (autolock
  vs layouts, z-index-compare manual, elkjs-worker-under-webpack broken)
  recorded in commit bodies.
- **P6 tables/polish**: shared `.evento-table` styles (semantic `<table>`,
  sticky headers, zebra hover, plain variant); adopted in event store,
  snapshot store, consumer dead-queue, cluster-status replica grids. Shared
  per-table detail modals replace per-row modal instances. JSON `.code-block`
  with copy button. App-wide sweep: ngx-translate **directive on Ionic web
  components duplicates text on re-slot** → converted to translate pipe
  everywhere (directive is safe only on native elements).

- **P3 login (both repos)**: server's JWT web stack
  (`AuthFilter`/`AuthService`/`TokenRole`/`AuthController`, `security.mode`,
  auth0 java-jwt dep) **deleted**; `WebConfig` now does always-on **HTTP Basic**
  over `/api/**` + actuator (health/info public) against Spring Boot's in-memory
  user (`spring.security.user.name/password/roles=WEB,ADMIN`, env-overridable;
  defaults evento/secret). Plain 401 without `WWW-Authenticate` so the browser's
  native popup never fights the GUI login page; stateless sessions. Controllers'
  `@Secured` annotations unchanged (static user carries both roles). GUI: the
  `window.fetch` monkey-patch + `prompt()` token flow is gone — `services/api.ts`
  `apiFetch()` injects `Authorization: Basic` from localStorage and hard-redirects
  to `/login` on 401/403; `AuthService.login()` verifies creds by probing
  `GET /api/dashboard`; functional `authGuard` on all routes; branded `/login`
  page; logout button in header; nav hidden while unauthenticated. Cluster-status
  SSE now consumed via **fetch + ReadableStream** (EventSource can't send an
  Authorization header; the old `?token=` query param leaked into access logs).

The repo remote moved: `origin` now points at
`git@github.com:EventoFramework/evento-framework.git`.

## Dependabot upgrade sweep (2026-07-12)

Triaged and landed the open Dependabot backlog on `main`. Two findings shaped the work:
CI (`ci.yml`) only runs the Gradle/Java suites — **the `evento-gui` frontend is never built
in PR CI** (only in `release.yml` via `ionic build --prod`), so green checks on frontend PRs
meant nothing; and `main` requires 1 approval + strict up-to-date checks, so bot PRs were
merged with `gh pr merge --squash --admin`.

- **Merged directly** (patch/minor + CI-validated majors): flyway, setup-java, codeql-action,
  log4j-api, assertj, awaitility, capacitor cli/core, ionic/angular, HikariCP 7, okhttp 5,
  hibernate-validator 9, junit-platform-launcher 6, action-gh-release 3.
- **`chore/frontend-upgrades` → #154**: coordinated **Angular 21 → 22 + TypeScript 5.9 → 6**
  via `ng update` (Angular can't move one package at a time), plus zone.js 0.16, ngx-markdown 22
  (+ `marked-katex-extension`, a lazy dynamic import esbuild must resolve). TS 6 / Angular 22
  turn strict checks on by default — the app has always been non-strict, so that posture is
  pinned in `tsconfig.json` rather than retyping ~350 sites; angular-eslint 22's new opinionated
  rules opted out. Superseded piecemeal PRs #142/#145/#146/#151/#152/#153. **eslint 10 (#148)
  deferred** — `eslint-plugin-import@2.32` has no eslint-10 peer support (needs `eslint-import-x`).
  Validated with `ionic build --prod` + `ng lint` on Node 24 (nvm).
- **`chore/spring-boot-4` → #155**: **Spring Boot 3.5.5 → 4.1.0** (consolidates plugin bump #137
  + BOM bump #134). Actuator health types moved to `org.springframework.boot.health.contributor.*`.
  **BREAKING (TLS):** SB4's BOM pulls **Netty 4.1 → 4.2**, which enables hostname verification by
  default; the client `SslHandler` was built with no peer identity, so all TLS handshakes failed.
  `NettyClientTransport` now threads remote host/port into `EventoPipelineFactory` →
  `newHandler(alloc, host, port)` (SNI + verification against the broker host). Operators using TLS
  must now present a cert whose CN/SAN matches the connect host.
- **#135/#136** (actions/checkout 7, attest-build-provenance 4): merged after granting the `gh`
  token the `workflow` scope. **All 25 Dependabot PRs resolved; queue empty.**

### Pipeline hardening follow-up (#156)

- **Frontend now built in PR CI** — new `gui-build` job in `ci.yml` mirrors `release.yml`
  (`npm install` + `ionic build --prod`) plus `ng lint`. Previously the GUI was only built at
  release time, so frontend dep bumps merged green without validation. **Not yet a required
  check** — add `gui-build` to branch protection to make frontend regressions block PRs.
- **Weekly Fuzz job fixed** (failed every run since June): `CborCodecFuzzTest` found malformed
  CBOR that made `JacksonCborCodec.decode` leak a raw `NullPointerException` from Jackson. `decode`
  only caught `IOException`; broadened to normalize any `RuntimeException` from the parse into
  `CodecException`. Reproducer committed as a Jazzer regression seed under
  `src/test/resources/.../CborCodecFuzzTestInputs/<method>/` (per-PR `:test` replays it). Verified:
  regression fails without the fix, passes with it; 40.8M-exec `JAZZER_FUZZ=1` run clean.

### Supply-chain / Scorecard remediation (2026-07-12) — PR #157

Attacked the two OpenSSF Scorecard checks holding the aggregate at **7.4/10**, both
rooted in `evento-gui`.

- **Vulnerabilities (0/10):** OSV flagged **21** advisories, all transitive npm deps of the
  Angular/Ionic toolchain. Root cause is shared with Pinned-Dependencies: CI resolved with
  `npm install` (ignores the lockfile), so the tree drifted into vulnerable versions. Fixed via
  `npm audit fix` + an `overrides{}` block pinning the stubborn leaves (`@babel/core ^7.29.7`,
  `esbuild ^0.28.1`, `http-proxy-middleware ^3.0.7`, `webpack-dev-server ^6.0.0`). `npm audit`
  drops **16 (21 per OSV) → 1**: only `mxgraph` setTooltips XSS (GHSA-j4rv-pr9g-q8jv) remains —
  unmaintained, **no patched version in any release**, tracked as accepted risk (future migration
  to `@maxgraph/core` would clear it).
- **Pinned-Dependencies (7/10) + 63 code-scanning alerts:** regenerated `package-lock.json` with
  npm 11 so it records **every** platform's optional native deps (`@esbuild/linux-x64`,
  `@rollup/rollup-linux-x64`, `@lmdb/*`) — this is what the old macOS/arm64 lockfile omitted and
  why `npm ci` failed on Linux. With that fixed, `ci.yml`/`release.yml` switch `npm install` →
  **`npm ci`**, drop the unpinned global `npm install -g @ionic/cli`, and build via `npm run build`
  (`ng build`). Verified on Node 24: `npm ci` + `ng lint` + prod build all green.
- **CSRF code-scanning alert (#1, High) dismissed** as "won't fix": the server is a stateless
  REST API authenticated by a JWT **bearer token in the Authorization header** (`AuthFilter`) — no
  session cookies / form login — so `csrf(disable)` in `WebConfig` is correct; CSRF defends
  cookie/session auth only.
- **Still capping the score (out of repo-code control):** Code-Review (0) and Contributors (0) are
  structural for a solo maintainer — Scorecard only counts approvals from *other* people.
  Branch-Protection (5) wants `enforce_admins` on + 2 reviewers + CODEOWNERS; CII-Best-Practices (2)
  needs the bestpractices.dev questionnaire completed. Vulnerabilities + Pinned wins alone should
  push the aggregate over 8.
- **Deflaked `BusLifecycleDisconnectIT` (2026-07-13):** PR CI intermittently red on this real-TCP
  server IT — two of its tests timed out at the initial request round-trip (handler hadn't seen the
  routed `Request` within a 3s `CountDownLatch` budget). Failure was pure CI-load timing (the PR is
  npm/workflow-only, no server code; passes deterministically on a dev box). Every per-step timeout
  now uses a shared `STEP_TIMEOUT_SECONDS = 10` constant and the class `@Timeout` went 30s → 60s —
  a ceiling, not an expected latency; genuine hangs still trip the class timeout.
- **PR #157 merged to `main` via `--admin`** (2026-07-13): all 5 checks green; branch protection's
  1-review requirement is structural for a solo maintainer (see Code-Review/Contributors above), so
  squash-merged with admin override, consistent with the Dependabot sweep.

## Consumer resilience + JDBC schema fixes (2026-07-03) — released as 2.1.1

Five commits on `main` (`884ddac5`..`0222db14`), version **2.1.1** (renumbered from 2.1.3 — patch +1 over last published 2.1.0; 2.1.1/2.1.2/2.1.3 local builds were never published):

- **`feat(consumer)` — transient failures redeliver instead of dead-lettering:** new
  `TransientConsumerException` (evento-common); `ConsumerProcessor.isTransient(...)` walks the
  cause chain (class names + high-signal messages, no transport/JDBC imports) and, for a downed
  collaborator / timeout / refused-reset connection, leaves the checkpoint in place and throws the
  typed signal instead of DLQ-ing. `SagaEngine`/`ProjectorEngine` treat it like a channel error →
  exponential backoff. Permanent failures still dead-letter (poison-pill protection).
  `SagaUnderDownedDependencyTest` covers liveness, checkpoint preservation, DLQ for permanent
  failures, exactly-once after recovery, and documents the idempotency hazard for side effects
  placed before the failing step.
- **`fix(jdbc)` — Flyway baseline bug:** on a non-empty schema, default baseline 1 silently skipped
  `V1__init_v2_consumer_state` ("no migration necessary", tables never created). Now
  `baselineVersion("0")`. Regression IT `FlywayMigratorNonEmptySchemaIT` (Testcontainers, gated on
  `EVENTO_RUN_JDBC_IT=true`).
- **`feat(jdbc)` — auto-migrate:** `JdbcConsumerStateStore` runs `FlywayMigrator.migrate` lazily on
  first connection (once per store, retryable on failure); new `autoMigrate` constructor flag
  (default `true`) to opt out when the schema is managed externally.
- **`feat(bundle)` — fail fast on field injection:** `ComponentManager` rejects
  `@Autowired`/`@Inject` fields at instantiation (detected by annotation name, no new deps) with an
  actionable error pointing to constructor wiring, instead of a late NPE.

- **`fix(bundle)` — ASM scan crashed on null literals (`51fc2cc1`):** `AsmInvocationScanner`'s
  abstract stack is an `ArrayDeque`, which rejects the raw-`null` "unknown ref" marker with a
  message-less NPE — every real-world handler containing a null literal / array op logged
  "ASM invocation scan failed … : null" and silently lost its invocation edges (diagnosed live
  from a field bundle's logs). Unknown refs are now a non-null `UNKNOWN` (`"?"`) sentinel;
  regression fixture `UnknownRefStackFixture` packs ACONST_NULL + ANEWARRAY + AALOAD.

Verified: full suite green on JDK 25 + JDBC ITs green under Docker (new Flyway IT ran, 1/1 passed).
**Released:** tag `v2.1.1` pushed 2026-07-03 (triggers release.yml + Maven Central publish).

**Field note (2026-07-03):** a field bundle's dev deploy hung before the start hook — its
dedicated consumer DB had been baselined at 1 by the old FlywayMigrator (non-empty schema), so
`evento_v2_*` tables were never created and no projector could reach head. Remedy for
already-poisoned DBs: run `V1__init_v2_consumer_state.sql` manually (or drop
`evento_v2_schema_history` and restart on ≥2.1.1). The 2.1.1 baseline fix only protects fresh DBs.

## Confinement check (2026-06-06) — released as v2.1.0

Branch `feat/confinement-check`, merged to `main` and released as **v2.1.0** (tag push triggers
release.yml + Maven Central publish). Motivated by peer review of the
RECQ paper (Prop. 2's confinement assumption was a *silent* failure mode): registration-time
detection of gateway calls invisible to static extraction.

- **`ConfinementScanner` (new, evento-bundle):** ASM sweep over every class in the scanned
  packages that is *not* a registered component; flags each `CommandGateway.send/sendAndWait` /
  `QueryGateway.query` call site there (class, method, line, kind). Reuses the gateway-call
  predicates now exposed package-private on `AsmInvocationScanner`.
- **`AsmInvocationScanner`:** `Result` gains `unresolved` (line → kind) — gateway calls whose
  payload is typed as the abstract `Command`/`Query` base (concrete type unresolvable) are now
  reported instead of silently dropped from the emit set.
- **Wiring (`EventoBundle.start`):** Reflections now configured with
  `SubTypes.filterResultsBy(c -> true)` so the whole package can be swept; component classes =
  union of the 7 component annotations. Violations → `logger.warn`; new builder flag
  **`strictConfinement`** (default `false`) → `IllegalStateException` at start-up (covers both
  gateway-leaks and unresolved sends; the latter via `HandlerMetadataBuilder.build(..., strict)`).
- **Tests:** `ConfinementScannerTest` (+ fixtures `confinement/LeakyHelperFixture`,
  `CleanHelperFixture`, `ComponentServiceFixture`, and `AbstractSendFixture`). Full
  `:evento-bundle:test`, `:evento-common:test`, `:evento-lab:test`, `:evento-lab-ms-it:test` green
  on JDK 25.

## OpenSSF Scorecard — round 3: Vulnerabilities + Binary-Artifacts + Fuzzing (2026-05-31, later still)

Branch `chore/dependency-upgrades` (not yet committed/pushed — changes in the working tree).
Tackled the three remaining *non-structural* Scorecard checks. Full detail in
[`SCORECARD-PLAN.md`](SCORECARD-PLAN.md).

- **Vulnerabilities (0 → expected high):** upgraded `evento-gui` across every breaking major —
  **Angular 18 → 21** (three `ng update` hops), ngx-markdown 18→21 + marked 12→16, ng-apexcharts
  1→2 + apexcharts 3→5, @ionic/angular 8.3→8.8.8 (+`skipLibCheck`), @ngx-translate 15→17 (loader
  API migration), Capacitor 6→8, mermaid 9→11, jsdom 20→29, jwt-decode 3→4, ESLint 8→9 (flat
  config). **`npm audit` 97 → 5**; the 5 left are unfixable (4 build-only dev-server transitives of
  the latest Angular toolchain + abandoned `mxgraph`). Production build green after every step.
  TypeScript held at `~5.9` and zone.js at `~0.15` (Angular 21 peers).
- **Binary-Artifacts (8 → expected higher):** deleted the unused `graphvizlib.wasm` (1 MB) + its 3
  dead deps (`graphviz-wasm`/`graphviz-builder`/`vizjs`, imported nowhere). Only `gradle-wrapper.jar`
  remains (required, validated in CI).
- **Fuzzing (0 → expected 10):** Jazzer `@FuzzTest` (`CborCodecFuzzTest` in `evento-transport-api`)
  on the CBOR `Codec.decode` — the most exposed parser (every wire byte hits it pre-auth). Per-PR CI
  runs it in fast regression mode; new weekly `fuzz.yml` runs `JAZZER_FUZZ=1` (libFuzzer mutation,
  120 s/target). Validated on JDK 25: 2.77 M execs/16 s, zero findings. Scorecard detects the
  `com.code_intelligence.jazzer` import.

**Not done (structural / manual):** Code-Review (needs a 2nd approver), Branch-Protection → higher
(enforce-admins/signed-commits conflicts with solo bypass), CII-Best-Practices badge (manual
registration). Backend Gradle deps untouched (Dependabot-managed).

## OpenSSF Scorecard — P0/P1/P2 round 2 (2026-05-31, later)

Second Scorecard pass off [`SCORECARD-PLAN.md`](SCORECARD-PLAN.md), landed via **PR #99**
(`chore/scorecard-p0-p1`, merged to `main` by admin-bypass) and re-scanned:
- **P0 Branch-Protection (-1 → 5):** `scorecard.yml` now passes `repo_token: ${{ secrets.SCORECARD_TOKEN }}`
  (classic PAT, maintainer-created) so Scorecard can read the live rules. Was `-1 internal error`
  (excluded); now a counted **High**-weight check.
- **P1 Pinned-Dependencies (8 → 9):** removed the last `pip install requests` — `publish.py`
  rewritten against stdlib (`urllib.request` + `base64` Basic auth); dropped `setup-python` +
  `pip install` from `maven-build-and-push-repository.yaml`; promote step runs `python3 publish.py`.
- **P2 CI-Tests (-1 → 10):** "1/1 merged PRs checked by CI" — credited by landing via a real PR.
- **Security:** `token.txt` (live PAT, was untracked + unignored) removed; `.gitignore` now blocks
  `token.txt`/`*.pat`/`*.token`.
- **Overall holds at 6.9** — now honest (includes Branch-Protection, previously excluded). The new
  counted High-weight 5 offsets the CI-Tests gain.

**Still capped by solo-maintainer structure:** Code-Review 0 ("0/28 approved changesets" — admin-bypass
merges have no approval); Vulnerabilities 0 (GUI majors, separate project); CII-Best-Practices 0 (manual
badge registration). **Skipped (marginal):** P1b Pinned-Deps 9→10 — the 2 leftover unpinned npm globals
are `npm install -g @ionic/cli@7.2.1` at `release.yml:61,141`; →10 needs ionic CLI as a lockfile devDep.

**Scheduled:** weekly remote routine `trig_01HZW2pKixvnjfSRDTT6mopp` (Tuesdays 12:00 UTC) re-checks the
Scorecard API and reports deltas vs the 6.9 baseline.

## OpenSSF Scorecard hardening (2026-05-31)

Worked the Scorecard report (was **5.4/10**). Shipped to `main` (admin-bypass pushes,
`0e73b72a` + `1468ddfa`):
- **Branch-Protection:** enabled on `main` (PR + 1 approval, dismiss-stale, required checks
  `build-and-test`/`jdbc-integration-tests`/`Analyze Java`, no force-push/delete, admins bypass).
- **Signed-Releases:** new consolidated `release.yml` (tag-triggered) — signed boot jar on a
  GitHub Release (cosign keyless sign-blob + SLSA provenance + checksums), multi-arch
  `linux/amd64,arm64` image to GHCR + Docker Hub (cosign-signed by digest, provenance, SBOM),
  and libraries to GitHub Packages. No new signing secrets (keyless).
- **Maven Central kept + made CI-capable:** the 5 publishable modules now declare both the
  ossrh (Central) and GitHubPackages repos; each workflow targets only its own repo. Creds +
  in-memory GPG key resolve from env (CI) or `gradle.properties` (local). `publish.py` is now
  env-aware and run by `maven-build-and-push-repository.yaml` to promote the `com.eventoframework`
  namespace after staging upload. Uploaded `MAVEN_CENTRAL_USERNAME/PASSWORD` + `SIGNING_KEY`
  (armored)/`SIGNING_PASSWORD` repo secrets via `gh`. jdbc (no Central target before) now included.
- **Pinned-Dependencies:** all 18 Action refs pinned to commit SHAs (`# vX` comments for
  Dependabot); Temurin bases pinned by digest; EOL/unpublished `openjdk:19` migrated to
  digest-pinned Temurin 25 JRE (+curl); `@ionic/cli@7.2.1` pinned.
- **Token-Permissions:** `codeql.yml` `security-events:write` scoped to the analyze job.
- Removed `docker-build-and-push-server.yml` (superseded by `release.yml`).

**Decisions deferred by maintainer:** License left at 9/10 (custom dual-license, classifier
won't match); **Vulnerabilities (~109)** deferred — `npm audit fix` (non-breaking) resolves 0;
all require breaking GUI majors (Angular 18→21, mermaid, Capacitor) = a separate project.
**Manual/TODO:** CII-Best-Practices badge (register at bestpractices.dev); Contributors check is
structural (solo project). Release workflows fire only on a `v*` tag — caveat: arm64 image builds
the jar under QEMU emulation (slow); optional future opt to build the arch-independent jar once.

## Enterprise-readiness assessment (2026-05-30)

`evento-parser` removed (`21d8cd78`) — the last consumer of the parser-based
`BundleDescription` model is gone now that ASM self-discovery + self-description parity
shipped. Module map in `ARCHITECTURE.md` §2 updated; §14 metrics claim corrected (not wired).

Ran a full enterprise-readiness assessment of the 6 production modules, then implemented
and **merged to `main`** the safe high-value tranche. Findings + phased plan + live tracker
in [`ENTERPRISE-PLAN.md`](ENTERPRISE-PLAN.md). Shipped (10 commits, `7c9ddf83`..`e91cd0dd`):
- **P0:** `PgDistributedLock` SQLi parameterized; `ChunkReassembler` bounded (byte/stream/TTL caps);
  `TracingAgent` marked honest no-op.
- **P1:** Micrometer wired (`BusMetricsBinder` + Prometheus); `BusHealthIndicator` + probes;
  secure-by-default (externalized JWT key, opt-in wire `TokenValidator`, REST `security.mode=open|token`,
  configurable CORS); opt-in polymorphic-deserialization allowlist (`PayloadTypeAllowlist`).
- **P2:** bus maintenance reaper (`ForwardingTable` + `reconnectBuffer`); Hikari/lock-lifecycle docs.
- **CI/build:** full server suite + JDBC IT job in CI; Netty reconciled to 4.1.124.
- Corrected over-claims: Maven/signing creds **not** committed (gitignored); logged `token=` is the
  internal connection UUID (not the secret); Dependabot/CodeQL/Scorecard already present.

**Not done (need a decision or a focused effort, see plan):** GUI token flow (separate plan);
event-store Flyway migration (10b — risky schema-bootstrap rework, needs a real Postgres to verify);
web/REST auth tests (12); `TransportServer.stop()` deadline (10 — SPI change); version catalog (13).
Item 7 hardening is opt-in only (default unchanged); enabling it per-deployment is an ops step.

## Deployment rip-out (2026-05-29)

The server no longer accepts bundle uploads, stores JARs, or carries any
deploy/scale config. Bundles are known to the server **only** via runtime
self-registration (`AutoDiscoveryService` over the wire). Removed:

- **Upload path:** `BundleController` POST `/` (`registerBundle`),
  `BundleService.register(...)` + `checkIsDAG()`, `ArtifactController` (deleted),
  `evento.file.upload-dir` (properties + docker-compose), `docker-spawn.py`,
  `evento_deploy_spawn_script`, `privileged: true`.
- **Per-bundle config:** env + VM options endpoints/service methods, `Bundle`
  fields `bucketType`/`artifactCoordinates`/`artifactOriginalName`/`environment`/
  `vmOptions`/`autorun`/`deployable`, `BucketType` enum (deleted), the two
  `core__bundle__{environment,vm_option}` tables, schema columns (with upgrade
  `ALTER`s). `Bundle` now tracks a single `instanceId` for leave-cleanup.
- **Parser:** `BundleDescription.autorun`/`deployable` + `EVENTO_BUNDLE_AUTORUN_PROPERTY`.
- **Auth:** `TokenRole.ROLE_DEPLOY` / `ROLE_PUBLISH` removed.
- **GUI:** spawn/kill buttons + service methods, env/VM-options editor, deployable
  settings rows, bundle-upload UI; dashboard metric `deployableBundleCount` →
  `bundleWithHandlersCount` (`countWithHandlers`).

Companion docs:
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — authoritative reference for architecture, design, classes, tests
- [`PLAN.md`](PLAN.md) — historical v2 rewrite plan (all PRs shipped)
- `STATUS.md` (this file) — session delta; update at end of every session

---

## Current state

| Item | State |
|---|---|
| Branch | **`main`** (active development). `next` merged. |
| Version | **`2.3.0`** (latest `chore(release)` on `main`; 2.1.1 was the last entry detailed here). |
| v2 rewrite | **Complete** — all 3 PRs (transport / server / bundle) shipped |
| Test count | ~245 on JDK 25 (transport, server, common, bundle, lab, lab-ms); 50+ JDBC ITs gated on Docker |
| Known issues | None open post Fix A–D |

## What shipped (v2 rewrite summary)

- **Transport:** `evento-transport-api` (sealed `Message` SPI, `InMemoryTransport`) +
  `evento-transport-netty` (Netty pipeline, chunking, TLS, heartbeat, zero-copy forwarding)
- **Server bus:** `BusLifecycle` orchestrator replacing `MessageBus.java`; composable
  `ConnectionRegistry`, `ClusterRegistry`, `CorrelationStore`, `ForwardingTable`,
  `HandshakeHandler`, `TokenValidator`, `MessageRouter`, `BusEventBus`
- **Bundle client:** `BundleClient` + `ConnectionSupervisor`, `BundleCorrelationTracker`,
  `ProcessedRequestCache`, `HandlerRegistry`, `InboundDispatcher`, `EventoServerAdapter`
- **Consumer engines:** `ProjectorEngine`, `SagaEngine`, `ObserverEngine`, `EngineSupervisor`
  composed on five focused SPIs + JDBC impls (Postgres + MySQL, Flyway migrations)
- **Command broker:** `CommandBrokerHandler` restores aggregate + service command interception
  on top of `BusLifecycle`
- **v1 deletion:** `MessageBus.java`, v1 bundle transport (1 634 LOC), v1 consumer abstract class all gone
- **Post-RC1 fixes:** Fix A (superseded-session race), Fix B (FK violation), Fix C (DEGRADED
  drops), Fix D (QoS reconnect delivery for in-flight responses)

## v2.0.0 GA — shipped (2026-05-30)

`2.0.0` was tagged and pushed, triggering the **Publish to Maven Central** and
**Docker Build & Push — Server** workflows. The pre-GA staging soak (deploy to
staging, soak 1–2 weeks with early adopters) was **skipped by maintainer decision**.
Post-release: confirm both workflows succeeded (Actions tab), verify artifacts on
Maven Central (`com.eventoframework:evento-bundle:2.0.0`) and the
`eventoframework/evento-server:2.0.0` Docker image, then watch for adopter findings.

## Next feature planning

### ASM-based self-discovery of invocations (2026-05-26) ✅

**Goal:** eliminate the `evento-cli` static-analysis step for building the dependency graph.
Bundles now scan their own bytecode at startup and publish invocation edges as part of `BundleDiscoveryInfo`.

**Changes shipped:**

| Module | Change |
|--------|--------|
| `evento-common` | `RegisteredHandler` +`invokedCommands: List<String>` + `invokedQueries: List<String>` |
| `evento-bundle` | `AsmInvocationScanner` — single-pass class scan + BFS from handler through intra-class call graph |
| `evento-bundle` | `HandlerMetadataBuilder` — calls scanner for every handler (aggregate, service, projector, observer, saga, projection, invoker) |
| `evento-bundle` | `InvokerManager` — exposes `handlerMethods` map so metadata builder can access Method objects for invokers |
| `evento-bundle/build.gradle` | `org.ow2.asm:asm:9.10.1` (JDK 25 / class file v69 compatible) |

**Algorithm guarantees:**
- Detects direct `gateway.send(new Cmd())` calls
- Detects transitive calls through any depth of private/package helper methods (BFS, cycle-safe)
- Detects lambda bodies via `INVOKEDYNAMIC` → `LambdaMetafactory` bootstrap handle tracing
- Isolated per handler — scanning `handlerA` cannot bleed into `handlerB`

**Tests:** 9 tests in `AsmInvocationScannerTest` covering direct, one-hop, three-hop, lambda, ServiceCommand, Query, isolation, and empty cases.

**Server-side complete (2026-05-27):** `AutoDiscoveryService.onNodeJoin` now:
- Calls `buildInvocations(registeredHandler, bundle.getId())` when creating a new ephemeral handler
- Calls the same helper when an existing handler has empty invocations (backfill on re-registration)
- `buildInvocations` iterates `invokedCommands` and `invokedQueries`, resolves or creates ephemeral
  `Payload` entities (type `Command`/`Query`), and returns `Map<Integer, Payload>` for `Handler.invocations`
- `resolveOrCreatePayload` reuses existing payloads or creates ephemeral ones with `jsonSchema="null"`,
  `validJsonSchema=false`, same pattern as handler/component creation

---

### Full self-description parity with CLI — PLAN (not yet started)

**Goal:** Make bundle startup registration carry everything that `BundleDescription` (CLI) carries,
so the `evento-cli` static-analysis + publish step is entirely optional.
Excluded intentionally: JAR upload, `autorun`, `deployable`, min/max instances, `artifactCoordinates`.

#### Source-link URL formula

The server builds a clickable source link from three pieces:
```
{bundle.repositoryUrl}/{component.path}#{bundle.linePrefix}{line}
```
Example (Bitbucket — `linePrefix = "lines-"`):
```
https://bitbucket.org/myorg/repo/src/main/order-bundle/com/example/OrderAggregate.java#lines-42
```
Example (GitHub/GitLab — `linePrefix = "L"`):
```
https://github.com/myorg/repo/blob/main/order-bundle/com/example/OrderAggregate.java#L42
```
- `repositoryUrl` — repo browser base URL for this bundle+branch (deployment-time config, not in bytecode)
- `linePrefix` — anchor format (`lines-` for Bitbucket, `L` for GitHub/GitLab)
- `component.path` — relative source path extracted by ASM (e.g. `com/example/OrderAggregate.java`)
- `line` — component, handler, payload, or invocation line depending on what is being linked

#### Gap being closed

| Level | Currently missing from wire protocol |
|-------|--------------------------------------|
| Bundle | `description`, `detail`, `repositoryUrl`, `linePrefix` |
| Component | `description`, `detail`, `path` (source file relative path), `line` (class declaration line) |
| Handler | `line` (method declaration line) |
| Payload | `description`, `detail`, `path`, `line` (currently only `schema` + `domain` in `String[]`) |
| Invocations | line numbers (currently `List<String>` names only; server model uses `Map<Integer, Payload>`) |

#### Description/Detail standard

Javadoc is stripped from class files at compile time. The solution is a lightweight annotation in `evento-common`:
```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface EventoDescription {
    String value() default "";   // short one-liner shown in dashboards
    String detail() default "";  // markdown long-form
}
```
Usage:
```java
@EventoDescription(value = "Manages order lifecycle", detail = "Handles all commands that mutate order state...")
public class OrderAggregate extends Aggregate { ... }
```
Fallback when absent: description = class simple name; detail = "". Zero effort for developers who skip it.

#### Repository URL and line prefix — application.properties

`repositoryUrl` and `linePrefix` come from deployment configuration, not bytecode.
Added as optional fields on `EventoBundle.Builder`:
```java
EventoBundle.Builder.builder()
    .bundleId("order-service")
    .repositoryUrl("https://bitbucket.org/myorg/repo/src/main/order-service")
    .linePrefix("lines-")
    ...
```
In Spring Boot applications, inject via:
```java
@Value("${evento.bundle.repository-url:}") String repositoryUrl,
@Value("${evento.bundle.line-prefix:L}")   String linePrefix
```
Standard property keys (document in ARCHITECTURE.md):
- `evento.bundle.repository-url` — no default (empty = source links disabled)
- `evento.bundle.line-prefix` — default `L`

#### Implementation steps (in order)

**Step 1 — `evento-common`** ✅
- [x] `@EventoDescription` annotation in `com.evento.common.modeling.annotations`

**Step 2 — `evento-transport-api`** ✅
- [x] `PayloadDiscoveryInfo` record (schema, domain, description, detail, path, line)
- [x] `BundleDiscoveryInfo` uses `Map<String, PayloadDiscoveryInfo>`; adds description, detail, repositoryUrl, linePrefix

**Step 3 — `evento-common`: enrich `RegisteredHandler`** ✅
- [x] componentDescription, componentDetail, componentPath, componentLine
- [x] handlerLine
- [x] invokedCommands/invokedQueries: `Map<Integer, String>` (source line → simple name)

**Step 4 — `evento-bundle`: ASM extraction + config wiring** ✅
- [x] `AsmClassMetadataScanner`: sourcePath (visitSource + package), declarationLine (min <init> line), description/detail (@EventoDescription via reflection)
- [x] `AsmInvocationScanner`: tracks currentLine via visitLineNumber; returns Map<Integer,String>; handlerLine in Result
- [x] `HandlerMetadataBuilder`: applyComponentMetadata + applyInvocations for all handler types; PayloadDiscoveryInfo with schema/domain/description/detail/path/line
- [x] `EventoBundle.Builder`: repositoryUrl, linePrefix, description, detail fields
- [x] `BundleClientConfig`: all new fields, payloadInfo type changed
- [x] `ConnectionSupervisor`: passes all new fields to BundleDiscoveryInfo

**Step 5 — `evento-server`** ✅
- [x] Bundle JPA entity: repositoryUrl column added
- [x] AutoDiscoveryService: bundle description/detail/repositoryUrl/linePrefix, component path/line/description/detail, handler line, payload description/detail/path/line, invocations keyed by real source line

**Step 6 — Tests (unit)** ✅
- [x] AsmInvocationScannerTest updated for Map<Integer,String>; handlerLine > 0; invocation keys are source lines
- [x] Server IT tests (BusLifecycleIT, BusLifecycleFacadeNettyIT) updated for new BundleDiscoveryInfo constructor and PayloadDiscoveryInfo
- [x] AsmClassMetadataScannerTest — 6 tests: annotated/plain description, sourcePath, declarationLine
- [x] `AsmClassMetadataScanner`: null-classloader guard (bootstrap-loaded classes → system classloader fallback)

**Step 7 — End-to-end verification** ✅
- [x] Started evento-server locally (Docker Postgres 16 ephemeral)
- [x] Started lab-ms-command with `repositoryUrl=https://github.com/...` + `linePrefix=L`
- [x] `GET /api/bundle/lab-ms-command` → repositoryUrl ✅ linePrefix ✅ handler path/line ✅
- [x] `GET /api/catalog/component/OrderAggregate` → path=`com/evento/lab/ms/command/aggregate/OrderAggregate.java`, line=14, repositoryUrl correct
- [x] Source link generated: `{repositoryUrl}/{path}#L{line}` resolves to correct GitHub URL
- [x] `GET /api/catalog/payload/CreateOrderCommand` → path=`com/evento/lab/ms/api/command/CreateOrderCommand.java`, line=12
- [x] `GET /api/flows/bundle/lab-ms-command` → graph nodes include source location
- [x] `schema.sql` fix: added `repository_url text null` column + `ALTER TABLE … ADD COLUMN IF NOT EXISTS` for live upgrades
- [x] `BundleDto` and `ComponentDTO` updated to expose `repositoryUrl` in REST responses
- [x] No regression in `evento-lab-ms-it` IT suite; `evento-lab` InMemoryConsumerIT flaky test is pre-existing

#### Key files to read at session start
- `evento-transport-api/.../BundleDiscoveryInfo.java`
- `evento-common/.../RegisteredHandler.java`
- `evento-bundle/.../AsmInvocationScanner.java`
- `evento-bundle/.../HandlerMetadataBuilder.java`
- `evento-bundle/.../client/BundleClientConfig.java` — add `repositoryUrl`/`linePrefix`
- `evento-bundle/.../client/connection/ConnectionSupervisor.java` line 294 — constructs `BundleDiscoveryInfo`
- `evento-bundle/.../EventoBundle.java` Builder — add `repositoryUrl`/`linePrefix` setters
- `evento-server/.../AutoDiscoveryService.java`
- `evento-server/domain/model/core/Bundle.java` — add `repositoryUrl` field

---

### evento-cli removal (2026-05-29) ✅

With ASM self-discovery + full self-description parity shipped (above), the `evento-cli`
static-analysis + publish step is fully redundant. Module deleted.

- Deleted `evento-cli/` (`PublishBundle`, `UpdateVersion`, `Test`) + `settings.gradle` include
- Deleted `.github/workflows/cli-release.yaml`; removed CLI from README, `ARCHITECTURE.md`, `bug_report.yml`
- ~~**Kept** `evento-parser`~~ — **superseded:** `evento-parser` was removed on 2026-05-30
  (`21d8cd78`). See the 2026-05-30 entry below.
- **Dropped, not migrated:** deploy-by-upload *client* (server endpoint stays) and the
  `UpdateVersion` version-bump helper (now a manual edit of `evento.bundle.version`); both were
  intentionally out of scope for auto-discovery parity
- `./gradlew projects` configures cleanly without the module

## How to run locally

```bash
# Build (skip tests)
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./gradlew clean build -x test

# Full test suite
JAVA_HOME=$(/usr/libexec/java_home -v 25) ./gradlew \
  :evento-transport-api:test \
  :evento-transport-netty:test \
  :evento-server:test --tests 'com.evento.server.bus.*' \
  :evento-common:test \
  :evento-bundle:test \
  :evento-consumer-state-store:evento-consumer-state-store-jdbc:test \
  :evento-lab:test \
  :evento-lab-microservices:evento-lab-ms-it:test

# JDBC ITs (requires Docker)
EVENTO_RUN_JDBC_IT=true JAVA_HOME=$(/usr/libexec/java_home -v 25) \
  ./gradlew :evento-consumer-state-store:evento-consumer-state-store-jdbc:test
```

## Notes for Claude on resume

Read `ARCHITECTURE.md` first — it has the full module map, wire protocol, class responsibilities,
design decisions, and test infrastructure. This `STATUS.md` is the session delta only.
Commit pattern: `feat(module): …` / `fix(module): …` / `chore(build): …` with rich body.
