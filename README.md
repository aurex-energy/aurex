# Repository GitHub Configuration

This repository contains GitHub configuration and contributor resources for
Aurex is Aurex Energy's OpenEMS-based energy management software.

## Contents

- GitHub Actions workflows and Dependabot configuration.
- Issue templates, contribution guidance, and community-health files.
- Repository-specific skills for code review, Java testing and formatting, and
  UI testing.

## Current State

Build, release, Docker publishing, and documentation workflows remain
manual-only until the UI, bundle, and `.bndrun` build inputs are imported.
Dependabot updates GitHub Actions and Maven dependencies under `/cnf`; npm and
pip updates remain gated until `ui/` and `tools/integration_tests/` exist.
