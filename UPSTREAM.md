# Upstream imports

## 2026-12-02

- **Path:** `.github`
- **Upstream:** `https://github.com/OpenEMS/openems`, branch `develop`
- **Upstream commit:** `6352527cd770d063fb6dee335a75ac82d47e1dc1`
- **Taken:** Replaced the local `.github` directory with the upstream snapshot.
- **Kept:** No customized `.github` files were kept from the previous snapshot.
- **Merged:** None.
- **Removed:** The previous `.github/profile/README.md`, because it was not present in the upstream `.github` directory.
- **Notes:** The upstream workflows include build, Docker publishing, documentation deployment, release creation, and stale issue/PR automation. `build.yml` uses `CODECOV_TOKEN`; `docker.yml` uses Docker Hub credentials and `GITHUB_TOKEN`; `docs.yml` uses `DOCS` and publishes to `OpenEMS/openems.io`; `release.yml` creates draft releases; `stale.yml` uses `GITHUB_TOKEN`.
