# Contributing to DSH Approval Translation

Thanks for your interest in improving **Approval reason translation** (`dsh-approval-translation`). It is an unofficial community plugin for DeepSeek Harness: one installable bundle containing two precompiled cooperating components (`dsh-approval-translation-card` and `dsh-approval-translation-ui`), wired by `cordis.patch.yml`, which disables the official approval-card row and inserts these two rows instead. The repository has **no build, lint or test scripts**; the browser code is compiled output, and CI checks JavaScript syntax, version and bundled-copy consistency, and the npm tarball contents.

This guide explains how to report problems, prepare a local environment, run local checks, the boundaries you need to respect, and the PR process. By contributing, you agree to license your contribution under the [MIT License](LICENSE); the compiled bundles contain MIT-licensed code derived from DeepSeek Harness packages, attributed in [NOTICE.md](NOTICE.md).

**Language:** [简体中文](CONTRIBUTING.md) · English

## Contents

- [Before you start](#before-you-start)
- [Reporting issues](#reporting-issues)
- [Development setup and local checks](#development-setup-and-local-checks)
- [Repository layout](#repository-layout)
- [Boundaries you must not cross](#boundaries-you-must-not-cross)
- [Manual verification checklist](#manual-verification-checklist)
- [Change conventions](#change-conventions)
- [Commits and pull requests](#commits-and-pull-requests)
- [License](#license)
- [Pre-submit checklist](#pre-submit-checklist)

## Before you start

- **Small changes** (doc typos, clarifications, obvious styling or wording fixes) can go straight to a PR.
- **Larger changes** (interaction changes in the approval card or translation UI, Slot contract changes, translation request or cache logic, extending DSH version support, bundle composition or packaging changes) — please open an Issue first describing the use case and your plan, so you don't write something that has to be thrown away.
- **Privacy- and security-related changes** (what gets sent, translation service selection, cache scope, keyboard focus and approval button behavior, injection in the approval card or translation UI) need extra care: explain the threat model in the PR description and why the change does not expand data sending or the risk of accidental approval, and verify the relevant paths in a real DSH.
- **External contributors**: fork the repository and branch from `main`. `main` is protected: all changes, including maintainers', must be merged through a PR.

## Reporting issues

Search existing issues or Discussions before filing a new one. When opening an issue, include:

- the exact DSH version (0.3.x / 0.4.x), plugin version, OS and browser environment;
- whether the official **reasoning translation** component is enabled and running (the `translator` and `cot-translation` rows show as running);
- the translation service selected in the official translation settings (Bing / Google / selected model) and the target language;
- the type of approval card involved (tool approval, Auto-review or sandbox privilege escalation);
- reproduction steps, expected result and actual result, and whether the problem occurs when clicking translate, collapsing / expanding, retrying or using the keyboard;
- sanitized error output, screenshots or recordings.

**Do not post any of the following:** real approval reasons, command details, personal paths, tokens, private keys, full conversations or raw logs. Approval reasons may contain private paths and commands; redact them before posting screenshots.

**Not sure how to write all this?** Let a coding assistant gather the details locally and draft it for you. Copy the prompts below into an assistant that can read your terminal and repository, replace the angle-bracket placeholders, and send it.

Draft an issue:

```text
I want to file a bug issue for https://github.com/luchiwanzi/dsh-approval-translation. Please gather the information and draft it for me, in English:
1. Record the exact DSH version, plugin version, OS and browser; whether the official "reasoning translation" component is enabled (status of the translator and cot-translation rows), and the selected translation service (Bing / Google / model) and target language.
2. Describe the approval card type (tool approval / Auto-review / sandbox privilege escalation), what happens before and after clicking "Translate approval reason", whether a cache hit occurred, whether Retry works, plus reproduction steps, expected result and actual result.
3. Sanitize screenshots or logs first: remove real approval reasons, command details, personal paths, tokens, private keys and account information; do not attach full conversations, plugin runtime data or raw logs.
4. Search https://github.com/luchiwanzi/dsh-approval-translation/issues to confirm this is not a duplicate.
5. Draft the body under these headings: Environment, Problem description, Steps to reproduce, Expected result, Actual result, What was already tried, Sanitized material. Write "to be filled in" for anything uncertain; do not invent facts.
My problem: <describe the symptom, error messages and roughly when it started; include screenshot paths if any>
```

Draft a PR:

```text
I want to open a Pull Request for https://github.com/luchiwanzi/dsh-approval-translation. First read CONTRIBUTING.md and CONTRIBUTING.en.md at the repository root, then help me with the following, in English:
1. Explain what problem the change solves, whether an issue should be opened first, and list the affected components (card / translate-ui / bundle patch / docs).
2. Self-check against "Boundaries you must not cross": translate only after a click, reuse the official translation service and settings, approval semantics and keyboard behavior, data sending and privacy, DSH 0.3/0.4 compatibility, bundle composition, bundled copies and package contents, NOTICE and license.
3. Check the synchronization points: versions match across root package.json, packages/card, packages/translate-ui and both node_modules copies; root dependencies exact pins and bundledDependencies are correct; packages/ and node_modules/ are byte-identical; cordis.patch.yml, package names and the client.js module id correspond; README.md and README.en.md, locale/zh.json and locale/en.json, and NOTICE.md are updated as needed.
4. Run the local checks and paste the real results: syntax check, both diff -r commands, version and dependency check, npm pack --dry-run; describe what was verified in a real DSH (DSH version, OS, official translation component status, and click translate / collapse / retry / keyboard focus / Allow and Reject buttons).
5. Do not bump version as a drive-by (unless this is the maintainer's release PR), do not touch badges/ or release workflows, and do not include real approval reasons, personal paths, tokens or raw logs.
6. Draft the PR title and description: summary, related issue, behavioral and privacy impact, verification performed, placeholder for UI screenshots.
7. Finally check the diff: no credentials or sensitive data, and no files unrelated to this change.
My change: <describe what changed, why, and the related issue number if any>
```

### Security vulnerabilities

**Do not open a public issue for a security vulnerability.** Open an issue that contains **no exploit details** and ask the maintainers for a private channel.

Areas of particular interest include, but are not limited to: injection or script execution in the approval card (approval reason, translation, tooltip rendering), sending approval reasons without a click, sending more than the displayed reason or bypassing official translation settings, keyboard events accidentally triggering Allow / Reject, translation cache leaking across Sessions, mismatches between bundled components and the published package, and any bypass that changes approval outcomes or approval audit events.


## Development setup and local checks

You need **Node.js 24** (matching CI). You do not need to install dependencies, and there are no `build`, `lint` or `test` scripts; `node_modules/` only contains the two bundled component copies, which are intentionally committed runtime files. CI does not run `npm install`.

```bash
git clone https://github.com/<your-account>/dsh-approval-translation.git
cd dsh-approval-translation

# 1. Syntax check (same as CI)
for file in lib/index.js packages/card/lib/*.js packages/translate-ui/lib/*.js; do
  node --check "$file"
done

# 2. Components and bundled copies must be byte-identical
diff -r packages/card node_modules/dsh-approval-translation-card
diff -r packages/translate-ui node_modules/dsh-approval-translation-ui

# 3. Versions and dependency declarations (CI enforces the same constraints)
node --input-type=module -e "import fs from 'node:fs'; const r=JSON.parse(fs.readFileSync('package.json')); for (const p of ['packages/card','packages/translate-ui','node_modules/dsh-approval-translation-card','node_modules/dsh-approval-translation-ui']) { const q=JSON.parse(fs.readFileSync(p+'/package.json')); if (q.version !== r.version) throw new Error(p+' version '+q.version+' does not match root '+r.version); if (r.dependencies?.[q.name] !== q.version) throw new Error(p+' dependency pin does not match'); if (!r.bundledDependencies?.includes(q.name)) throw new Error(q.name+' is missing from bundledDependencies'); } console.log('Versions and dependency declarations aligned at '+r.version);"

# 4. Inspect the npm tarball contents
npm pack --dry-run
```

The full CI script lives in [`.github/workflows/ci.yml`](.github/workflows/ci.yml). In addition to the above, it verifies that the npm package contains `package.json`, `cordis.patch.yml` and the `package.json` / `lib/client.js` of both `node_modules/` components, and that it does not contain `.github/`, `badges/` or `.gitignore`.

The repository has no automated tests, so **manual verification in a real DSH is a required part of every PR**. Put the whole plugin directory in a fixed location and select that directory in DSH's plugin manager local-install entry. Use an isolated DSH instance or profile so your daily environment is unaffected. Before verifying, make sure the official **reasoning translation** component is enabled and running.

## Repository layout

| Path                                                                                       | Purpose                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `package.json`                                                                             | Root (bundle) metadata: version, `exports`, `files`, `dsh.bundle.patch`, `engines.dsh`, plus exact-version dependencies and `bundledDependencies` for the two internal components                                                                                                                                                          |
| `cordis.patch.yml`                                                                         | The only bundle patch: disables the official `ui-approval` row and inserts the `approval-card-translation` and `approval-reason-translation-ui` rows (their `name` fields are the two component package names)                                                                                                                             |
| `lib/index.js`                                                                             | Bundle entry file; `apply()` is empty — the bundle is composed through `cordis.patch.yml`, and the actual behavior lives in the browser-side code of the two components                                                                                                                                                                    |
| `packages/card/`                                                                           | Approval card component with the translation entry (derived from `@deepseek-ai/dsh-client-ui-approval`): compiled `lib/client.js` and source map, empty host entry `lib/index.js`, `package.json`, `locale/`, `icon.svg`; registers the `conversation.approval.card` factory and declares the `conversation.approval.translate` child slot |
| `packages/translate-ui/`                                                                   | Approval-reason translation UI component: same file layout and `dsh.client.inject` declaration; registers the `conversation.approval.translate` UI, reuses the official `cotTranslation` Remote, picks the dot or colon service key by DSH version, and falls back to `ctx.get` when no version is available                               |
| `node_modules/dsh-approval-translation-card/`, `node_modules/dsh-approval-translation-ui/` | The only two directories under `node_modules/`; byte-identical copies of `packages/` (intentionally committed to Git), used by DSH to resolve both plugin rows from the bundle directory and shipped via `bundledDependencies`                                                                                                             |
| `locale/zh.json`, `locale/en.json`                                                         | Chinese and English metadata for the bundle; row metadata lives under each component's `locale/`; other UI locales fall back to English; in-product strings live in the compiled dictionaries                                                                                                                                              |
| `README.md`, `README.en.md`                                                                | User documentation: features, install, DSH version compatibility, use, data and behavior boundaries, release notes                                                                                                                                                                                                                         |
| `NOTICE.md`, `LICENSE`, `icon.svg`                                                         | Upstream code attribution, MIT license and the original icon                                                                                                                                                                                                                                                                               |
| `badges/total.svg`, `badges/en/total.svg`                                                  | Static download badges used by the READMEs; excluded from the npm package                                                                                                                                                                                                                                                                  |
| `.github/workflows/ci.yml`, `publish-npm.yml`                                              | CI checks and automatic npm publishing when the version changes                                                                                                                                                                                                                                                                            |

## Boundaries you must not cross

Before touching any of the following, read "Data and behavior boundaries" in the READMEs, `NOTICE.md` and the relevant implementation — these constraints are already documented for users and in the compatibility notes.

- **Translate only after a click.** No translation request may be sent before **Translate approval reason** is clicked, and nothing may be translated automatically; the original always stays visible and translations are read-only. Do not add automatic pre-translation, request-on-open, or background translation completion.
- **Reuse official translation capabilities.** Do not add another translation service, Typert definitions or a separate settings page; keep using the official **reasoning translation** `cotTranslation` Remote, target-language settings, cache (`plugin:translator/*` records in the current Session) and request boundaries. When the official component is disabled, the translation entry on the card must stay hidden (the child slot falls back to empty) instead of showing a clickable control that would always fail.
- **Do not change approval semantics or keyboard behavior.** The Allow / Reject buttons stay available while translation is pending, has failed or is complete; translations do not enter the main conversation's model context and do not change Allow / Reject outcomes or approval audit events. When focus is in the translation area, `Enter` / `Escape` must not trigger approval; after translating, collapsing or retrying, focus stays in the translation area; a successful translation is announced through `role="status"`.
- **Keep data sending minimal and accurately described.** Send only the approval reason currently displayed on the approval card to the service selected in the official translation settings (Bing, Google or the selected model); do not also send the full conversation, tool arguments, environment variables or the raw approval object. With a model selected, a cache miss creates a separate model request and incurs charges. The privacy explanation must match what is actually sent; the new translation button's privacy note currently lives in a native `title` tooltip, and this known limitation is documented in the READMEs — if you change it, update the docs.
- **Do not assume DSH version compatibility.** DSH 0.3.x uses the Remote service key `remote.${namespace}` (dot), and 0.4.x uses `remote:${namespace}` (colon), chosen from `window.__DSH_BOOT__.release.version`; when the Host does not publish a version, the plugin falls back to probing available service names with `ctx.get`. Changes to injection logic must be verified on both 0.3.x and 0.4.x; `engines.dsh` and the README compatibility table must list only versions verified on a real installation — never mark unverified versions as passed. DSH 0.2.x is not supported.
- **Replace the UI only through bundle composition.** Do not modify DSH core tool, Auto-review or sandbox packages; the only patch is `cordis.patch.yml`, disabling the official `ui-approval` row and inserting the two cooperating rows. The two internal components are not published separately and are not standalone bundles; users should operate only the top-level **Approval reason translation** bundle (disable / remove).
- **Bundled copies and package contents must match.** `packages/*` and `node_modules/dsh-approval-translation-*` must be byte-identical (CI enforces this with `diff -r`); all five `package.json` files (root, two components, two bundled copies) must share one version, and the root `dependencies` exact pins must equal the component versions and be listed in `bundledDependencies`. The npm package must contain both components' `package.json` and `lib/client.js`, and must not contain `.github/`, `badges/` or `.gitignore`.
- **Keep attribution intact.** Both components' `lib/client.js` (and source maps) are compiled derivatives of DeepSeek Harness packages modified for this plugin, used under the MIT License and attributed in `NOTICE.md`. When changing those files, keep `NOTICE.md` accurate and preserve the license notices; do not remove copyright or attribution, and do not mix in code with an incompatible license.


## Manual verification checklist

The repository has no automated tests. In the PR description, record which scenarios you verified in a real DSH, along with the DSH version and OS.

- Prerequisites: an isolated real DSH instance; the official **reasoning translation** component enabled with both `translator` and `cot-translation` rows running; the plugin enabled and no partial-plugin synchronization warning on the page.
- Trigger an approval with a reason (tool approval, Auto-review or sandbox privilege escalation); confirm **Translate approval reason** appears below the title and no translation request is sent before clicking.
- After clicking, the translation appears below the original and the original stays visible; clicking again collapses it, and expanding it again uses the cache without another request.
- Simulate a translation failure: the failure explanation and **Retry** appear, and Retry can send a new request; the Allow / Reject buttons remain available while pending, after failure and after success.
- Keyboard and screen reader: with focus inside the translation area, `Enter` / `Escape` do not trigger approval; focus stays in the translation area after translating, collapsing or retrying; a successful translation is announced through `role="status"`.
- Disable the official translation component, then open an approval card: the translation entry is hidden and no clickable failing control appears.
- Disable the top-level **Approval reason translation** bundle: the official approval card returns, while the official translation settings and reasoning-translation UI remain.
- For changes touching DSH version detection or Remote injection, verify at least one 0.3.x and one 0.4.x version.

## Change conventions

1. **Bump all five versions together.** The root `package.json`, `packages/card/package.json`, `packages/translate-ui/package.json` and both `node_modules/` copies must share one version; update the root `dependencies` exact pins and `bundledDependencies` at the same time (enforced by CI). Do not bump the version as a drive-by in feature or fix PRs; releases are prepared by maintainers on `release/*` branches following "Publishing new versions" in the README, and npm publishing is triggered only after that PR is merged.
2. **Change both copies together.** After editing `packages/card` or `packages/translate-ui`, sync the whole directory to the matching `node_modules/dsh-approval-translation-*` (or the other way round), then confirm with `diff -r` that they are identical.
3. **Keep package names, module ids and the patch aligned.** `__ModuleLoader__.load({ id })` in `client.js`, the component `package.json` `name`, and the `name` in `cordis.patch.yml`'s insert rows must correspond; the slot name `conversation.approval.translate` is the contract between the card and the translation UI — renaming it silently breaks the entry.
4. **Update compiled output and source maps together.** The repository contains neither build scripts nor upstream DSH sources; browser-side changes are submitted as compiled output, so update `lib/client.js` and `lib/client.js.map` together and state the build method, upstream package and version in the PR. Do not update only one of them.
5. **Keep docs and metadata in sync.** User-visible changes update both `README.md` and `README.en.md` (features, use, data and behavior boundaries, package contents, DSH compatibility); metadata updates the root `locale/zh.json`, `locale/en.json` and the matching component `locale/*.json` files; in-product strings are updated in both the Chinese and English dictionaries of the compiled bundles. The READMEs must match actual behavior, the privacy explanation and the verified versions.
6. **Be restrained with dependencies.** The only runtime dependencies are the two internal components pinned to the same version; CI never runs `npm install`, and the components are committed as compiled files under `node_modules/` and shipped with the package. Do not introduce third-party dependencies that need an install step; if a change is unavoidable, open an Issue first to discuss license, package size and offline installability.
7. **Keep attribution and avoid sensitive data.** Do not alter the copyright and attribution in `LICENSE` or `NOTICE.md` (extend them when upstream files change); PRs must not contain real approval reasons, tokens, private keys, personal paths, session logs or unredacted screenshots.
8. **Do not touch badges or release configuration as a drive-by.** `badges/`, the README badges, `.github/workflows/*` and `NPM_TOKEN`-related configuration are maintained by maintainers; leave them alone unless the change is specifically about them.

## Commits and pull requests

- Branch off `main` in your fork; the target branch is `main`. Suggested branch names follow `<type>/<short-description>`, e.g. `fix/translation-retry`, `feat/dsh-0.4.2-compat`, `docs/contributing`, `release/v1.1.2`.
- One PR, one topic. Do not mix refactoring, formatting and behavior changes.
- Commit messages should say what changed and why; the repository history uses prefixes such as `feat:`, `fix:`, `docs:`, `ci:`, `build:` and `chore(release):` — please stay consistent.
- A PR description should include:
  - the related issue (e.g. `Fixes #12`);
  - a summary of the change and its behavioral, privacy or security impact;
  - the checks actually run and their results, plus the DSH versions, OS and scenarios verified in a real DSH;
  - screenshots or recordings for UI changes;
  - confirmation that `packages/` and `node_modules/` copies match when component content changed.
- CI runs on every PR and must pass on Ubuntu with Node 24: syntax checks, version and copy consistency checks, and npm tarball content checks. Address review comments promptly and rebase to resolve conflicts.
- Once merged, a PR lands on `main` as a merge commit. If the root `package.json` version changed, the `Publish npm` workflow verifies `NPM_TOKEN`, checks whether that version already exists on npm, and runs `npm publish` only for a **new version**; merges without a version change do not publish. Git tags and GitHub Releases are created manually by maintainers, and third-party plugins do not auto-update in DSH.

## License

Source code in this project is under the [MIT License](LICENSE); the npm package shares the same source and license. `packages/card/lib/client.js` and `packages/translate-ui/lib/client.js` are compiled derivatives of DeepSeek Harness packages modified under the MIT License; see [NOTICE.md](NOTICE.md) for their sources and the scope of changes. By submitting a contribution you agree to license it under MIT.

This is an unofficial community plugin, not a DeepSeek distribution. Keep the copyright and attribution in `LICENSE` and `NOTICE.md`.

---

## Pre-submit checklist

- [ ] `node --check` passed for `lib/index.js` and both components' `lib/*.js`
- [ ] `diff -r packages/card node_modules/dsh-approval-translation-card` and `diff -r packages/translate-ui node_modules/dsh-approval-translation-ui` print nothing
- [ ] All five `package.json` files share one version; root `dependencies` exact pins and `bundledDependencies` are correct
- [ ] `npm pack --dry-run` shows the expected contents and no `.github/`, `badges/` or `.gitignore`
- [ ] Verified in a real DSH: click to translate, collapse / expand cache, retry after failure, Allow / Reject buttons, keyboard focus and `role="status"`; for compatibility changes, covered both 0.3.x and 0.4.x
- [ ] `README.md` and `README.en.md`, `locale/*.json`, `NOTICE.md` and compatibility notes updated as needed
- [ ] No drive-by changes to `version` (unless this is the maintainer's release PR), `badges/` or unrelated workflows
- [ ] No real approval reasons, command details, personal paths, tokens, private keys or unredacted logs included
- [ ] Boundaries not weakened: on-demand translation, approval semantics, data-sending scope and DSH compatibility
