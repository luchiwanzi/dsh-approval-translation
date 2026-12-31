# Approval reason translation

[![npm](https://img.shields.io/npm/v/dsh-approval-translation?label=npm&color=blue)](https://www.npmjs.com/package/dsh-approval-translation) [![CI](https://github.com/luchiwanzi/dsh-approval-translation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/luchiwanzi/dsh-approval-translation/actions/workflows/ci.yml) ![platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6) ![last week](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.npmjs.org%2Fdownloads%2Fpoint%2Flast-week%2Fdsh-approval-translation&query=%24.downloads&label=last+week&color=orange) ![total downloads](badges/en/total.svg) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Language:** [简体中文](README.md) · English　｜　[Releases](https://github.com/luchiwanzi/dsh-approval-translation/releases) · [npm](https://www.npmjs.com/package/dsh-approval-translation) · [Issues](https://github.com/luchiwanzi/dsh-approval-translation/issues) · If this helps you, please [star the repository ⭐](https://github.com/luchiwanzi/dsh-approval-translation).

Translate approval reasons on demand in DSH approval cards. After installation, the plugin appears as **Approval reason translation** in the plugin list. It is one installable bundle containing two cooperating plugin rows: an approval card with a translation entry, and an approval-reason translation UI. This is an unofficial community plugin.

Click **Translate approval reason** below the approval card title to display the translation beneath the original; the original always stays visible. Click again to collapse the translation and expand it later while using the existing cache entry. If translation fails, the card shows an error explanation and **Retry**. This capability reuses the official **reasoning translation** service, settings, and cache.

**Quick links:** [Features](#features) · [Install](#install) · [DSH version compatibility](#dsh-version-compatibility) · [Use](#use) · [Data and behavior boundaries](#data-and-behavior-boundaries) · [Release notes](https://github.com/luchiwanzi/dsh-approval-translation/releases) · [Community and feedback](#community-and-feedback)

## Features

- **On-demand translation**: Only clicking **Translate approval reason** on an approval card sends a request. Nothing is translated automatically, and the original always stays visible.
- **Official capabilities reused**: Uses the translation service, target-language settings, cache, and request boundaries of the official **reasoning translation** component.
- **Collapsible and retryable**: Collapse a translation and expand it again; retry after a failure. A cache hit does not send another request.
- **Approval actions remain available**: The Allow / Reject buttons stay available while translation is pending, has failed, or is complete.
- **One installation**: One npm package contains two prebuilt cooperating components; no build step or separate component installation is required.

## Install

- **npm (recommended)**: In DSH, open the **Plugins** page, click **Add plugin**, keep the **official npm registry** selected, enter `dsh-approval-translation`, and click install. You can also install this package name in a session that provides `plugin_manager`. See the [npm package](https://www.npmjs.com/package/dsh-approval-translation).
- **Local directory**: Clone this repository, or download and extract the repository ZIP. Put the whole plugin directory in a fixed location, then select that directory in the local installation entry of DSH plugin manager. Installation does not require a build step.
- Both the npm package and this repository already include the two compiled internal components (the npm package bundles them through `bundledDependencies`). Do not install them separately.

## Requirements

- DeepSeek Harness 0.3.x / 0.4.x. `engines.dsh` in `package.json` is `^0.3.0-alpha.1 || ^0.4.0-alpha.1 || ^0.4.1-alpha.1`; see [DSH version compatibility](#dsh-version-compatibility) for the verified versions.
- The official **reasoning translation** component is enabled and running (`@deepseek-ai/dsh-experimental-cot-translation-bundle`; its `translator` and `cot-translation` rows show as running).

This plugin does not register another translation service or Typert definitions. It only replaces the approval card UI and adds an approval-reason translation entry. If the official translation component is disabled, the translation entry on approval cards is temporarily hidden (the child slot falls back to empty) instead of showing a clickable entry that would always fail. Enable the official component first. Translation service and target language are configured in the official **reasoning translation** settings.

### DSH version compatibility

Checked and verified on a real installation on 2026-12-31. The plugin injects the official translation UI with `ctx.inject([remoteKey, ...])` and chooses the Remote service key from `window.__DSH_BOOT__.release.version`: DSH 0.3.x uses the dot format, and 0.4.x uses the colon format. If the Host does not publish a version, it falls back to probing the available service names with `ctx.get`.

| DSH version | Remote service key format | Injection key selected by the plugin | Verified on a real installation |
|---|---|---|---|
| 0.3.0-alpha.1 | `remote.${namespace}` (dot) | `remote.cotTranslation` | Passed |
| 0.3.0-rc.1 – rc.5 | `remote.${namespace}` (dot) | `remote.cotTranslation` | Passed |
| 0.4.0-alpha.1 – alpha.3 | `remote:${namespace}` (colon) | `remote:cotTranslation` | Passed |
| 0.4.0-rc.1 | `remote:${namespace}` (colon) | `remote:cotTranslation` | Passed |
| 0.4.1-alpha.1 | `remote:${namespace}` (colon) | `remote:cotTranslation` | Passed |

Verification: each version was installed in an isolated real DSH Web instance. A tool approval that requested a privilege escalation was triggered from the page, and the test confirmed that the translation control appeared, clicking it sent a translation request, a failure offered Retry, a successful result could be collapsed and reopened without another request, and the Allow and Reject buttons stayed available during translation. DSH 0.2.x is not supported.

## Use

1. In DSH's **Plugins** page, confirm **Approval reason translation** is enabled and that the page does not show a partial-plugin synchronization warning.
2. Trigger an approval request that has a reason (tool approval, Auto-review, or sandbox privilege escalation). **Translate approval reason** appears below the approval card title.
3. Click it to display the translation beneath the original. Use the collapse control to hide the translation; expanding it again does not send another request. If translation fails, use **Retry**.
4. While translation is pending, has failed, or is complete, the Allow / Reject buttons stay available. When focus is inside the translation area, `Enter` / `Escape` do not trigger approval actions. After translating, collapsing, or retrying, focus stays in the translation area, and a successful translation is announced through `role="status"`.

## Data and behavior boundaries

- A translation request is sent only after you click the translation button. Nothing is sent before the click, and nothing is translated automatically.
- The content sent is the approval reason currently displayed on the approval card. This plugin does not modify DSH's core tool, Auto-review, or sandbox packages, so it does not use the Host optimization that sends only the original Auto-review reason or the sandbox justification.
- Text is sent to the service selected in the official translation settings: Bing, Google, or the selected model. Reasons may contain private paths or command details. When a model is selected, a cache miss creates a separate model request and incurs charges.
- Translations are read-only, do not enter the main conversation's model context, and do not change Allow / Reject outcomes or approval audit events. Caching uses the official translator's `plugin:translator/*` records and writes to the current Session.
- Known UI limitation: the privacy notice on the official 0.4.0-rc.1 translation settings page still covers only reasoning content. The privacy explanation for the new translation button is currently provided through a native `title` tooltip, which is readable with a mouse hover but cannot be reliably accessed on touch screens or in some keyboard and screen-reader scenarios. Read the data-sending explanation above before first use; this plugin does not rewrite the official settings page.

## Disable, update, and remove

- Disabling or removing the **Approval reason translation** bundle restores the official approval card UI while keeping the official translation settings and reasoning-translation UI. Operate only the top-level **Approval reason translation** (disable or remove). Keep the two contained component rows shown in plugin details enabled, and do not disable either one separately: disabling only the card row does not automatically restore the official card, and disabling only the translation row leaves the card without a translation entry.
- Unofficial plugins do not update automatically. After a new version is released, remove the old version from the Plugins page and reinstall it as described above. For a local-directory installation, update the directory and re-enable the plugin.
- Do not install `dsh-approval-translation-card` or `dsh-approval-translation-ui` separately in plugin manager. These internal components are not published separately; they are bundled in the main npm package and this repository and are not standalone bundles.

## Package contents

- `cordis.patch.yml`: the only bundle patch; disables the official `ui-approval` row and inserts the two cooperating rows.
- `packages/card/`: the compiled approval card UI with the `conversation.approval.translate` child slot.
- `packages/translate-ui/`: the compiled UI that registers only the approval-reason translation interface and reuses the official `cotTranslation` Remote.
- `node_modules/dsh-approval-translation-card/` and `node_modules/dsh-approval-translation-ui/`: copies of the two components corresponding byte-for-byte to `packages/`, used by DSH to resolve both plugin rows from this bundle directory. The npm package ships them through `bundledDependencies`; this repository also versions them as shipped files.
- `locale/`: English and Chinese metadata for the bundle and rows; other UI locales fall back to English.
- `icon.svg`: the original icon for this plugin. See [NOTICE.md](NOTICE.md) and [LICENSE](LICENSE) for its source and license.

## Versions and releases

- See [GitHub Releases](https://github.com/luchiwanzi/dsh-approval-translation/releases) and [npm](https://www.npmjs.com/package/dsh-approval-translation) for the current stable and previous versions. Official versions use the same version as the root `package.json` and a `vX.Y.Z` Git tag.
- GitHub Releases summarize the installation method, major changes, and known limitations of each version; installing from the DSH UI uses the official npm registry.

## Community and feedback

- **Bugs and feature requests**: Submit them to [Issues](https://github.com/luchiwanzi/dsh-approval-translation/issues). When reporting a bug, include the DSH version, plugin version, reproduction steps, expected result, and actual result when possible.
- **Questions and ideas**: Welcome in [Discussions](https://github.com/luchiwanzi/dsh-approval-translation/discussions).
- Before posting logs, screenshots, or examples, remove tokens, private keys, personal paths, approval reasons, and other sensitive information.
- **Contributing**: Read the [Contributing guide](CONTRIBUTING.en.md) ([简体中文](CONTRIBUTING.md)) first. External contributors can fork the repository and open a Pull Request; maintainers also make changes on separate branches and submit PRs. `main` is protected: nobody, including maintainers, can push directly, all changes must be merged through a PR, and only the repository owner can merge PRs. After a merge, a change to the root `package.json` version triggers automatic npm publishing.

## Publishing new versions (maintainers)

`.github/workflows/publish-npm.yml` runs when `package.json` changes on `main`, and it can also be run manually from the GitHub Actions page. The workflow first verifies the repository secret `NPM_TOKEN`, then checks whether the version already exists on npm. Only a **new version** runs `npm publish --access public --tag latest`; a version that is already published is skipped automatically.

Steps for releasing a new version:

1. On a PR branch, update `version` in the root `package.json` (for example, `1.0.0` → `1.0.1`) and update the documentation when needed.
2. Open a PR and have the repository owner merge it into `main`. Nobody, including maintainers, can push directly to `main`; the version change triggers automatic publishing only after the merge.
3. Wait for the **Publish npm** GitHub Actions workflow to complete, and confirm that the version appears on npm.
4. Create a Git tag and GitHub Release with the same version (for example, `v1.0.1`) that describe the installation method and major changes. GitHub Releases are not automated yet and must be created by a maintainer; versions already on npm are not published again.
5. Third-party plugins do not update automatically in DSH. Users must remove the old version in the Plugins page and reinstall `dsh-approval-translation` to get the new version.

One-time setup: under `Settings → Secrets and variables → Actions` in this repository, add a repository secret named `NPM_TOKEN`. Its value is a granular npm access token with publish access to this package and **Bypass 2FA** enabled. GitHub Actions secrets are scoped per repository; an `NPM_TOKEN` in another repository (such as `dsh-tunnel`) cannot be reused directly, so add (or regenerate and add) the token value to this repository. If `NPM_TOKEN` is missing or invalid, the workflow fails without publishing. The workflow does not run `npm install`, because the two bundled components are committed as compiled files under `node_modules/`.

## Download badge maintenance

The download badges at the top of the README come from npm's official download statistics:

- **Last week**: a dynamic badge that reads npm's `last-week` endpoint in real time; it updates automatically and needs no maintenance.
- **Total downloads**: static SVGs (`badges/total.svg` for Chinese, `badges/en/total.svg` for English). npm has no all-time total endpoint, so this is updated manually; the data is recorded in `downloads-history.csv` at the repository root, one row per update.

To update: run these two commands from the **repository root** (replace the tool path with its actual location on your machine) to query npm, write this repository's `downloads-history.csv`, and redraw both badges:

```bash
node <npm-download-badge tool directory>/bin/npm-dl-badge.mjs dsh-approval-translation --record downloads-history.csv --svg-dir badges --note "manual update"
node <npm-download-badge tool directory>/bin/npm-dl-badge.mjs dsh-approval-translation --from-csv downloads-history.csv --svg-dir badges/en --week-label "last week" --total-label "total downloads"
```

`--record`, `--from-csv` and `--svg-dir` resolve relative to the current directory (the repository root). Do not `cd` into the tool directory first: the commands would write to the tool's own ledger and badges instead. The tool also generates `week.svg` (and `badges/en/week.svg`); this repository only uses the two `total.svg` files, and both generated week badges are ignored by `.gitignore` — delete them or leave them untracked, but do not commit them. Then commit this repository's `downloads-history.csv`, `badges/total.svg` and `badges/en/total.svg`. Editing the ledger without redrawing the SVGs leaves the badge numbers unchanged.

`badges/` is not included in the npm package (`package.json`'s `files` does not list it, and CI rejects packages containing `badges/`); it only exists in the GitHub repository for the README.
