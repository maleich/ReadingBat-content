# Release Notes

## 1.6.0 — 2026-12-31

A security release. `readingbat-core` moves from 3.8.0 to 3.10.0, which stops a
crafted link from running script in a teacher's account. **Upgrade if teachers
sign in to your site.** No challenge content has changed, and nothing about
authoring or registering challenges is different.

### Highlights

- **Security fix.** In `readingbat-core` 1.3.0 through 3.9.0, a crafted link to
  a class summary could run script in the account of the teacher who opened it.
  3.10.0 fixes that, and moves three libraries past known vulnerabilities.
- **Framework bump.** `readingbat-core`/`readingbat-kotest` move two minor
  releases, which is why this is 1.6.0 rather than a patch. With the database
  and content caching on, 3.9.0 serves stored content at once after a restart
  and picks up a push to the content repo without one, and 3.10.0 keeps a
  challenge's last working version when a push breaks it. `ContentTests` passes
  unchanged, and the fat jar, started the way the `Procfile` starts it, serves
  the site.
- **`core-utils` is no longer declared here.** `readingbat-core` exports it, so
  `Content.kt` still compiles, and its version can no longer drift from the one
  `readingbat-core` was built with. 3.10.0 brings 6.2.0.
- **Log dates are right around New Year.** The logback patterns used the
  week-based year, so the last days of December could be logged under the next
  year. A fork with its own `logback.xml` should change `YYYY` to `yyyy`.

### Upgrade notes

- Nothing in the DSL or the content layout changed; existing `Content.kt`
  declarations and challenge files work as-is.
- A fork that declares `core-utils` can delete the dependency and its version
  catalog entries.
- Descriptions that contain HTML with Tailwind classes may look different: the
  3.10.0 stylesheet has only the classes that ReadingBat's own pages use. This
  repo's descriptions have none.
- This repo's `application.conf` has `production`, `dbmsEnabled`, and
  `contentCachingEnabled` all `false`, so the steps below don't apply to it as
  shipped. A deployment that turned any of them on should check them:
  - **Database migration (3.9.0).** Before deploying, run `make dbmigrate` from
    a [readingbat-core](https://github.com/readingbat/readingbat-core) checkout,
    as the role the server signs in with, to add the `content_snapshots` table.
    Without it the server still starts, but builds its content each time. The
    [3.9.0 notes](https://github.com/readingbat/readingbat-core/releases/tag/3.9.0)
    cover a database that has no Flyway history. 3.10.0 adds no migration.
  - **Content updates (3.9.0).** With `dbmsEnabled` and `contentCachingEnabled`
    on, a push to the content repo goes live within minutes, not at the next
    restart. Set `CONTENT_CHECK_INTERVAL_MINS=0` to check only at startup, and
    set `GITHUB_OAUTH`, since GitHub allows only 60 calls an hour without a
    token.
  - **Memory (3.9.0).** A production server evaluates every challenge in the
    background: on every start without stored content, and on the first start of
    each new `readingbat-core` version with it.
- Building still requires **JDK 25**, and detekt is still on a `2.0.0-alpha`
  line.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.5.0            |
| Ktor             | 3.6.3            |
| readingbat-core  | 3.10.0           |
| Kotest           | 6.3.0            |
| kotlin-logging   | 8.0.7            |
| Gradle           | 9.9.4            |
| kotlinter        | 6.0.0            |
| detekt           | 2.0.0-alpha.8    |

## 1.5.0 — 2026-12-20

A dependency release, prompted by a security fix. `readingbat-core` moves from
3.7.0 to 3.8.0, `core-utils` from 5.5.0 to 6.1.0, kotlinter to 6.0.0, and the
Gradle wrapper to 9.9.4. No challenge content has changed, and nothing about
authoring or registering challenges is different.

### Highlights

- **Security fix.** `readingbat-core`/`readingbat-kotest` move to 3.8.0,
  whose prometheus-proxy 4.11.0 is a security release. It is a minor release,
  which is why this is 1.5.0 rather than a patch. `ContentTests` passes
  unchanged, and the fat jar, started the way the `Procfile` starts it,
  serves the site.
- **`core-utils` 6.1.0.** readingbat-core 3.8.0 is built on common-utils 6.x,
  which isn't binary compatible with 5.x, so `core-utils` has to move with it.
  Kotest 6.3.0 and Ktor 3.6.3 also match what readingbat-core 3.8.0 brings.
- **kotlinter 6.0.0.** A major bump that moves linting to ktlint 2.0.0. The
  existing sources pass `make lint` under it without changes. detekt moves to
  2.0.0-alpha.8.
- **Test stderr in the console.** Anything a test writes to stderr now shows
  in the Gradle output. Before, `showStandardStreams = false` silently dropped
  the `STANDARD_ERROR` event the build asked for, and stderr reached only the
  JUnit XML report.
- **Gradle wrapper 9.9.4.** `gradle-wrapper.properties` and the
  `gradle-wrapper` catalog entry move together; the wrapper JAR is the same as
  9.9.3's.

### Upgrade notes

- Nothing in the DSL or the content layout changed; existing `Content.kt`
  declarations and challenge files work as-is. The `core-utils` classes
  `Content.kt` imports (`FileSystemSource`, `GitHubRepo`, `OwnerType`) still
  compile unchanged across the 5.x → 6.x jump.
- A fork that pins `core-utils` separately must move it to 6.x together with
  `readingbat-core` 3.8.0. Mixing `core-utils` 5.x with readingbat-core 3.8.0
  can fail at runtime, because 6.x isn't binary compatible with 5.x.
- A fork with its own Kotlin code may see new findings from ktlint 2.0.0;
  `make format` fixes the ones it can.
- Building still requires **JDK 25**, and detekt is still on a `2.0.0-alpha`
  line.

### Versions

| Component        | Version          |
| ---------------- | ---------------- |
| Kotlin           | 2.5.0            |
| Ktor             | 3.6.3            |
| readingbat-core  | 3.8.0            |
| Kotest           | 6.3.0            |
| core-utils       | 6.1.0            |
| kotlin-logging   | 8.0.7            |
| Gradle           | 9.9.4            |
| kotlinter        | 6.0.0            |
| detekt           | 2.0.0-alpha.8    |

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
