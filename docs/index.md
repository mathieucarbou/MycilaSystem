# MycilaSystem

[![Latest Release](https://img.shields.io/github/release/mathieucarbou/MycilaSystem.svg)](https://GitHub.com/mathieucarbou/MycilaSystem/releases/)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/mathieucarbou/library/MycilaSystem.svg)](https://registry.platformio.org/libraries/mathieucarbou/MycilaSystem)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.1-4baaaa.svg)](code_of_conduct.md)

[![Build](https://github.com/mathieucarbou/MycilaSystem/actions/workflows/ci.yml/badge.svg)](https://github.com/mathieucarbou/MycilaSystem/actions/workflows/ci.yml)
[![GitHub latest commit](https://badgen.net/github/last-commit/mathieucarbou/MycilaSystem)](https://GitHub.com/mathieucarbou/MycilaSystem/commit/)

Arduino / ESP32 library for system-related tasks

## Releasing

Run the **Bump version** workflow with a `major.minor.patch` version to open a pull request against the default branch. The script can also be run locally as `python3 .github/scripts/update-version.py 1.2.3`; it updates the library descriptors, version macros, and current-version references in the README and documentation.

The workflow requires Actions to be allowed to create pull requests in the repository settings. Pull requests created with `GITHUB_TOKEN` do not trigger other workflows; optionally configure a `VERSION_BUMP_TOKEN` repository secret with a token that can write contents and pull requests to run the usual checks.

After merging the bump, create and push a tag for that commit. Run **Publish to PlatformIO** with the tag name (or `latest` for the most recently created tag). Configure the `PLATFORMIO_AUTH_TOKEN` repository secret before publishing.
