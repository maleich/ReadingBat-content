# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.0] - 2026-12-31

Security release: `readingbat-core` moves two minor versions to 3.10.0, which
fixes a script injection in the class summary page. The build no longer
declares `core-utils`, which `readingbat-core` brings in itself. No challenge
content changed.

### Changed
- Bumped `readingbat-core`/`readingbat-kotest` 3.8.0 → 3.10.0. 3.9.0 can keep
  evaluated content in the database, and 3.10.0 is a security release. The
  upgrade steps for a deployment that uses the database are in
  [RELEASE_NOTES.md](RELEASE_NOTES.md).

### Removed
- The direct `core-utils` dependency and its version catalog entries.
  `readingbat-core` exports `core-utils` as an API dependency, so the classes
  `Content.kt` imports from it still resolve, now always at the version
  `readingbat-core` was built with (6.2.0 for 3.10.0).

### Fixed
- Log timestamps showed the wrong year around New Year: December 31, 2026 was
  logged as 2027-12-31. `logback.xml` and `logback-test.xml` used `YYYY`, the
  week-based year, and now use `yyyy`.

### Security
- A crafted link to a class summary could run script in the account of the
  teacher who opened it. `readingbat-core` 1.3.0 through 3.9.0 is affected;
  3.10.0 fixes it and moves three libraries past known vulnerabilities.

## [1.5.0] - 2026-12-20

Dependency release: `readingbat-core` moves to 3.8.0, which carries a
prometheus-proxy security fix, and `core-utils` moves to 6.1.0 with it.
kotlinter takes a major bump to 6.0.0 and the Gradle wrapper moves to 9.9.4.
It also carries the test-stderr fix merged since 1.4.0. No challenge content
changed.

### Changed
- Bumped `readingbat-core`/`readingbat-kotest` 3.7.0 → 3.8.0, whose
  prometheus-proxy 4.11.0 is a security release, and `core-utils` 5.5.0 →
  6.1.0, the common-utils version readingbat-core 3.8.0 is built on: 6.x isn't
  binary compatible with 5.x, so the two move together. Kotest 6.2.7 → 6.3.0
  and Ktor 3.6.2 → 3.6.3 match what readingbat-core 3.8.0 brings.
- Bumped kotlinter 5.7.0 → 6.0.0, which runs ktlint 2.0.0, and detekt to
  2.0.0-alpha.8. The sources lint clean under both with no changes.
- Upgraded the Gradle wrapper to 9.9.4 (`gradle-wrapper.properties` and the
  `gradle-wrapper` entry in the version catalog that `make upgrade-wrapper`
  reads; `gradle-wrapper.jar` is unchanged from 9.9.3).

### Fixed
- Test stderr now shows in the console. `testLogging` listed `STANDARD_ERROR`
  and then set `showStandardStreams = false`, which removes both stream
  events, so anything a test wrote to stderr reached only the JUnit XML
  report.

## [1.4.0] - 2026-12-02

Dependency release: `readingbat-core` moves two minor versions to 3.7.0,
Kotlin to 2.5.0, and the Gradle wrapper to 9.9.3. It also carries the
`make uberjar` and main-class fixes merged since 1.3.0. No challenge content
changed.

### Changed
- Bumped `readingbat-core`/`readingbat-kotest` to 3.7.0, `core-utils` to
  5.5.0, Kotlin to 2.5.0, Ktor to 3.6.2, Kotest to 6.2.7, and
  `kotlin-logging` to 8.0.7.
- Bumped detekt to 2.0.0-alpha.7 and the Gradle Versions plugin to 0.67.0.
- Upgraded the Gradle wrapper to 9.9.3 (`gradle-wrapper.jar`,
  `gradle-wrapper.properties`, and the `gradle-wrapper` entry in the version
  catalog that `make upgrade-wrapper` reads).

### Fixed
- `make uberjar`, and so `make uber`, ran `./gradlew uberjar`, a task the build
  does not define, and failed. They now run the Ktor plugin's `buildFatJar`,
  which writes `build/libs/server.jar`.
- The application's main class was set to `ContentServerKt`, a class the build
  never produces: `ContentServer.kt` declares `object ContentServer`. Both
  `make run` and the uberjar (`make uber`, and the `Procfile`'s
  `java -jar build/libs/server.jar`) failed at startup with
  `ClassNotFoundException: ContentServerKt`. `mainClass` is now
  `ContentServer`.

