# <img src="https://matterbridge.io/assets/matterbridge.svg" alt="Matterbridge Logo" width="64px" height="64px">&nbsp;&nbsp;&nbsp;Matterbridge service cli for linux

[![npm version](https://img.shields.io/npm/v/mb-service-linux.svg)](https://www.npmjs.com/package/mb-service-linux)
[![npm downloads](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/Luligu/b21088ab9c9f2b119b42c33f0fef218d/raw/npm-mb-service-linux.json)](https://www.npmjs.com/package/mb-service-linux)
![Node.js CI](https://github.com/Luligu/mb-service-linux/actions/workflows/build.yml/badge.svg)
![CodeQL](https://github.com/Luligu/mb-service-linux/actions/workflows/codeql.yml/badge.svg)
[![codecov](https://codecov.io/gh/Luligu/mb-service-linux/branch/main/graph/badge.svg)](https://codecov.io/gh/Luligu/mb-service-linux)
[![tested with Vitest](https://img.shields.io/badge/tested_with-Vitest-6E9F18.svg?logo=vitest&logoColor=white)](https://vitest.dev)
[![styled with Oxc](https://img.shields.io/badge/styled_with-Oxc-9BE4E0.svg?logo=oxc&logoColor=white)](https://oxc.rs/docs/guide/usage/formatter.html)
[![linted with Oxc](https://img.shields.io/badge/linted_with-Oxc-9BE4E0.svg?logo=oxc&logoColor=white)](https://oxc.rs/docs/guide/usage/linter.html)
[![TypeScript Native](https://img.shields.io/badge/TypeScript_Native-3178C6?logo=typescript&logoColor=white)](https://github.com/microsoft/typescript-go)
[![ESM](https://img.shields.io/badge/ESM-Node.js-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![ESM](https://img.shields.io/badge/ESM-Bun-000000?logo=bun&logoColor=white)](https://bun.com)
[![matterbridge.io](https://img.shields.io/badge/matterbridge.io-online-brightgreen)](https://matterbridge.io)

---

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

If you like this project and find it useful, please consider giving it a star on [GitHub](https://github.com/Luligu/mb-service-linux) and sponsoring it.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="120"></a>

## [2.0.11] - Dev branch

### Changed

- [package]: Bump `@types/bun` to v.1.5.0.
- [package]: Bump `oxfmt` to v.0.84.0.
- [package]: Bump `oxlint` to v.1.99.0.
- [package]: Bump `oxlint-tsgolint` to v.7.1.2000.
- [package]: Bump `typescript` to v.7.1.2.
- [agents]: Update `.agents/README.md` to v.1.0.8.
- [agents]: Update `.agents/rules/testing.instructions.md`, `.claude/rules/testing/testing.instructions.md` and `.github/instructions/testing/testing.instructions.md` to v.1.0.9.
- [agents]: Update `.claude/settings.json` to v.1.0.13.
- [codex]: Update `.codex/config.toml` to v.1.0.10.
- [config]: Update `.github/agents/matterbridge-no-delegate.agent.md` to v.1.0.1.
- [config]: Update `.github/agents/matterbridge-orchestrator.agent.md` to v.1.0.2.
- [agents]: Remove `.github/copilot-instructions.md`.
- [vscode]: Update `.vscode/extensions.json` to v.1.0.6.
- [vscode]: Update `.vscode/settings.json` to v.1.0.23.
- [agents]: Remove `CLAUDE.md`.
- [agents]: Remove `GEMINI.md`.
- [config]: Update `SHARED-AGENTS.md` to v.1.0.2.
- [styleguide]: Update `STYLEGUIDE.md` to v.1.2.0.
- [scripts]: Update `scripts/badges.mjs` to v.1.0.2.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.10] - 2026-12-12

### Changed

- [package]: Bump `@types/node` to v.26.6.12.
- [package]: Bump `oxfmt` to v.0.82.0.
- [package]: Bump `oxlint` to v.1.97.0.
- [agents]: Update `.agents/README.md` to v.1.0.7.
- [config]: Update `.github/agents/matterbridge-no-delegate.agent.md` to v.1.0.0.
- [config]: Update `.github/agents/matterbridge-orchestrator.agent.md` to v.1.0.1.
- [vscode]: Update `.vscode/settings.json` to v.1.0.22.
- [agents]: Update `AGENTS.md` to v.1.0.15.
- [config]: Update `SHARED-AGENTS.md` to v.1.0.1.
- [scripts]: Update `scripts/downloads.mjs` to v.2.3.0.
- [workflows]: Add `.github/workflows/badges.yml`.
- [scripts]: Add `scripts/badges.mjs` v.1.0.1.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.9] - 2026-11-28

### Changed

- [package]: Bump `@vitest/coverage-v8` to v.5.1.2.
- [package]: Bump `oxfmt` to v.0.80.0.
- [package]: Bump `oxlint` to v.1.95.0.
- [package]: Remove the `automator.native` flag.
- [agents]: Update `AGENTS.md` to v.1.0.12.
- [agents]: Update `.agents/README.md` to v.1.0.6.
- [agents]: Update the `verify-agent-context` skill to v.1.0.6: report the global instructions and settings, and group skills by source.
- [agents]: Move `git commit` and `git push` from deny to ask in the Claude Code, Codex and Antigravity settings.
- [config]: Update `.oxlintrc.json` to v.1.2.1.
- [package]: Bump `@types/bun` to v.1.4.5.
- [package]: Bump `@types/node` to v.26.6.11.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2009.
- [package]: Bump `vitest` to v.5.1.2.
- [agents]: Update `.agents/rules/testing.instructions.md`, `.claude/rules/testing/testing.instructions.md` and `.github/instructions/testing/testing.instructions.md` to v.1.0.8.
- [agents]: Update `.antigravity/settings.json` to v.1.0.6.
- [agents]: Update `.claude/settings.json` to v.1.0.12.
- [codex]: Update `.codex/config.toml` to v.1.0.8.
- [codex]: Update `.codex/rules/default.rules` to v.1.0.8.
- [vscode]: Update `.vscode/extensions.json` to v.1.0.6.
- [vscode]: Update `.vscode/settings.json` to v.1.0.21.
- [config]: Update `SHARED-AGENTS.md` to v.1.0.0.
- [styleguide]: Update `STYLEGUIDE.md` to v.1.1.1.
- [scripts]: Update `scripts/bun-bundle.mjs` to v.2.1.1.
- [scripts]: Update `scripts/downloads.mjs` to v.2.2.1.
- [scripts]: Update `scripts/prepublish-clean.mjs` to v.2.2.1.
- [config]: Add `.github/agents/matterbridge-no-delegate.agent.md`.
- [config]: Add `.github/agents/matterbridge-orchestrator.agent.md`.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.8] - 2026-11-01

### Changed

- [package]: Bump `@types/node` to v.26.6.6.
- [package]: Bump `oxfmt` to v.0.75.0.
- [package]: Bump `oxlint` to v.1.90.0.
- [agents]: Update `.github/commit-message-instructions.md` to v.1.0.1.
- [vscode]: Update `.vscode/settings.json` to v.1.0.17.
- [vscode]: Update `.vscode/tasks.json`.
- [agents]: Update `AGENTS.md` to v.1.0.8.
- [config]: Update `CODE_OF_CONDUCT.md` to v.1.0.0.
- [config]: Update `CONTRIBUTING.md` to v.1.0.1.
- [scripts]: Update `scripts/downloads.mjs`.
- [config]: Add `SHARED-AGENTS.md`.
- [config]: Add `TOOLCHAIN.md` v.1.0.1.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.7] - 2026-10-23

### Changed

- [vscode]: Update `.vscode/settings.json` to v.1.0.16.
- [package]: Upgrade package.
- [package]: Bump `oxfmt` to v.0.74.0.
- [package]: Bump `oxlint` to v.1.89.0.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.6] - 2026-10-18

### Added

- [bun]: Add [`bunfig.toml`](bunfig.toml) v.1.0.3 for the Bun-native test runner.
- [vscode]: Add the `Install and Validate`, `System info`, `Bundle`, `Minify`, `Obfuscate`, `Pack`, `Pack Minify`, `Pack Obfuscate`, `Docker: Ubuntu Install`, `Docker: Debian Install` and `Docker: Alpine Install` tasks to `.vscode/tasks.json`.

### Changed

- [lint]: Update `.oxlintrc.json` and `.oxfmtrc.json` to v.1.2.0 and drop `--disable-nested-config` from the `lint` and `lint:fix` scripts.
- [vitest]: Update `vitest.config.ts` to v.2.0.9.
- [tsconfig]: Use only the `bun` types in `tsconfig.json`, `tsconfig.build.json` and `tsconfig.build.production.json`.
- [scripts]: Update `scripts/prepublish-clean.mjs` to v.2.1.0 (also removes `bun.lock`) and `scripts/deep-clean.mjs` to v.2.1.0 (also removes `tmp`).
- [package]: Run `npm-check-updates@latest` with npx in the `checkDependencies` and `updateDependencies` scripts.
- [package]: Upgrade package.
- [package]: Bump `@types/bun` to v.1.4.3.
- [package]: Bump `@types/node` to v.26.6.5.
- [package]: Bump `oxfmt` to v.0.73.0.
- [package]: Bump `oxlint` to v.1.88.0.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2004.
- [package]: Bump `vitest` to v.5.0.5.
- [package]: Bump `@vitest/coverage-v8` to v.5.0.5.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.5] - 2026-10-03

### Added

- [devcontainer]: Add [`Dev Container`](.devcontainer/README.md) v.2.2.0 with dual Node and Bun runtime support.
- [agents]: Add a [`shared setup`](.agents/README.md) for all agents: OpenAI Codex, Claude Code, GitHub Copilot and Google Gemini / Antigravity.
- [agents]: Add [`commit message instructions`](.github/commit-message-instructions.md) v.1.0.0 for the VS Code Copilot "Generate Commit Message" button (Conventional Commits).
- [scripts]: Sync `scripts/*.mjs` to v.2.0.0 from template (adds `--help`, `--version` and `--dry-run` to `git-sync-dev.mjs`) and add `bun-bundle.mjs`.

### Changed

- [upgrade]: Replace the legacy `vite.config.ts` with `vitest.config.ts`.
- [vscode]: Update `.vscode/settings.json` to v.1.0.15: point the Copilot "Generate Commit Message" button to `.github/commit-message-instructions.md` and add test and dependency settings.
- [styleguide]: Update [`STYLEGUIDE.md`](STYLEGUIDE.md) to v.1.1.0: align it with the lint and format config and add the Commit Messages and Changelog sections.
- [package]: Upgrade package.
- [package]: Bump `oxfmt` to v.0.71.0.
- [package]: Bump `oxlint` to v.1.86.0.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2003.
- [package]: Bump `vitest` to v.5.0.3.
- [package]: Bump `@vitest/coverage-v8` to v.5.0.3.
- [package]: Bump `@types/node` to v.26.6.4.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.4] - 2026-08-29

### Changed

- [package]: Apply uniform style.
- [package]: Update dependencies.
- [package]: Upgrade package.
- [package]: Bump `Dev Container` to v.1.2.0.
- [package]: Bump `oxfmt` to v.0.65.0.
- [package]: Bump `oxlint` to v.1.80.0.
- [package]: Bump `oxlint-tsgolint` to v.7.0.2001.
- [package]: Bump `@types/node` to v.26.4.0.
- [package]: Bump `@types/bun` to v.1.4.0.
- [devcontainer]: Add Dev Container (Bun and Node) v.2.0.0.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.3] - 2026-07-07

### Changed

- [readme]: Add explanation for --bun parameter.
- [package]: Update dependencies.
- [package]: Upgrade package.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.2] - 2026-07-04

### Added

- [service]: Create the Matterbridge directories (~/Matterbridge, ~/.matterbridge, ~/.mattercert) on create and change their ownership to the service user.
- [service]: Add SyslogIdentifier to the service file.

### Changed

- [service]: Set WorkingDirectory to the Matterbridge directory in the home of the service user.
- [service]: Send stdout and stderr to the journal in the service file.
- [package]: Update dependencies.
- [package]: Upgrade package.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.1] - 2026-07-01

### Added

- [service]: Add path of service file.
- [service]: Add Environment PATH to the service file.
- [service]: Add network-online.target to the service file.

### Changed

- [help]: Update usage instructions in help output to include additional commands.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [2.0.0] - 2026-07-01

### Added

- [service]: Add `create` command to create the Matterbridge systemd service configuration explicitly.
- [service]: Add support for user-owned systemd service files under `~/.config/systemd/user`.
- [bun]: Add Bun runtime detection and Bun global plugin install/uninstall support.
- [service]: Create the user systemd directory before writing a user-owned service file.
- [service]: Detect conflicting root-owned and user-owned service files before managing the service.
- [service]: Check for `package.json` before running package manager `link` and `unlink`.
- [service]: Run package manager `link` and `unlink` commands for development links.
- [service]: Require root privileges for npm `link` and `unlink` commands on Linux.
- [service]: Show a `loginctl enable-linger` hint after creating a user-owned service.

### Changed

- [service]: Use `systemctl --user` and `journalctl --user` when managing a user-owned service.
- [service]: Require either a root-owned or user-owned service file before running service management commands.
- [readme]: Document root-owned, user-owned, and Bun service setup flows.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [1.1.0] - 2026-06-22

### Changed

- [package]: Update dependencies.
- [package]: Migrate to the native toolchain (oxlint, oxfmt, tsgo, vitest).
- [package]: Bump `@typescript/native-preview` to v.7.0.0-dev.20260622.1.
- [package]: Bump `typescript` to v.6.0.3.
- [package]: Bump `vitest` to v.4.1.9.
- [package]: Bump `oxlint` to v.1.71.0.
- [package]: Bump `oxfmt` to v.0.56.0.
- [package]: Refactor `scripts`.
- [package]: Add package script `typecheck`.
- [package]: Add Node.js 26 to package `engines` field.
- [workflows]: Add Node.js 26 to `build.yml` Node matrix and remove Node.js 20.
- [package]: Update `.devcontainer/devcontainer.json`.
- [package]: Update `.vscode/settings.json`.
- [package]: Add `.vscode/extensions.json`.
- [agent]: Update `agent instructions`.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [1.0.3] - 2025-05-01

### Changed

- [package]: Update dependencies.
- [package]: Bump package to `automator` v.3.1.7.
- [eslint]: Remove `eslint-plugin-promise` (not actively maintained) and add optional @typescript-eslint promise rules.
- [package]: Remove `overrides` that was necessary for eslint-plugin-promise.
- [package]: Bump `typescript-eslint` to v.8.59.1.
- [package]: Bump `typescript` to v.6.0.3.
- [package]: Bump `eslint` to v.10.2.1.
- [package]: Bump `typescript-eslint` to v.8.59.0.
- [eslint]: Add `eslint` v.2.0.0 config.
- [package]: Add `.vscode\tasks.json`.
- [package]: Add `.vscode\settings.json`.
- [devcontainer]: Add `Claude Code for VS Code extension` to Dev Container.
- [agent]: Add `.github\copilot-instructions.md` for copilot.
- [agent]: Add `.claude\CLAUDE.md` for claude.
- [agent]: Add agent custom instructions (`testing`) for copilot and claude.
- [eslint]: Remove `eslint-plugin-promise` (not actively maintained) and add optional @typescript-eslint promise rules.
- [package]: Remove `overrides` that was necessary for eslint-plugin-promise.
- [eslint]: Add `eslint` v.2.0.0 config.
- [prettier]: Add `prettier` v.2.0.0 config.
- [jest]: Add `jest` v.2.0.0 config.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [1.0.2] - 2026-03-27

### Changed

- [package]: Update dependencies.
- [package]: Update actions versions in workflows.
- [package]: Bump package to `automator` v.3.1.4.
- [package]: Bump `typescript` to v.6.0.2.
- [package]: Bump `typescript-eslint` to v.8.57.2.
- [package]: Bump `eslint` to v.10.1.0.
- [package]: Add `type checking` script for Jest tests.
- [package]: Add `CODE_OF_CONDUCT.md`.
- [package]: Add `@eslint/json`.
- [package]: Add `@eslint/markdown`.
- [package]: Add `CONTRIBUTING.md`.
- [package]: Add `STYLEGUIDE.md`.
- [package]: Replace `eslint-plugin-import` with `eslint-plugin-simple-import-sort`.
- [devcontainer]: Update `Dev Container` configuration.
- [devcontainer]: Add `postStartCommand` to the Dev Container configuration.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [1.0.1] - 2026-02-10

### Changed

- [package]: Updated dependencies.
- [package]: Updated package to Automator v. 3.0.7.
- [package]: Added cache for eslint, prettier and jest under .cache.
- [publish]: Migrated to trusted publishing / OIDC. Since you can authorize only one workflow with OIDC, publish.yml now does both the publishing with tag latest (on release) and with tag dev (on schedule or manual trigger).
- [workflows]: Updated all workflows to use Node.js 24.

<a href="https://www.buymeacoffee.com/luligugithub"><img src="https://matterbridge.io/assets/bmc-button.svg" alt="Buy me a coffee" width="80"></a>

## [1.0.0] - 2025-06-20

Initial release
