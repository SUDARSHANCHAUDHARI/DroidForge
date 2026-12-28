# Changelog

All notable changes to DroidForge will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.8] — 2026-12-28

### Fixed
- `/droidforge:new-app` and `setup-agent` use Android Gradle Plugin 8.9.1, the lowest version that
  supports SDK 36. They used 8.9.0 (#45)
- `gradle-agent` uses the same versions as `/droidforge:new-app`, and the Gradle compatibility tables
  go up to AGP 8.13 (#45)
- `DOCUMENTATION.md` covers `/droidforge:portfolio-audit` and `/droidforge:ship`, and shows target
  SDK 36 (#45)
- The README states the privacy facts directly instead of linking to a page that does not exist (#45)

## [1.0.1] to [1.0.7] — 2026-11-20 to 2026-12-28

### Removed
- The pre-release hook, the audit script and its tests, so the plugin ships no executable code, as
  the Claude plugin directory requires. Nothing is checked automatically before a build any more:
  `/droidforge:release-checklist` (also run by `/droidforge:ship`) now makes the hook's checks, and
  Claude makes the `/droidforge:portfolio-audit` checks itself by reading the files

### Added
- Plugin icon for the Claude plugin directory
- `/droidforge:portfolio-audit` — read-only audit of every Android app under a folder: versionName
  and versionCode (including the `config/version.properties` convention), min/target/compile SDK
  (including version-catalog references), AGP and Kotlin, release signing, R8, signing files tracked
  by git, a password written in the build file, branch and uncommitted changes. `--min-target N`
  flags apps below a target SDK floor; none is assumed
- `/droidforge:ship` — pre-flight audit, version bump, release checklist and `bundleRelease` in one
  flow with a stop for the user's go at each step; never commits, tags, pushes or uploads

### Changed
- `/droidforge:version-bump` also handles a version kept in a properties file loaded with
  `rootProject.file(...)` (for example `config/version.properties` with `VERSION_CODE` and
  `VERSION_MAJOR/MINOR/PATCH`): it edits that file and leaves the build file alone
- `/droidforge:keystore` and `/droidforge:new-app` give you the `keytool` command to run in your own
  terminal, where you type the password. The keystore password variable is no longer used (#36)
- Commands pre-approve only `Read`: Claude Code asks before shell commands and file writes, unless
  your own settings allow them (#36)

### Fixed
- `plugin.json` has a `version` again, and it matches the GitHub release. Installed copies update when
  that number goes up, so every release must raise it (#43)
- Claude plugin directory findings: skills and agents use only supported frontmatter keys, with the
  trigger wording moved into `description`; `privacy_policy` is out of both manifests

## [1.0.0] — 2026-04-06

### Added
- `/droidforge:setup` — one-time per-project setup, saves conventions to `.claude-plugin-config.json`
- `/droidforge:new-app` — scaffold a complete Android app (build.gradle.kts, libs.versions.toml, AndroidManifest.xml, MainActivity.kt, .gitignore)
- `/droidforge:keystore` — generate a keystore with consistent conventions; shows keytool command and waits for explicit confirmation before running
- `/droidforge:signing-config` — generate signing config block for build.gradle.kts using local.properties
- `/droidforge:version-bump` — bump versionCode (+1 always) and versionName (patch / minor / major semver)
- `/droidforge:gradle-update` — update libs.versions.toml with AGP ↔ Gradle ↔ Kotlin ↔ Compose compatibility checks
- `/droidforge:release-checklist` — interactive section-by-section pre-submission checklist for Google Play
- `setup-agent` — autonomous Android project scaffolding agent
- `gradle-agent` — Gradle/version catalog expert agent with compatibility rules
- `release-agent` — version bump, changelog generation, and git tagging agent
- `keystore-conventions` skill — RSA 2048, 10000-day validity, consistent alias/password conventions
- `package-naming` skill — package name format rules, privacy policy URL pattern, repo naming
- `gradle-best-practices` skill — Kotlin DSL, version catalog, Kotlin 2.0+ Compose setup, ProGuard
- `multi-app-structure` skill — managing a large Android app portfolio as a solo developer
- `release-workflow` skill — end-to-end release workflow from pre-release to staged rollout
- `pre-build-check` hook — warns before release builds if signing config or keystore is missing
- `post-version-bump` hook — reminds about changelog and git tag after version change
- MIT License
