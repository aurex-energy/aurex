# Aurex

Aurex is an OpenEMS-based energy management software project maintained by Aurex Energy.

## Repository contents

This repository currently contains GitHub configuration and contributor resources for Aurex, including:

- GitHub Actions workflows and Dependabot configuration.
- Issue templates, contribution guidance, and community-health files.
- Repository-specific skills for code review, Java testing and formatting, and UI testing.

## Current state

Build, release, Docker publishing, and documentation workflows remain manual-only until the UI, bundle, and `.bndrun` build inputs are imported. Dependabot updates GitHub Actions and Maven dependencies under `/cnf`; npm and pip updates remain gated until `ui/` and `tools/integration_tests/` exist.