## [1.3.0] - 2026-10-13

Dependency and tooling release: a `readingbat-core` minor bump, a Gradle
wrapper upgrade, the Gradle configuration cache turned on, a quieter
`make versions`, and newer GitHub Actions in CI, now watched by Dependabot.
No challenge content changed.

### Added
- `make versions-all`, which prints the Gradle Versions plugin's full plain
  report (`--output-formatter=plain`), up-to-date dependencies included.
- `.github/dependabot.yml`: a weekly Dependabot check of the GitHub Actions
  used by CI, grouped into one pull request with a `ci` commit prefix. Gradle
  dependencies stay with `make versions`.
- `org.gradle.jvmargs` in `gradle.properties`: a 4 GB heap for the Gradle and
  Kotlin daemons, a heap dump on out-of-memory, and UTF-8 file encoding.

### Changed
- Bumped `readingbat-core`/`readingbat-kotest` to 3.5.0, `core-utils` to
  5.1.1, and Kotlin to 2.4.21.
- Bumped the Gradle Versions plugin to 0.66.0.
- Upgraded the Gradle wrapper to 9.8.1 (`gradle-wrapper.jar`,
  `gradle-wrapper.properties`, the regenerated `gradlew.bat`, and the
  `gradle-wrapper` entry in the version catalog that `make upgrade-wrapper`
  reads).
- Turned on the Gradle configuration cache
  (`org.gradle.configuration-cache=true`). `dependencyUpdates` stays marked
  incompatible in `configureVersions()`, and the `make versions` targets pass
  `--no-configuration-cache`.
- `make versions` now lists only the dependencies with newer versions, any
  that could not be checked, and a Gradle update if one exists, or prints
  "All dependencies are up to date". The new `outputFormatter` in
  `configureVersions()` does this; the pre-release filtering is unchanged.
- Bumped the GitHub Actions used by CI: `actions/checkout` v4 → v7,
  `actions/setup-java` v4 → v6, `gradle/actions/setup-gradle` v4 → v6, and
  `actions/upload-artifact` v4 → v7.

### Fixed
- `make help` no longer describes `make versions` as the default target; a
  bare `make` prints `help`.

## [1.2.0] - 2026-09-21

Dependency and tooling release: a Ktor minor bump, a `readingbat-core` minor
bump, a Gradle wrapper upgrade, and repository-wide line-ending normalization.
No challenge content changed.

### Added
- `.gitattributes`, normalizing all text files to LF in the repository while
  keeping `*.bat` as CRLF and `gradlew` as LF in the working tree. JARs and
  PNGs are marked binary so they are never diffed or normalized, and `gradlew`,
  `gradlew.bat`, and `gradle/wrapper/*` are marked `linguist-vendored` so
  GitHub's language statistics reflect challenge content rather than the
  vendored wrapper.

### Changed
- Bumped `readingbat-core`/`readingbat-kotest` to 3.4.0 and Ktor to 3.6.0.
- Bumped Kotest to 6.2.5, kotlinter to 5.7.0, detekt to 2.0.0-alpha.6, and the
  Gradle Versions plugin to 0.64.0.
- Upgraded the Gradle wrapper to 9.7.1 (`gradle-wrapper.jar`,
  `gradle-wrapper.properties`, and the `gradle-wrapper` entry in the version
  catalog that `make upgrade-wrapper` reads).

### Fixed
- Backfilled the `1.0.0` changelog entry with its actual release date
  (2026-04-30) and a one-line description, replacing the placeholder
  "Initial template" heading.

## [1.1.1] - 2026-08-01

Patch release: dependency refresh, a small build cleanup, and documentation
trimming. No challenge content changed.

### Changed
- Bumped `readingbat-core`/`readingbat-kotest` to 3.3.1 and `core-utils` to
  3.2.2.
- Bumped the Gradle Versions plugin to 0.57.0 and migrated its plugin ID from
  `com.github.ben-manes.versions` to `io.github.ben-manes.versions`, following
  the plugin's relocation.
- Trimmed `CLAUDE.md` from 73 to 55 lines, removing guidance that a contributor
  or agent can derive from the repository itself: the enumerated `make` target
  list (the `Makefile` is self-documenting via `## ` annotations), the
  JVM-toolchain clause, the hand-maintained toolchain version list, the
  restated Kotest testing convention, the kotlinter/detekt wiring description,
  and the `ci.yml` walkthrough. Gotchas, the release checklist, the
  `Content.kt` registration rules, and the detekt baseline caveat are unchanged.

