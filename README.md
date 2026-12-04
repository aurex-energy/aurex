# Aurex

**An OpenEMS-based energy management system**

This repository is the Aurex product workspace. It tracks product-specific
configuration alongside an incremental import of the upstream build foundation.

## Repository status

This checkout currently contains the Gradle wrapper and build logic, the `cnf/`
workspace configuration, and GitHub project configuration. Core Edge and
Backend bundles, application `.bndrun` files, the UI, and integration tests
have not yet been imported.

The Gradle wrapper is available, but full Gradle project tasks cannot run until
the referenced application and bundle projects are present. Build, release,
Docker, and documentation workflows remain manual-only until their required
inputs are available.

## Upstream tracking

See [UPSTREAM.md](UPSTREAM.md) for the source and history of imported OpenEMS
files and Aurex-specific adaptations.

## Licenses

The upstream license texts are retained in [LICENSE-EPL-2.0](LICENSE-EPL-2.0)
and [LICENSE-AGPL-3.0](LICENSE-AGPL-3.0). Preserve the applicable license and
attribution notices when contributing.
