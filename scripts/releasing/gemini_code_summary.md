# Release Scripts - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`scripts/releasing` contains automation for the release process. It handles version bumping, changelog generation, and git tagging.

## Key Components
-   `prepare-github-release.js`: Logic to draft a GitHub release.
-   `version.js`: Logic to synchronise package versions in the monorepo.
