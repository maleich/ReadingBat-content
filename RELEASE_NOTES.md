# Release Notes

## 1.4.0 — 2026-12-02

A dependency release. `readingbat-core` moves from 3.5.0 to 3.7.0, Kotlin to
2.5.0, and the Gradle wrapper to 9.9.3. It also ships the fixes that make
`make uber` and the `Procfile` start the server again. No challenge content
has changed, and nothing about authoring or registering challenges is
different.

### Highlights

- **Framework bump.** `readingbat-core`/`readingbat-kotest` move to 3.7.0,
  two minor releases, which is why this is 1.4.0 rather than a patch. 3.6.0
  replaces the pgjdbc-ng database driver with the PostgreSQL JDBC driver;
  3.7.0 runs the Prometheus agent inside the server through prometheus-proxy's
  Ktor plugin and moves the Kotlin scripting runtime that evaluates Kotlin
  challenges to 2.5.0. `ContentTests` passes unchanged, and the fat jar,
  started the way the `Procfile` starts it, serves the site.
- **Kotlin 2.5.0.** The build moves with the framework. `core-utils` moves to
  5.5.0, Ktor to 3.6.2, Kotest to 6.2.7, and `kotlin-logging` to 8.0.7.
- **The uberjar runs again.** `make uberjar` (and so `make uber`) called an
  `uberjar` task the build doesn't define; it now runs the Ktor plugin's
  `buildFatJar`, which writes `build/libs/server.jar`. The main class was
  `ContentServerKt`, which the build never produces, so `make run` and the
  `Procfile`'s `java -jar` both failed at startup; it is now `ContentServer`.
- **Tooling.** The Gradle wrapper moves to 9.9.3, detekt to 2.0.0-alpha.7,
  and the Gradle Versions plugin to 0.67.0.

### Upgrade notes

- Nothing in the DSL or the content layout changed; existing `Content.kt`
  declarations and challenge files work as-is.
- This repo's `application.conf` has `dbmsEnabled = false` and no `agent`
  section, so the two `readingbat-core` upgrade steps below don't apply to it
  as shipped. A deployment that turned either on needs them:
  - **Database (3.6.0).** `DBMS_URL` changes from
    `jdbc:pgsql://<host>:<port>/readingbat?ssl.mode=Require` to
    `jdbc:postgresql://<host>:<port>/readingbat?sslmode=require`. Leave
    `DBMS_DRIVER_CLASSNAME` unset, or remove it if it names
    `com.impossibl.postgres.jdbc.PGDriver`. The server stops at startup on the
    old settings.
  - **Prometheus agent (3.7.0).** The server stops at startup while
    `agent.enabled` or `AGENT_ENABLED` is `true`. Move the settings to the
    `prometheus-proxy.agent` section (the proxy host to
    `prometheus-proxy.agent.proxy` or `PROMETHEUS_PROXY`), then remove
    `agent.enabled` and `AGENT_ENABLED`.
- Building still requires **JDK 25**, and detekt is still on a `2.0.0-alpha`
  line.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.5.0            |
| Ktor             | 3.6.2            |
| readingbat-core  | 3.7.0            |
| Kotest           | 6.2.7            |
| core-utils       | 5.5.0            |
| kotlin-logging   | 8.0.7            |
| Gradle           | 9.9.3            |
| kotlinter        | 5.7.0            |
| detekt           | 2.0.0-alpha.7    |

## 1.3.0 — 2026-10-13

A dependency and tooling release. `readingbat-core` takes a minor bump, the
Gradle wrapper moves to 9.8.1, the Gradle configuration cache is on, and
`make versions` now shows only what needs attention. No challenge content has
changed, and nothing about authoring or registering challenges is different.

### Highlights

- **Framework bump.** `readingbat-core`/`readingbat-kotest` move to 3.5.0, a
  minor release, which is why this is 1.3.0 rather than a patch. Kotlin moves
  to 2.4.21, and `core-utils` jumps from 3.2.2 to 5.1.1. `ContentTests` passes
  unchanged against the new versions.
- **Quieter `make versions`.** It now prints one line per outdated dependency
  (`group:name current -> latest`), one per dependency it could not check, and
  a Gradle update if there is one. When nothing is behind, it says so. The
  plugin's full report, up-to-date dependencies included, moves to the new
  `make versions-all`.
