# Upstream imports

## 2026-12-03

- **Path:** `AGENTS.md`, Gradle wrapper/build files, and `cnf/`
- **Upstream:** `https://github.com/OpenEMS/openems`, branch `develop`
- **Upstream commit:** `6352527cd770d063fb6dee335a75ac82d47e1dc1`
- **Import commit:** `b142bb714` (`chore(import): take AGENTS.md, Gradle
  wrapper and cnf from upstream develop @ 6352527cd770d063fb6dee335a75ac82d47e1dc1`)
- **Taken:** `AGENTS.md`, `gradlew`, `gradlew.bat`, `gradle/`,
  `gradle.properties`, `gradle.lockfile`, `settings.gradle.kts`,
  `build.gradle.kts`, `cnf/`, `LICENSE-EPL-2.0`, and `LICENSE-AGPL-3.0`.
- **Excluded:** UI, application bundles, `tools/`, `.bndrun` files, and
  unrelated upstream repository content.
- **Notes:** This PR is the unmodified upstream import. Aurex-specific build,
  Dependabot, skills, and README adaptations will be handled separately after
  the import merges.

## 2026-12-02

- **Path:** `.github`
- **Upstream:** `https://github.com/OpenEMS/openems`, branch `develop`
- **Upstream commit:** `6352527cd770d063fb6dee335a75ac82d47e1dc1`
- **Taken:** Replaced the local `.github` directory with the upstream snapshot.
- **Kept at import:** No customized `.github` files were kept from the previous snapshot.
- **Merged:** None.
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
- `.github/workflows/build.yml` — gated to manual dispatch until required build scaffolding is imported.
- `.github/workflows/release.yml` — gated to manual dispatch and pinned the Checkstyle action to the SHA used by `build.yml`.
- `.github/workflows/docker.yml` — gated to manual dispatch; points Docker Hub and GHCR publishing at Aurex and uses Aurex image metadata.
- `.github/workflows/docs.yml` — gated to manual dispatch; points documentation deployment to `aurex-energy/docs` on `main`.
- `.github/workflows/stale.yml` — replaced upstream support and contribution links with Aurex destinations.
- `.github/dependabot.yml` — keeps GitHub Actions updates active and comments out Maven, npm, and pip until their directories are imported; original configuration is preserved.
- `.github/skills/oe-review/SKILL.md` — replaced FEMS branding, uses `origin/main` as the current comparison target, adds Bash commands, and notes missing `AGENTS.md` files.
- `.github/skills/oe-junit/SKILL.md` — adds a Next Pull prerequisite note and Bash equivalents while preserving PowerShell commands.
- `.github/skills/oe-java-format/SKILL.md` — notes that `cnf/formatter.properties` arrives at Next Pull.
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
destinations are ready. `stale.yml` remains active.
