# 审批理由翻译

[![npm](https://img.shields.io/npm/v/dsh-approval-translation?label=npm&color=blue)](https://www.npmjs.com/package/dsh-approval-translation) [![CI](https://github.com/luchiwanzi/dsh-approval-translation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/luchiwanzi/dsh-approval-translation/actions/workflows/ci.yml) ![platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0078D6) ![最近一周](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.npmjs.org%2Fdownloads%2Fpoint%2Flast-week%2Fdsh-approval-translation&query=%24.downloads&label=%E6%9C%80%E8%BF%91%E4%B8%80%E5%91%A8&color=orange) ![总共下载](badges/total.svg) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**语言 / Language：** 简体中文 · [English](README.en.md)　｜　[Releases](https://github.com/luchiwanzi/dsh-approval-translation/releases) · [npm](https://www.npmjs.com/package/dsh-approval-translation) · [Issues](https://github.com/luchiwanzi/dsh-approval-translation/issues) · 如果它帮到了你，欢迎 [点个 Star ⭐](https://github.com/luchiwanzi/dsh-approval-translation)。

在 DSH 的审批卡片上按需翻译审批理由。安装后在插件列表中显示为 **审批理由翻译**，它由一个可安装 bundle 和其中两个协作插件行组成：带翻译入口的审批卡片、审批理由翻译界面。本插件是非官方社区插件。

在审批卡片标题下方点击 **翻译审批说明**，译文会显示在原文下方；原文始终保留。再次点击可收起译文并重新展开，命中原有缓存。翻译失败时会显示失败说明与 **重试**。该能力复用官方“思考过程机器翻译”的翻译服务、设置和缓存。

**快速导航**：[主要特性](#主要特性) · [安装](#安装) · [DSH 版本兼容性](#dsh-版本兼容性) · [使用](#使用) · [数据与行为边界](#数据与行为边界) · [发布说明](https://github.com/luchiwanzi/dsh-approval-translation/releases) · [社区与反馈](#社区与反馈)

## 主要特性

- **按需翻译**：只有点击审批卡片上的 **翻译审批说明** 才发起请求，不自动翻译，原文始终保留。
- **复用官方能力**：沿用官方 **思考过程机器翻译** 的翻译服务、目标语言设置、缓存与请求边界。
- **可收起、可重试**：译文可收起并再次展开；翻译失败时可重试，命中缓存时不会重复请求。
- **审批操作不受影响**：翻译进行中、失败或成功后，允许 / 拒绝按钮保持可用。
- **一次安装**：一个 npm 包内置两个已编译的协作组件，无需构建或单独安装内部组件。

## 安装

- **npm（推荐）**：在 DSH 的 **插件** 页面点击 **添加插件**，安装源选择 **npm 官方源**，输入 `dsh-approval-translation` 并点击安装。也可以在可使用 `plugin_manager` 的会话中安装该包名。包页见 [npm](https://www.npmjs.com/package/dsh-approval-translation)。
- **本地目录**：从本仓库克隆，或下载仓库的 ZIP 并解压，把整个插件目录放到固定位置，然后在 DSH 插件管理器的本地安装入口选择该目录。安装无需构建步骤。
- npm 包与本仓库都已包含两个编译好的内部组件（npm 包通过 `bundledDependencies` 内置），无需单独安装它们。

## 前置条件

- DeepSeek Harness 0.3.x / 0.4.x。`package.json` 的 `engines.dsh` 为 `^0.3.0-alpha.1 || ^0.4.0-alpha.1 || ^0.4.1-alpha.1`；已实测的版本见 [DSH 版本兼容性](#dsh-版本兼容性)。
- 官方 **思考过程机器翻译** 组件已启用并正常运行（`@deepseek-ai/dsh-experimental-cot-translation-bundle`；其中 `translator` 和 `cot-translation` 两行显示“运行中”）。

本插件不重复注册翻译服务或 Typert 定义；它只替换审批卡片界面，并增加审批理由翻译入口。如果官方翻译组件被停用，审批卡片上的翻译入口会暂时不显示（子 Slot 回退为空），不会出现一个可点击但必定报错的入口；请先启用它。翻译服务与目标语言在官方 **思考过程机器翻译** 的设置中调整。

### DSH 版本兼容性

本页于 2026-12-31 核对并实机验证。插件通过 `ctx.inject([remoteKey, ...])` 注入官方翻译 UI，并根据 `window.__DSH_BOOT__.release.version` 选择 Remote 服务键：0.3.x 使用点号，0.4.x 使用冒号。宿主未提供版本时，回退到 `ctx.get` 探测当前可用的服务名。

| DSH 版本 | Remote 服务键格式 | 插件选择的注入键 | 实机验证 |
|---|---|---|---|
| 0.3.0-alpha.1 | `remote.${namespace}`（点号） | `remote.cotTranslation` | 通过 |
| 0.3.0-rc.1 ～ rc.5 | `remote.${namespace}`（点号） | `remote.cotTranslation` | 通过 |
| 0.4.0-alpha.1 ～ alpha.3 | `remote:${namespace}`（冒号） | `remote:cotTranslation` | 通过 |
| 0.4.0-rc.1 | `remote:${namespace}`（冒号） | `remote:cotTranslation` | 通过 |
| 0.4.1-alpha.1 | `remote:${namespace}`（冒号） | `remote:cotTranslation` | 通过 |

验证方式：每个版本均安装在隔离的真实 DSH Web 实例中，从页面发起需要升权的工具审批，并确认翻译入口出现、点击后发送翻译请求、失败时显示重试、成功后支持收起与重新展开且重新展开不新增请求，批准与拒绝按钮在翻译期间保持可用。0.2.x 不支持。

## 使用

1. 在 DSH 的 **插件** 页面确认 **审批理由翻译** 已启用，并且页面没有“部分插件未同步”。
2. 触发一条带理由的审批请求（工具审批、Auto-review 或沙箱升权），审批卡片标题下方会出现 **翻译审批说明**。
3. 点击后，译文显示在原文下方，可点击 **收起译文** 隐藏；再次展开不会重复请求。失败时点击 **重试**。
4. 翻译进行中、失败或成功后，允许 / 拒绝按钮保持可用。焦点位于翻译区域时，`Enter` / `Escape` 不会触发审批操作；翻译、收起或重试后焦点留在译文区域，成功译文以 `role="status"` 播报。

## 数据与行为边界

- 只有点击翻译按钮后才发送翻译请求；点击前不发起请求，也不自动翻译。
- 发送的内容是审批卡片当前展示的审批理由。本插件没有修改 DSH 的核心工具、Auto-review 或沙箱包，因此不会走“只发送 Auto-review 原始理由或沙箱 justification”的 Host 优化。
- 文本会发送给官方翻译设置中选择的服务：Bing、Google 或选定模型。理由可能包含私有路径或命令细节；选择模型时，未命中缓存的翻译会产生独立的模型请求与费用。
- 译文只读展示，不进入主对话的模型上下文，也不改变允许 / 拒绝的结果或审批审计事件。缓存沿用官方 translator 的 `plugin:translator/*` 记录并写入当前 Session。
- 已知界面限制：官方 0.4.0-rc.1 的翻译设置页隐私文案仍只针对思考内容；新增翻译按钮的隐私说明目前放在原生 `title` 提示中，鼠标悬停可读，但触屏及部分键盘 / 读屏场景无法稳定获取。首次使用前请先阅读上面的数据发送说明；本插件未改写官方设置页。

## 停用、更新与移除

- 关闭或移除 **审批理由翻译** bundle 后，官方审批卡片界面恢复，官方翻译设置与思考翻译 UI 保留。请只操作顶层的 **审批理由翻译**（停用 / 移除）；插件详情中列出的两个包含组件行应保持启用，不要单独停用其中一个：单独关闭卡片行时官方卡片不会自动恢复，单独关闭翻译行时卡片上将没有翻译入口。
- 非官方插件不会自动更新。发布新版本后，请在插件页面先移除旧版，再按上面的方式重新安装；本地目录版则更新目录后重新启用。
- 不要在插件管理器里单独安装 `dsh-approval-translation-card` 或 `dsh-approval-translation-ui`：这两个内部组件没有单独发布，已内置在主 npm 包及本仓库中，也不是独立的 bundle。

## 包内容

- `cordis.patch.yml`：唯一的 bundle 补丁；停用官方 `ui-approval` 行并插入两个协作行。
- `packages/card/`：带 `conversation.approval.translate` 子 Slot 的审批卡片 UI 构建。
- `packages/translate-ui/`：只注册审批理由翻译界面、复用官方 `cotTranslation` Remote 的 UI 构建。
- `node_modules/dsh-approval-translation-card/`、`node_modules/dsh-approval-translation-ui/`：与上述 `packages/` 对应且内容相同的组件副本，供 DSH 从本 bundle 目录解析两个插件行。npm 包通过 `bundledDependencies` 携带它们；本仓库也将其作为随包文件版本化。
- `locale/`：bundle 及行的英文、中文元数据；其他界面语言回退到英文。
- `icon.svg`：本插件原创图标；来源与许可见 [NOTICE.md](NOTICE.md) 和 [LICENSE](LICENSE)。

## 版本与发布

- 当前稳定版本与历史版本见 [GitHub Releases](https://github.com/luchiwanzi/dsh-approval-translation/releases) 和 [npm](https://www.npmjs.com/package/dsh-approval-translation)；正式版本使用与根目录 `package.json` 一致的版本号及 `vX.Y.Z` Git tag。
- GitHub Releases 汇总每个版本的安装方式、主要变化和已知限制；DSH 界面安装使用 npm 官方源。

## 社区与反馈

- **问题与功能建议**：请提交到 [Issues](https://github.com/luchiwanzi/dsh-approval-translation/issues)。反馈缺陷时请尽量附上 DSH 版本、插件版本、复现步骤、预期结果与实际结果。
- **使用交流与想法**：欢迎在 [Discussions](https://github.com/luchiwanzi/dsh-approval-translation/discussions) 讨论。
- 提交日志、截图或示例前，请移除 token、私钥、个人路径、审批理由等敏感信息。
- **参与贡献**：请先阅读 [贡献指南](CONTRIBUTING.md)（[English](CONTRIBUTING.en.md)）。外部贡献者可 fork 后发起 Pull Request；维护者也在独立分支修改后提交 PR。`main` 已启用分支保护，所有改动（包括维护者）不能直接推送，必须经 PR 合并，且只有仓库所有者可以合并 PR。合并后根 `package.json` 的版本变化会触发 npm 自动发布。

## 自动发布新版本（维护者）

`.github/workflows/publish-npm.yml` 会在 `main` 上的 `package.json` 发生变化时运行，也可以在 GitHub Actions 页面手动运行。工作流会先校验仓库级 secret `NPM_TOKEN`、检查该版本是否已经存在于 npm，只有**新版本**才会执行 `npm publish --access public --tag latest`；已发布的版本会自动跳过。

发布新版本的步骤：

1. 在 PR 分支中更新根目录 `package.json` 的 `version`（例如 `1.0.0` → `1.0.1`），并在需要时同步文档。
2. 发起 PR，由仓库所有者合并到 `main`。所有改动（包括维护者）都不能直接推送到 `main`；合并后工作流才会按版本变化触发自动发布。
3. 等待 GitHub Actions 的 **Publish npm** 工作流完成，并确认 npm 上出现该版本。
4. 在 GitHub 创建对应版本号的 tag 和 Release（例如 `v1.0.1`），写明安装方式和主要变化。GitHub Release 目前未接入自动化，需要维护者手动创建；npm 上已存在的版本不会被重复发布。
5. 第三方插件不会在 DSH 中自动升级。用户需在插件页面移除旧版本，再输入 `dsh-approval-translation` 重新安装新版本。

一次性配置：在本仓库的 `Settings → Secrets and variables → Actions` 中添加名为 `NPM_TOKEN` 的 repository secret，值是 npm 的 granular access token（对本包有写权限，并启用 **Bypass 2FA**）。GitHub Actions secrets 按仓库隔离，其他仓库（如 `dsh-tunnel`）里的 `NPM_TOKEN` 不能直接复用；需要把该 token 值添加（或重新生成后添加）到本仓库。若 `NPM_TOKEN` 缺失或失效，工作流会失败且不会发布。工作流不运行 `npm install`，因为两个随包组件以已编译形式提交在 `node_modules/` 中。

## 下载量徽章维护

README 顶部的下载量徽章来自 npm 官方下载统计：

- **最近一周**：动态徽章，实时读取 npm 的 `last-week` 接口，自动更新，无需维护。
- **总共下载**：静态 SVG（中文 `badges/total.svg`、英文 `badges/en/total.svg`）。npm 没有历史总量接口，需要手动更新；数据记录在仓库根目录的 `downloads-history.csv`，每次新增一行。

更新方法：在**本仓库根目录**执行以下两条命令（工具路径按本机实际位置替换），查询 npm、写入仓库自己的 `downloads-history.csv` 并重画中英文徽章：

```bash
node <npm-download-badge 工具目录>/bin/npm-dl-badge.mjs dsh-approval-translation --record downloads-history.csv --svg-dir badges --note "手动更新"
node <npm-download-badge 工具目录>/bin/npm-dl-badge.mjs dsh-approval-translation --from-csv downloads-history.csv --svg-dir badges/en --week-label "last week" --total-label "total downloads"
```

命令中的 `--record`、`--from-csv`、`--svg-dir` 均相对于当前目录（即本仓库根目录）；不要先 `cd` 到工具目录再执行，否则会写到工具自己的记录表与徽章。工具还会额外生成 `week.svg`（以及 `badges/en/week.svg`）；本仓库只用两枚 `total.svg`，这两个文件已在 `.gitignore` 中忽略，可删除或保留为未跟踪文件，不要提交。完成后提交本仓库的 `downloads-history.csv`、`badges/total.svg` 与 `badges/en/total.svg`。只改记录表不重画 SVG，徽章数字不会变化。

`badges/` 不进入 npm 包（`package.json` 的 `files` 不包含它，CI 也会拒绝包含 `badges/` 的包），只在 GitHub 仓库中供 README 引用。
