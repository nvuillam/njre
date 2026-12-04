# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] (beta, main branch content)

## [v4.0.0] - 2026-12-04

- **BREAKING**: Require Node.js >= 22 (needed by `tar` v8)
- Upgrade `tar` to v8
- CI: run tests on Node.js 22/24/26
- Upgrade dependencies

## [v3.0.1] - 2026-10-31

- Upgrade dependencies
- Replace megalinter skills by megalinter plugin

## [v3.0.0] - 2026-08-09

- **BREAKING**: Require Node.js >= 18 (`engines` was previously `>=8`)
- **BREAKING**: Debug logs are now enabled with `NODE_DEBUG=njre` (built-in `util.debuglog`) instead of `DEBUG=njre`
- Add proxy support through the standard `HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` environment variables, including Basic auth credentials in the proxy URL (#30)
- Reduce direct dependencies from 5 to 2 (`tar` and `yauzl` only): replace `node-fetch` with the Node.js built-in `https` module, drop the unused `command-exists-promise`, and replace `debug` with `util.debuglog`
- Modernize `lib/install.js` (async/await, `fs/promises`, stream pipelines); downloads now use a socket-inactivity timeout instead of a total-time limit, retry up to 3 times on transient network errors (connection resets, HTTP 5xx), and hash the archive with constant memory
- Remove the generated DOCS.md: the API is documented in README.md, development info in CLAUDE.md
- Fix: the Java 8 → 11 fallback (Java 8 is not published for macOS) is now based on the **target** OS (`options.os`) instead of the host platform, so installing a Linux or Windows JRE 8 from a Mac no longer silently installs Java 11
- Fix: ZIP extraction now waits for each file to be fully written and closed on disk before moving to the next entry, instead of only waiting for the read stream to end (installs could end up with empty or truncated files, mostly on Windows)
- Extend the test suite: cross-OS/arch/version install matrix with real assertions, error cases, and proxy tests against a local authenticated CONNECT proxy
- CI: run tests on a matrix of OS × Node.js versions (18/20/22/24)
- Dev dependencies reduced to `prettier` only: tests now run on the Node.js built-in `node:test` runner (replacing mocha + nyc, coverage via `--experimental-test-coverage`), and the inactive husky/lint-staged configuration is removed. This empties the whole transitive dev tree (9 packages audited, 0 vulnerabilities) and makes every `resolutions` security pin unnecessary - the field is removed

## [v2.0.0] - 2026-06-29

- **BREAKING**: Change default download URL to the Adoptium API (`https://api.adoptium.net`), replacing the previous default endpoint. Existing integrations relying on the former default URL must update their configuration accordingly.
- Upgrade dependencies

## [v1.5.5] - 2026-06-29

- Upgrade dependencies
- Add Agent skills

## [v1.5.4] - 2026-03-29

- Upgrade dependencies

## [v1.5.3] - 2026-02-28

- Upgrade dependencies

## [v1.5.2] - 2026-01-22

- Upgrade dependencies
- Fix workflow to use npm Trusted publishers to release (OIDC) - needs npm publish instead of yarn publish, not yarn publish with NODE_AUTH_TOKEN

## [v1.5.1] - 2026-01-21

- Upgrade dependencies
- Use npm Trusted publishers to release (OIDC)

## [v1.5.0] - 2025-12-03

- CI: Upgrade MegaLinter to v9
- Upgrade dependencies

## [v1.4.2] - 2025-02-23

- Remove fallback for release workflow
- Upgrade dependencies

## [v1.4.1] - 2025-02-09

- fix: Add `installPath` parameter type annotation.

## [v1.4.0] - 2024-08-30

- Allow to force an installation path for java using option `installPath`

## [v1.3.0] - 2024-08-20

- Add [github-dependents-info](https://github.com/nvuillam/github-dependents-info)
- Upgrade npm dependencies

## [v1.2.2] - 2024-07-16

- Upgrade npm dependencies

## [v1.2.1] - 2024-05-08

- Fix bug always installing Java 11 on Mac
- Block combination Java 8 + Darwin (Mac)

## [v1.2.0] - 2024-05-08

- Fix issue with Mac with default values
- Add debug trace "njre"
- Upgrade all npm dependencies

## [v1.1.0] - 2023-11-26

- Handle compatibility with Mac M1
- Provide more information when unable to install java
- Add more test cases on more platforms
- Create CHANGELOG.md

## [v1.0.0] - 2023-11-26

- migrate to adoptopenjdk API v3 by @mheiges in <https://github.com/nvuillam/njre/pull/35>
- Configure Renovate by @renovate in <https://github.com/nvuillam/njre/pull/34>
- Update all non-major dependencies by @renovate in <https://github.com/nvuillam/njre/pull/36>
- Update actions/upload-artifact action to v3 by @renovate in <https://github.com/nvuillam/njre/pull/40>
- Update actions/checkout action to v4 by @renovate in <https://github.com/nvuillam/njre/pull/37>
- Update actions/setup-node action to v3 by @renovate in <https://github.com/nvuillam/njre/pull/39>
- Update dependency eslint to v8 by @renovate in <https://github.com/nvuillam/njre/pull/41>
- Update dependency husky to v8 by @renovate in <https://github.com/nvuillam/njre/pull/42>
- yarn upgrade by @nvuillam in <https://github.com/nvuillam/njre/pull/43>

## [v0.30.0] - The past

There was not a CHANGELOG.md at this time