- **Configuration cache on.** `gradle.properties` turns on
  `org.gradle.configuration-cache`, so a repeat build skips configuration
  entirely. The tests and the fat jar both build with the cache on.
  `dependencyUpdates` is the one task that isn't compatible, and the `make
  versions` targets opt it out per run.
- **Daemon settings.** `gradle.properties` also gives the Gradle and Kotlin
  daemons a 4 GB heap, a heap dump on out-of-memory, and UTF-8 file encoding.
- **Gradle wrapper 9.8.1.** The wrapper JAR, `gradle-wrapper.properties`,
  `gradlew.bat`, and the `gradle-wrapper` entry in the version catalog all move
  together. The Gradle Versions plugin moves to 0.66.0.
- **CI actions refreshed.** `actions/checkout` v7, `actions/setup-java` v6,
  `gradle/actions/setup-gradle` v6, and `actions/upload-artifact` v7. A new
  `.github/dependabot.yml` checks them weekly so they don't drift again.

### Upgrade notes

- Nothing in the DSL or the content layout changed; existing `Content.kt`
  declarations and challenge files work as-is. The `core-utils` classes
  `Content.kt` imports (`FileSystemSource`, `GitHubRepo`, `OwnerType`) are
  unchanged across its 3.x → 5.x jump.
- The Gradle daemons now ask for a 4 GB heap. On a machine short of memory,
  lower `org.gradle.jvmargs` in `gradle.properties`.
- If a plugin you add later fails under the configuration cache,
  `--no-configuration-cache` turns the cache off for a single run.
- Building still requires **JDK 25**, and detekt is still on a `2.0.0-alpha`
  line.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.4.21           |
| Ktor             | 3.6.0            |
| readingbat-core  | 3.5.0            |
| Kotest           | 6.2.5            |
| core-utils       | 5.1.1            |
| kotlin-logging   | 8.0.4            |
| Gradle           | 9.8.1            |
| kotlinter        | 5.7.0            |
| detekt           | 2.0.0-alpha.6    |
| Versions plugin  | 0.66.0           |
| JVM toolchain    | 25               |

## 1.2.0 — 2026-09-21

A dependency and tooling release. Ktor and `readingbat-core` both take minor
bumps, the Gradle wrapper moves to 9.7.1, and the repository gains a
`.gitattributes` file that settles line endings once and for all. No challenge
content has changed, and nothing about authoring or registering challenges is
different.

### Highlights

- **Framework bumps.** `readingbat-core`/`readingbat-kotest` move to 3.4.0 and
  Ktor to 3.6.0 — both minor releases, which is why this is 1.2.0 rather than a
  patch. `ContentTests` passes unchanged against the new versions.
- **Tooling refresh.** Kotest 6.2.5, kotlinter 5.7.0, detekt 2.0.0-alpha.6, and
  the Gradle Versions plugin 0.64.0.
- **Gradle wrapper 9.7.1.** The wrapper JAR, `gradle-wrapper.properties`, and
  the `gradle-wrapper` entry in the version catalog (the one `make
  upgrade-wrapper` rewrites via `sed`) all move together.
- **Line endings normalized.** A new `.gitattributes` stores every text file as
  LF while keeping `*.bat` CRLF and `gradlew` LF in the working tree, marks
  `*.jar` and `*.png` binary, and marks `gradlew`, `gradlew.bat`, and
  `gradle/wrapper/*` as `linguist-vendored` so GitHub's language bar reflects
  the Python, Java, and Kotlin challenge content instead of the vendored
  wrapper scripts.
- **Changelog backfill.** The `1.0.0` entry now carries its real date
  (2026-04-30) and a one-line description instead of the placeholder
  "Initial template" heading.

### Upgrade notes

- Nothing in the DSL or the content layout changed; existing `Content.kt`
  declarations and challenge files work as-is.
- After pulling this release, a `git status` may show text files as modified
  once Git renormalizes them to LF. `git add --renormalize .` settles it; the
  file contents are unchanged.
- Building still requires **JDK 25**, and detekt is still on a `2.0.0-alpha`
  line.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.4.10           |
| Ktor             | 3.6.0            |
| readingbat-core  | 3.4.0            |
| Kotest           | 6.2.5            |
| core-utils       | 3.2.2            |
| kotlin-logging   | 8.0.4            |
| Gradle           | 9.7.1            |
| kotlinter        | 5.7.0            |
| detekt           | 2.0.0-alpha.6    |
| Versions plugin  | 0.64.0           |
| JVM toolchain    | 25               |

## 1.1.1 — 2026-08-01

A small patch release: dependency refresh, a build cleanup, and a leaner
`CLAUDE.md`. No challenge content has changed, and nothing about authoring or
registering challenges is different.

### Highlights

- **Dependency refresh.** `readingbat-core`/`readingbat-kotest` move to 3.3.1
  and `core-utils` to 3.2.2. Everything else in the catalog is unchanged from
  1.1.0.
- **Versions plugin relocated.** The Gradle Versions plugin moves to 0.57.0,
  and its plugin ID changes from `com.github.ben-manes.versions` to
  `io.github.ben-manes.versions`. `make versions` behaves the same.
- **Build cleanup.** The unused `Tasks` and `Shadow` constant objects and an
  unused `JvmTarget` import are gone from `build.gradle.kts`.
- **`CLAUDE.md` trimmed to 55 lines.** Everything removed was content a
  contributor or agent can reconstruct by reading the repo — the enumerated
  `make` target list, the JVM-toolchain clause, the hand-maintained toolchain
  version list, a restated Kotest convention, the kotlinter/detekt wiring
  description, and the `ci.yml` walkthrough. The gotchas, the release
  checklist, the `Content.kt` registration rules, and the detekt baseline
  caveat all survive intact.

### Upgrade notes

- If you maintain a fork with its own `build.gradle.kts`, the Versions plugin
  ID must change to `io.github.ben-manes.versions` when you move to 0.57.0;
  the old ID no longer resolves.
- No action is needed for the dependency bumps — 3.3.1 and 3.2.2 are drop-in
  patch releases.
- Building still requires **JDK 25**, and detekt is still on a `2.0.0-alpha`
  line.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.4.10           |
| Ktor             | 3.5.1            |
| readingbat-core  | 3.3.1            |
| Kotest           | 6.2.3            |
| core-utils       | 3.2.2            |
| kotlin-logging   | 8.0.4            |
| Gradle           | 9.6.1            |
| kotlinter        | 5.6.0            |
| detekt           | 2.0.0-alpha.5    |
| Versions plugin  | 0.57.0           |
| JVM toolchain    | 25               |

## 1.1.0 — 2026-07-26

This is a tooling, dependency, and cleanup release. No challenge content has changed.

### Highlights

- **Dependencies refreshed across the board.** The JVM toolchain moves to 25,
  the Gradle wrapper to 9.6.1, and `readingbat-core`/`readingbat-kotest`,
  Kotlin, Kotest, Ktor, kotlinter, detekt, and `core-utils` all step forward
  (see the table below).
- **Continuous integration.** A GitHub Actions workflow runs `lintKotlin`,
  `detekt`, and `test` on every push to `master` and every pull request. Steps
  run even after an earlier one fails, so a single run reports every problem;
  stale runs on the same ref are cancelled, and Gradle reports are uploaded as
  an artifact when the job fails.
- **`build.gradle.kts` refactored into `configure*` functions.** Each concern
  (Kotlin, detekt, kotlinter, ktor, shadow, test, versions) is now its own small
  extension function, making the build easier to scan and extend.
- **Unused-return-value checking.** Production Kotlin compiles with
  `-Xreturn-value-checker=check`. Test sources are exempt, since Kotest's
  assertion DSL returns its receiver and would otherwise flag every assertion.
- **Smarter dependency-update filtering.** `make versions` now ignores
  pre-release candidates for dependencies on a stable version, while still
  surfacing newer pre-releases for deps intentionally tracking a pre-release
  line (e.g. detekt's alpha).
- **Static analysis is wired in.** `make lint` runs both `kotlinter` and
  `detekt` (now scanning main *and* test sources); `make format` applies
  kotlinter's formatter.
- **Self-documenting Makefile.** Every target carries a `## description`
  annotation and `make help` prints a colorized listing. `upgrade-wrapper` now
  runs the wrapper task twice, per Gradle's documented two-step upgrade.
- **Package rename.** Java challenges moved from `group1` to `jgroup`; Kotlin
  challenges moved from `kgroup1` to `kgroup`. The directory layout, package
  declarations, and `Content.kt` `packageName` values all agree.
- **Heroku-specific cruft removed.** The `heroku`/`logs` `make` targets and the
  `system.properties` JDK pin are gone (`Procfile` and the `stage` task remain).
- **Documentation set added.** `CHANGELOG.md`, `RELEASE_NOTES.md`, and
  `llms.txt` join the refreshed `README.md` and `CLAUDE.md`.

### Upgrade notes

- Building now requires **JDK 25**.
- The detekt plugin is still on a `2.0.0-alpha` line. If CI behavior drifts,
  pin a stable release and update `gradle/libs.versions.toml` accordingly.
- The detekt baseline is no longer referenced by the build. `make detekt-baseline`
  still regenerates `detekt-baseline.xml`, but you must re-add
  `baseline = file("detekt-baseline.xml")` to `configureDetekt()` for it to be used.
- If you maintain a fork that referenced `group1` or `kgroup1` directly, update
  your `Content.kt` and any tests before pulling.
- The `versioncheck` Make target is now `versions`, and the `gradle`
  version-catalog key is now `gradle-wrapper`. Update any scripts that referenced
  the old names.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.4.10           |
| Ktor             | 3.5.1            |
| readingbat-core  | 3.3.0            |
| Kotest           | 6.2.3            |
| core-utils       | 3.2.1            |
| kotlin-logging   | 8.0.4            |
| Gradle           | 9.6.1            |
| kotlinter        | 5.6.0            |
| detekt           | 2.0.0-alpha.5    |
| JVM toolchain    | 25               |
