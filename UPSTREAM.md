# Upstream imports

## 2026-12-03

- **Path:** `AGENTS.md`, Gradle wrapper/build files, and `cnf/`
- **Upstream:** `https://github.com/OpenEMS/openems`, branch `develop`
- **Upstream commit:** `6352527cd770d063fb6dee335a75ac82d47e1dc1`
- **Import commit:** `b142bb714` (`chore(import): take AGENTS.md, Gradle
  wrapper and cnf from upstream develop @ 6352527cd770d063fb6dee335a75ac82d47e1dc1`)
- **Merged:** PR #3 into `main` at `9301e9fd70b543e17428a8cde77a2f83a8795171`.
- **Taken:** `AGENTS.md`, `gradlew`, `gradlew.bat`, `gradle/`,
  `gradle.properties`, `gradle.lockfile`, `settings.gradle.kts`,
  `build.gradle.kts`, `cnf/`, `LICENSE-EPL-2.0`, and `LICENSE-AGPL-3.0`.
- **Excluded:** UI, application bundles, `tools/`, `.bndrun` files, and
  unrelated upstream repository content.
- **Notes:** This PR was the unmodified upstream import. Aurex-specific
  adaptations are recorded below and were made after it merged.

### Aurex adaptations after the Gradle import

- Added Aurex repository rules to `AGENTS.md` and changed the Gradle root name
  to `aurex-ems`.
- Re-enabled Maven Dependabot updates for `/cnf`; every active dependency group
  matches at least one dependency in `cnf/pom.xml`. npm and pip remain gated.
- Removed resolved Next Pull notes from the Java format and review skills.
  Updated the JUnit skill to note that the wrapper is available but bundle
  projects are still required; the UI-test skill remains gated on `ui/`.
- Updated the build workflow comment and README to reflect the imported
  wrapper, missing bundle and `.bndrun` inputs, and current automation.
- Kept build, release, Docker, and documentation workflows manual-only. The
  Gradle task listing fails because `:io.openems.backend.application` is
  included but its directory is not imported. Build, resolve, and Checkstyle
  remain unverified; no meaningful subset can be enabled yet.

## 2026-12-02

- **Path:** `.github`
- **Upstream:** `https://github.com/OpenEMS/openems`, branch `develop`
- **Upstream commit:** `6352527cd770d063fb6dee335a75ac82d47e1dc1`
- **Taken:** Replaced the local `.github` directory with the upstream snapshot.
- **Kept at import:** No customized `.github` files were kept from the previous snapshot.
- **Merged:** PR #1 into `main`.
- **Removed:** The previous `.github/profile/README.md`, because it was not present in the upstream `.github` directory.
- **Notes:** The upstream workflows include build, Docker publishing, documentation deployment, release creation, and stale issue/PR automation. `build.yml` uses `CODECOV_TOKEN`; `docker.yml` uses Docker Hub credentials and `GITHUB_TOKEN`; `docs.yml` uses `DOCS` and publishes to `OpenEMS/openems.io`; `release.yml` creates draft releases; `stale.yml` uses `GITHUB_TOKEN`.

### Aurex baseline customisations

The following changes were made after importing the snapshot. Keep this list
current when synchronising future upstream snapshots.

#### Customised

- `.github/CONTRIBUTING.md` — replaced upstream forum and documentation links with Aurex channels; retained the existing EPL-2.0 and AGPL-3.0 statements.
- `.github/CODE_OF_CONDUCT.md` — changed the enforcement contact to the monitored Aurex email address.
- `.github/ISSUE_TEMPLATE/config.yml` — replaced upstream contact links with the Aurex support channel.
- `.github/ISSUE_TEMPLATE/bug-report.yml` — directs general questions to Aurex support.
- `.github/ISSUE_TEMPLATE/feature-request.yml` — updated Aurex wording and support direction.
- `.github/workflows/build.yml` — remains manual-only until the missing UI,
  bundle projects, and `.bndrun` build inputs are imported.
- `.github/workflows/release.yml` — gated to manual dispatch and pinned the Checkstyle action to the SHA used by `build.yml`.
- `.github/workflows/docker.yml` — gated to manual dispatch; points Docker Hub and GHCR publishing at Aurex and uses Aurex image metadata.
- `.github/workflows/docs.yml` — gated to manual dispatch; points documentation deployment to `aurex-energy/docs` on `main`.
- `.github/workflows/stale.yml` — replaced upstream support and contribution links with Aurex destinations.
- `.github/dependabot.yml` — keeps GitHub Actions and Maven `/cnf` updates
  active; npm and pip remain gated until their directories are imported.
- `.github/skills/oe-review/SKILL.md` — replaced FEMS branding, uses
  `origin/main` as the current comparison target, adds Bash commands, and
  directs reviewers to the imported `AGENTS.md`.
- `.github/skills/oe-junit/SKILL.md` — adds a bundle-project prerequisite and
  Bash equivalents while preserving PowerShell commands.
- `.github/skills/oe-java-format/SKILL.md` — removed the satisfied
  `cnf/formatter.properties` Next Pull prerequisite.
- `.github/skills/oe-ui-test/SKILL.md` — notes that `ui/` and `ui/AGENTS.md` arrive at Next Pull.
- `README.md` — documents this repository's GitHub configuration and the gated workflow state.

#### Added (Aurex-only)

- `.github/PULL_REQUEST_TEMPLATE.md` — provides a repository-specific PR summary and checklist.
- `.github/CODEOWNERS` — assigns ownership to `@aurex-energy/maintainers`; confirm the team exists and has repository access before merging.
- `.github/SECURITY.md` — directs vulnerability reports to GitHub private vulnerability reporting.

#### Removed

- `.github/ISSUE_TEMPLATE/hacktober.yml` — removed the upstream Hacktoberfest template.

#### Gated

`build.yml`, `release.yml`, `docker.yml`, and `docs.yml` use `workflow_dispatch`
only. Re-enable them as their required build inputs and Aurex publishing
destinations are ready. Java build automation remains gated until the required
bundle and `.bndrun` inputs exist. `stale.yml` remains active.