### Removed
- Unused `Tasks` and `Shadow` constant objects and the unused `JvmTarget`
  import from `build.gradle.kts`.

### Fixed
- `CLAUDE.md` no longer restates the project version or the dependency version
  set. Both had already drifted from `gradle.properties` and
  `gradle/libs.versions.toml`, which is why they were removed rather than
  corrected.

## [1.1.0] - 2026-07-26

Tooling, dependency, and documentation release. No challenge content changed.

### Added
- Kotlinter (`org.jmailen.kotlinter` 5.6.0) and detekt (`dev.detekt` 2.0.0-alpha.5)
  Gradle plugins with explicit configuration
  (`buildUponDefaultConfig`, `parallel`, reporters); detekt now scans both
  `src/main/kotlin` and `src/test/kotlin`.
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) that runs `lintKotlin`,
  `detekt`, and `test` on pushes to `master` and on every pull request. Each step
  is guarded with `if: success() || failure()` so one run reports every failure,
  stale runs on the same ref are cancelled via a concurrency group, and Gradle
  reports are uploaded as an artifact on failure.
- Kotlin's unused-return-value checker (`-Xreturn-value-checker=check`) on the
  production `compileKotlin` task only (test sources are exempt because Kotest's
  assertion DSL returns its receiver).
- Ktor fat-jar configuration (`archiveFileName = "server.jar"`) and a `stage`
  task that clean-builds the project for deployment.
- Pre-release-aware `rejectVersionIf` for the dependency-updates task, so
  `make versions` ignores alpha/beta/RC/milestone/snapshot candidates for
  dependencies currently on a stable version while still surfacing newer
  pre-releases for deps already on a pre-release line.
- Self-documenting `make help` target driven by awk parsing of `## ` annotations,
  with a usage header and a broadened target-name regex.
- Make targets: `lint`, `format`, `detekt`, `detekt-baseline`, plus a
  `_require-gradle-version` guard for `upgrade-wrapper`.
- `.editorconfig` at the repository root.
- Project documentation set: `CHANGELOG.md`, `RELEASE_NOTES.md`, and `llms.txt`.

### Changed
- Renamed challenge packages: `group1` → `jgroup` (Java) and `kgroup1` → `kgroup`
  (Kotlin). `Content.kt`, `README.md`, and `CLAUDE.md` updated accordingly.
- `Content.kt` restructured to use qualified `ReturnType.*` references and
  one-line `challenge { }` declarations for readability.
- Refactored `build.gradle.kts` into focused `configure*` extension functions
  (Kotlin, detekt, kotlinter, ktor, shadow, test, versions).
- Bumped the JVM toolchain to 25, the Gradle wrapper to 9.6.1,
  `readingbat-core`/`readingbat-kotest` to 3.3.0, Kotlin to 2.4.10, Kotest to
  6.2.3, Ktor to 3.5.1, kotlin-logging to 8.0.4, and `core-utils` to 3.2.1.
- `make upgrade-wrapper` now invokes the wrapper task twice, following Gradle's
  documented two-step upgrade (the first pass rewrites
  `gradle-wrapper.properties`, the second regenerates the wrapper itself).
- Renamed the `gradle` version-catalog key to `gradle-wrapper` and switched the
  Makefile's version extraction from `awk` to `sed`.
- Renamed the `versioncheck` Make target to `versions`, which now passes
  `--no-configuration-cache --no-parallel` to `dependencyUpdates`; the default
  Make target is `help`.
- `ContentTests` updated for the suspending answer API
  (`runBlocking { … correctAnswers()[it.index] }`).
- Relaxed the shadow uberjar duplicate-handling strategy to `WARN`.
- Test logging now also surfaces `STANDARD_ERROR` events.

### Removed
- Heroku-only `make` targets (`heroku`, `logs`) and the `system.properties`
  JDK pin.
- detekt baseline wiring — `detekt-baseline.xml` is no longer referenced by the
  build (`make detekt-baseline` can still regenerate it on demand).

### Fixed
- Trimmed trailing whitespace in `README.md`.

## [1.0.0] - 2026-04-30

Initial content repository.

- Forked from the [ReadingBat template](https://github.com/readingbat/readingbat-template).
- Wires Python, Java, and Kotlin challenge sources into the ReadingBat DSL.
