# 贡献指南 · Contributing to DSH Approval Translation

感谢你愿意改进 **审批理由翻译**（`dsh-approval-translation`）。它是 DeepSeek Harness 的非官方社区插件：一个可安装 bundle 内包含两个预编译的协作组件（`dsh-approval-translation-card` 与 `dsh-approval-translation-ui`），通过 `cordis.patch.yml` 停用官方审批卡片行并插入这两行。仓库**没有构建、lint 或测试脚本**，浏览器端代码是编译产物；CI 负责语法检查、版本与随包副本一致性检查，以及 npm 打包内容检查。

本指南说明如何反馈问题、准备本地环境、进行本地检查、必须守住的边界与 PR 流程。提交贡献即表示你同意以 [MIT 许可证](LICENSE) 授权你的贡献；编译产物包含源自 DeepSeek Harness 的 MIT 许可代码，归属见 [NOTICE.md](NOTICE.md)。

**语言 / Language：** 简体中文 · [English](CONTRIBUTING.en.md)

## 目录

- [开始之前](#开始之前)
- [报告问题](#报告问题)
- [开发环境与本地检查](#开发环境与本地检查)
- [仓库结构](#仓库结构)
- [必须守住的边界](#必须守住的边界)
- [手动验证清单](#手动验证清单)
- [改动约定](#改动约定)
- [提交与 Pull Request](#提交与-pull-request)
- [许可证](#许可证)
- [提交前自查](#提交前自查)

## 开始之前

- **小改动**（文档错别字、补充说明、明显的样式或文案修复）可以直接开 PR。
- **较大的改动**（调整审批卡片或翻译界面的交互、修改 Slot 契约、改变翻译请求或缓存逻辑、扩展 DSH 版本支持、调整 bundle 组合方式或打包配置）请先开 Issue 说明使用场景与方案，方向确认后再动手。
- **隐私与安全相关改动**（发送内容、翻译服务选择、缓存范围、键盘焦点与审批按钮行为、审批卡片或翻译界面注入）请在 PR 中写清威胁模型、为什么不会扩大数据发送或误触审批的风险，并在真实 DSH 中验证相关路径。
- **外部贡献者**：fork 后从 `main` 切分支发起 PR。`main` 已启用分支保护，包括维护者在内的所有改动都必须经 PR 合并。

## 报告问题

开 Issue 前请先搜索已有 Issue 或 Discussions。新 Issue 请附上：

- DSH 版本（0.3.x / 0.4.x 的具体版本）、插件版本、操作系统与浏览器环境；
- 官方 **思考过程机器翻译** 组件是否已启用并运行（`translator` 与 `cot-translation` 两行是否显示运行中）；
- 官方翻译设置中选择的服务（Bing / Google / 选定模型）与目标语言；
- 出问题的审批卡片类型（工具审批、Auto-review 或沙箱升权）；
- 复现步骤、期望结果与实际结果，以及问题发生在点击翻译、收起 / 展开、重试还是键盘操作时；
- 脱敏后的报错信息、截图或录屏。

**不要提交以下内容：** 真实审批理由、命令细节、个人路径、token、私钥、完整会话或日志原文。审批理由可能包含私有路径与命令；贴图前请先遮挡。

**不知道怎么写？** 可以让编码助手在本地整理并起草。把下面的提示词复制给能读取终端与仓库的助手，替换尖括号中的内容后发送。

起草 Issue：

```text
我要给 https://github.com/luchiwanzi/dsh-approval-translation 提一个 Bug Issue，请全程用中文帮我收集信息并起草：
1. 记录 DSH 具体版本、插件版本、操作系统与浏览器；官方“思考过程机器翻译”组件是否启用（translator 与 cot-translation 两行状态），以及所选翻译服务（Bing / Google / 模型）与目标语言。
2. 说明出问题的审批卡片类型（工具审批 / Auto-review / 沙箱升权）、点击“翻译审批说明”前后的现象、是否命中缓存、能否重试，以及复现步骤、期望结果与实际结果。
3. 整理截图或日志前先脱敏：移除真实审批理由、命令细节、个人路径、token、私钥与账号信息；不要附完整会话、插件运行数据或日志原文。
4. 到 https://github.com/luchiwanzi/dsh-approval-translation/issues 搜索是否已有同类 Issue。
5. 按「环境 / 问题描述 / 复现步骤 / 期望结果 / 实际结果 / 已尝试的操作 / 脱敏材料」起草正文；不确定的内容写「待补充」，不要编造。
我的问题：<描述现象、报错与大致发生时间；如有截图请贴路径>
```

起草 PR：

```text
我要给 https://github.com/luchiwanzi/dsh-approval-translation 提交 Pull Request。请先阅读仓库根目录的 CONTRIBUTING.md，再帮我完成以下工作，全程用中文：
1. 概括改动解决了什么问题、是否需要先开 Issue，并列出受影响的组件（card / translate-ui / bundle 补丁 / 文档）。
2. 对照「必须守住的边界」逐项自查：仅在点击后翻译、复用官方翻译服务与设置、审批语义与键盘行为、数据发送与隐私、DSH 0.3/0.4 兼容、bundle 组合方式、随包副本与打包内容、NOTICE 与许可证。
3. 检查同步点：根 package.json、packages/card、packages/translate-ui 与两个 node_modules 副本的版本是否一致；根 dependencies 精确版本与 bundledDependencies 是否正确；packages/ 与 node_modules/ 是否逐字节一致；cordis.patch.yml、包名与 client.js 的模块 id 是否对应；README.md 与 README.en.md、locale/zh.json 与 locale/en.json、NOTICE.md 是否需要更新。
4. 执行本地检查并贴出真实结果：语法检查、两处 diff -r、版本与依赖声明检查、npm pack --dry-run；说明在真实 DSH 中的验证情况（DSH 版本、操作系统、官方翻译组件状态，以及点击翻译 / 收起 / 重试 / 键盘焦点 / 允许拒绝按钮）。
5. 不要顺手修改 version（除非这是维护者的发布 PR），不要改 badges/ 与发布工作流，不要提交真实审批理由、个人路径、token 或日志原文。
6. 起草 PR 标题与描述：改动摘要、关联 Issue、行为与隐私影响、验证方式与结果、界面改动的截图占位。
7. 最后检查 diff：没有凭据或敏感信息，也没有与本次改动无关的文件。
我的改动：<描述改了什么、为什么改、关联 Issue 编号（如有）>
```

### 安全漏洞

**不要为安全漏洞开公开 Issue。** 可以开一个**不含任何利用细节**的 Issue，请维护者提供私下沟通渠道。

重点关注的范围包括但不限于：审批卡片中的注入或脚本执行（审批理由、译文、Tooltip 渲染）、未经点击即发送审批理由、发送范围超出当前展示的理由或绕过官方翻译设置、键盘事件误触允许 / 拒绝、翻译缓存跨 Session 泄露、随包组件与发布包内容不一致，以及任何会改变审批结果或审批审计事件的绕过。

## 开发环境与本地检查

需要 **Node.js 24**（与 CI 一致）。运行仓库不需要安装依赖，也没有 `build`、`lint`、`test` 脚本；`node_modules/` 中只有两个随包组件的副本，它们是刻意提交的运行时文件。CI 不执行 `npm install`。

```bash
git clone https://github.com/<你的账号>/dsh-approval-translation.git
cd dsh-approval-translation

# 1. 语法检查（与 CI 相同）
for file in lib/index.js packages/card/lib/*.js packages/translate-ui/lib/*.js; do
  node --check "$file"
done

# 2. 组件与随包副本必须逐字节一致
diff -r packages/card node_modules/dsh-approval-translation-card
diff -r packages/translate-ui node_modules/dsh-approval-translation-ui

# 3. 版本与依赖声明（CI 会检查同样的约束）
node --input-type=module -e "import fs from 'node:fs'; const r=JSON.parse(fs.readFileSync('package.json')); for (const p of ['packages/card','packages/translate-ui','node_modules/dsh-approval-translation-card','node_modules/dsh-approval-translation-ui']) { const q=JSON.parse(fs.readFileSync(p+'/package.json')); if (q.version !== r.version) throw new Error(p+' 的版本 '+q.version+' 与根包 '+r.version+' 不一致'); if (r.dependencies?.[q.name] !== q.version) throw new Error(p+' 的 dependencies pin 不一致'); if (!r.bundledDependencies?.includes(q.name)) throw new Error(q.name+' 未列入 bundledDependencies'); } console.log('版本与依赖声明一致：'+r.version);"

# 4. 检查 npm 包内容
npm pack --dry-run
```

CI 的完整检查脚本在 [`.github/workflows/ci.yml`](.github/workflows/ci.yml)，除了上述内容还会验证：npm 包必须包含 `package.json`、`cordis.patch.yml` 与两个 `node_modules/` 组件的 `package.json` / `lib/client.js`；不得包含 `.github/`、`badges/`、`.gitignore`。

仓库没有自动化测试，**真实 DSH 中的手动验证是 PR 的必要部分**。把整个插件目录放到固定位置，在 DSH 插件管理器的本地安装入口选择该目录即可安装；建议使用隔离的 DSH 实例或 profile，避免影响日常环境。验证前先确认官方 **思考过程机器翻译** 组件已启用并运行。

## 仓库结构

| 路径                                                                                        | 职责                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `package.json`                                                                            | 根包（bundle）元数据：版本、`exports`、`files`、`dsh.bundle.patch`、`engines.dsh`，以及两个内部组件的精确版本依赖与 `bundledDependencies`                                                                                                                              |
| `cordis.patch.yml`                                                                        | 唯一的 bundle 补丁：停用官方 `ui-approval` 行，插入 `approval-card-translation` 与 `approval-reason-translation-ui` 两行（`name` 分别为两个组件的包名）                                                                                                              |
| `lib/index.js`                                                                            | bundle 的入口文件；`apply()` 为空，bundle 通过 `cordis.patch.yml` 组合两个组件，实际能力在两个组件的浏览器端代码中                                                                                                                                                         |
| `packages/card/`                                                                          | 带翻译入口的审批卡片组件（由官方 `@deepseek-ai/dsh-client-ui-approval` 修改而来）：编译产物 `lib/client.js` 与 source map、空的宿主入口 `lib/index.js`、`package.json`、`locale/`、`icon.svg`；注册 `conversation.approval.card` 工厂并声明 `conversation.approval.translate` 子 Slot |
| `packages/translate-ui/`                                                                  | 审批理由翻译界面组件：同样的文件布局与 `dsh.client.inject` 声明；注册 `conversation.approval.translate` 界面，复用官方 `cotTranslation` Remote，按 DSH 版本选择点号 / 冒号服务键，无版本信息时用 `ctx.get` 回退                                                                               |
| `node_modules/dsh-approval-translation-card/`、`node_modules/dsh-approval-translation-ui/` | `node_modules/` 中仅有的两个目录，与 `packages/` 逐字节一致的随包副本（刻意提交到 Git），供 DSH 从 bundle 目录解析两个插件行；npm 包通过 `bundledDependencies` 携带                                                                                                                  |
| `locale/zh.json`、`locale/en.json`                                                         | bundle 的中英文元数据；组件行的元数据在各组件的 `locale/` 下；其他界面语言回退到英文；界面内文案在编译产物的词典中                                                                                                                                                                      |
| `README.md`、`README.en.md`                                                                | 用户文档：特性、安装、DSH 版本兼容性、使用、数据与行为边界、发布说明                                                                                                                                                                                                    |
| `NOTICE.md`、`LICENSE`、`icon.svg`                                                          | 上游代码归属声明、MIT 许可证与原创图标                                                                                                                                                                                                                   |
| `badges/total.svg`、`badges/en/total.svg`                                                  | README 使用的静态下载量徽章，不进入 npm 包                                                                                                                                                                                                             |
| `.github/workflows/ci.yml`、`publish-npm.yml`                                              | CI 检查与版本变化时的 npm 自动发布                                                                                                                                                                                                                   |

## 必须守住的边界

改动涉及以下区域时，先读 README 的「数据与行为边界」、`NOTICE.md` 与相关实现——这些是已经写入用户文档与兼容性说明的约束。

- **只在点击后翻译。** 点击 **翻译审批说明** 之前不得发送任何翻译请求，也不得自动翻译；原文始终保留，译文只读展示。不要加入自动预翻译、打开卡片即请求或后台补全译文的行为。
- **复用官方翻译能力。** 不新增翻译服务、Typert 定义或独立设置页；继续使用官方 **思考过程机器翻译** 的 `cotTranslation` Remote、目标语言设置、缓存（当前 Session 的 `plugin:translator/*` 记录）与请求边界。官方组件被停用时，卡片上的翻译入口必须保持隐藏（子 Slot 回退为空），不能出现可点击但必定报错的入口。
- **不改变审批语义与键盘行为。** 翻译进行中、失败或成功后，允许 / 拒绝按钮保持可用；译文不进入主对话的模型上下文，不改变允许 / 拒绝结果或审批审计事件。焦点位于翻译区域时，`Enter` / `Escape` 不得触发审批；翻译、收起或重试后焦点留在译文区域；成功译文以 `role="status"` 播报。
- **数据发送范围最小且说明一致。** 只发送审批卡片当前展示的审批理由，发送到官方翻译设置中选择的服务（Bing、Google 或选定模型）；不要额外发送完整会话、工具参数、环境变量或原始审批对象。选择模型且未命中缓存会产生独立模型请求与费用。隐私说明必须与真实发送行为一致；新增翻译按钮的隐私说明目前放在原生 `title` 提示中，这一已知限制已写入 README，若改动必须同步文档。
- **DSH 版本兼容逻辑不能想当然。** 0.3.x 的 Remote 服务键为 `remote.${namespace}`（点号），0.4.x 为 `remote:${namespace}`（冒号），由 `window.__DSH_BOOT__.release.version` 选择；宿主未提供版本时回退到 `ctx.get` 探测可用服务名。改动注入逻辑必须同时验证 0.3.x 与 0.4.x；`engines.dsh` 与 README 兼容性表格只写实机验证过的版本，未验证的版本不要标成“通过”。0.2.x 不支持。
- **只通过 bundle 组合替换界面。** 不修改 DSH 核心工具、Auto-review 或沙箱包；唯一补丁是 `cordis.patch.yml`，停用官方 `ui-approval` 行并插入两个协作行。两个内部组件不单独发布、不是独立 bundle，用户只应操作顶层 **审批理由翻译**（停用 / 移除）。
- **随包副本与打包内容必须一致。** `packages/*` 与 `node_modules/dsh-approval-translation-*` 必须逐字节一致（CI `diff -r` 会拦截）；根包与两个组件及两个随包副本的 5 个 `package.json` 版本必须一致，根 `dependencies` 的精确版本等于组件版本并列入 `bundledDependencies`。npm 包必须包含两个组件的 `package.json` 与 `lib/client.js`，且不得包含 `.github/`、`badges/`、`.gitignore`。
- **来源与归属不能删。** 两个组件的 `lib/client.js`（及 source map）是基于 DeepSeek Harness 包修改的编译产物，按 MIT 许可使用，归属记录在 `NOTICE.md`。改动这些文件时同步更新 `NOTICE.md` 中的来源说明并保留许可证声明；不要移除版权与来源信息，也不要把不兼容许可的代码混入本仓库。

## 手动验证清单

仓库没有自动化测试，PR 描述中请记录你在真实 DSH 中验证过的场景、DSH 版本与操作系统。

- 前置：使用隔离的真实 DSH 实例；官方 **思考过程机器翻译** 已启用，`translator` 与 `cot-translation` 两行运行中；插件已启用且页面没有“部分插件未同步”。
- 触发一条带理由的审批（工具审批、Auto-review 或沙箱升权），确认标题下方出现 **翻译审批说明**；点击前不发送翻译请求。
- 点击后译文显示在原文下方，原文仍可见；再次点击可收起，重新展开命中缓存、不新增请求。
- 模拟翻译失败：显示失败说明与 **重试**，重试可重新发起；翻译进行中、失败或成功后，允许 / 拒绝按钮都保持可用。
- 键盘与读屏：焦点在翻译区域时按 `Enter` / `Escape` 不触发审批；翻译、收起或重试后焦点留在译文区域；成功译文通过 `role="status"` 播报。
- 停用官方翻译组件后打开审批卡片：翻译入口隐藏，不出现可点击但报错的按钮。
- 停用顶层 **审批理由翻译**：官方审批卡片恢复，官方翻译设置与思考翻译 UI 保留。
- 涉及 DSH 版本判定或 Remote 注入时，至少分别验证一个 0.3.x 与一个 0.4.x 版本。

## 改动约定

1. **五处版本一起改。** 根 `package.json`、`packages/card/package.json`、`packages/translate-ui/package.json` 与两个 `node_modules/` 副本必须保持同一版本；根 `dependencies` 的精确版本与 `bundledDependencies` 同步修改（CI 校验）。功能或修复 PR 不要顺手改版本号；发布由维护者按 README「自动发布新版本」在 `release/*` 分支统一修改并合并，合并后才会触发 npm 发布。
2. **两套副本一起改。** 修改 `packages/card` 或 `packages/translate-ui` 后，把整个目录同步到对应的 `node_modules/dsh-approval-translation-*`（或反向覆盖），再用 `diff -r` 确认完全一致。
3. **包名、模块 id 与补丁保持一致。** `client.js` 的 `__ModuleLoader__.load({ id })`、组件 `package.json` 的 `name`、`cordis.patch.yml` 中插入行的 `name` 必须互相对应；Slot 名 `conversation.approval.translate` 是卡片与翻译界面之间的契约，改名会静默破坏翻译入口。
4. **编译产物与 source map 成对更新。** 仓库不包含构建脚本与上游 DSH 源码；浏览器端改动以编译产物提交，需同时更新 `lib/client.js` 与 `lib/client.js.map`，并在 PR 中说明编译方式、上游包与版本。不要只改其中一份。
5. **文档与元数据同步。** 用户可见变化同时更新 `README.md` 与 `README.en.md`（特性、使用、数据与行为边界、包内容、DSH 兼容性）；元数据文案更新根 `locale/zh.json`、`locale/en.json` 与对应组件的 `locale/*.json`；界面内文案在编译产物的中英文词典中同步。README 必须与实际行为、隐私说明和已验证版本一致。
6. **依赖从简。** 运行时依赖只有两个同版本的内部组件；CI 不执行 `npm install`，两个组件以已编译文件提交在 `node_modules/` 并随包发布。不要引入需要安装步骤的第三方依赖；确需变动时先开 Issue 讨论许可证、打包体积与离线可安装性。
7. **不删归属、不进敏感信息。** 不修改 `LICENSE` 与 `NOTICE.md` 中的版权与来源说明（上游文件变化时同步补充）；PR 中不要包含真实审批理由、token、私钥、个人路径、会话日志或未脱敏截图。
8. **不要顺手改徽章与发布配置。** `badges/`、README 顶部徽章、`.github/workflows/*` 与 `NPM_TOKEN` 相关配置由维护者管理；除非改动目的就是它们，否则不要一并修改。


## 提交与 Pull Request

- 从你 fork 的 `main` 切出分支，目标分支为 `main`。分支名建议 `<类型>/<简短描述>`，例如 `fix/translation-retry`、`feat/dsh-0.4.2-compat`、`docs/contributing`、`release/v1.1.2`。
- 一个 PR 聚焦一个主题，不要把重构、格式调整与行为改动混在一起。
- 提交信息写清改了什么、为什么；仓库历史使用 `feat:`、`fix:`、`docs:`、`ci:`、`build:`、`chore(release):` 这类前缀，提交时请保持一致。
- PR 描述请包含：
  - 关联 Issue（如 `Fixes #12`）；
  - 改动摘要，以及行为、隐私或安全影响；
  - 实际运行过的检查与结果，在真实 DSH 中验证过的版本、操作系统与场景；
  - 界面改动的截图或录屏；
  - 若改动了组件内容，确认 `packages/` 与 `node_modules/` 副本一致。
- CI 会在每个 PR 上运行，需要在 Ubuntu、Node 24 下通过语法检查、版本与副本一致性检查及 npm 打包内容检查。评审期间请及时回应意见并 rebase 解决冲突。
- 合并后以 merge commit 进入 `main`。如果根 `package.json` 的版本发生变化，`Publish npm` 工作流会校验 `NPM_TOKEN`、检查该版本是否已存在于 npm，并只对**新版本**执行 `npm publish`；版本号未变化的合并不会发布。GitHub tag 与 Release 由维护者手动创建，第三方插件不会在 DSH 中自动升级。

## 许可证

本项目源码采用 [MIT 许可证](LICENSE)，npm 包与仓库同源同许可。`packages/card/lib/client.js` 与 `packages/translate-ui/lib/client.js` 是基于 DeepSeek Harness 包修改的编译产物，按 MIT 许可使用，具体来源与修改范围见 [NOTICE.md](NOTICE.md)。提交贡献即视为你同意以 MIT 许可授权你的贡献。

本插件是非官方社区插件，不是 DeepSeek 的发行版本；请保留 `LICENSE` 与 `NOTICE.md` 中的版权和来源声明。

---

## 提交前自查

- [ ] `node --check` 覆盖 `lib/index.js` 与两个组件的 `lib/*.js`，全部通过
- [ ] `diff -r packages/card node_modules/dsh-approval-translation-card` 与 `diff -r packages/translate-ui node_modules/dsh-approval-translation-ui` 均无输出
- [ ] 5 个 `package.json` 版本一致，根 `dependencies` 精确版本与 `bundledDependencies` 正确
- [ ] `npm pack --dry-run` 内容符合预期，没有 `.github/`、`badges/`、`.gitignore`
- [ ] 已在真实 DSH 中验证：点击翻译、收起 / 展开缓存、失败重试、允许 / 拒绝按钮、键盘焦点与 `role="status"`；涉及兼容性改动时覆盖 0.3.x 与 0.4.x
- [ ] `README.md` 与 `README.en.md`、`locale/*.json`、`NOTICE.md` 与兼容性说明已按需同步
- [ ] 没有顺手修改 `version`（除非是维护者的发布 PR）、`badges/` 或无关工作流
- [ ] 没有提交真实审批理由、命令细节、个人路径、token、私钥或未脱敏日志
- [ ] 没有削弱按需翻译、审批语义、数据发送范围与 DSH 兼容性等边界
