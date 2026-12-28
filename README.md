# 审批理由翻译

在 DSH 的审批卡片上按需翻译审批理由。安装后在插件列表中显示为 **审批理由翻译**，它由一个可安装 bundle 和其中两个协作插件行组成：带翻译入口的审批卡片、审批理由翻译界面。本插件是非官方社区插件。

在审批卡片标题下方点击 **翻译审批说明**，译文会显示在原文下方；原文始终保留。再次点击可收起译文并重新展开，命中原有缓存。翻译失败时会显示失败说明与 **重试**。该能力复用官方“思考过程机器翻译”的翻译服务、设置和缓存。

## 安装

- **npm（推荐）**：在 DSH 的 **插件** 页面点击 **添加插件**，安装源选择 **npm 官方源**，输入 `dsh-approval-translation` 并点击安装。也可以在可使用 `plugin_manager` 的会话中安装该包名。
- **本地目录**：从本仓库克隆，或下载仓库的 ZIP 并解压，把整个插件目录放到固定位置，然后在 DSH 插件管理器的本地安装入口选择该目录。安装无需构建步骤。
- npm 包与本仓库都已包含两个编译好的内部组件（npm 包通过 `bundledDependencies` 内置），无需单独安装它们。

## 前置条件

- DeepSeek Harness 0.4.0-rc.1。`package.json` 的 `engines.dsh` 为 `^0.4.0-rc.1`；其他 DSH 版本未实测。
- 官方 **思考过程机器翻译** 组件已启用并正常运行（`@deepseek-ai/dsh-experimental-cot-translation-bundle`；其中 `translator` 和 `cot-translation` 两行显示“运行中”）。

本插件不重复注册翻译服务或 Typert 定义；它只替换审批卡片界面，并增加审批理由翻译入口。如果官方翻译组件被停用，审批卡片上的翻译入口会暂时不显示（子 Slot 回退为空），不会出现一个可点击但必定报错的入口；请先启用它。翻译服务与目标语言在官方 **思考过程机器翻译** 的设置中调整。

## 使用

1. 在 DSH 的 **插件** 页面确认 **审批理由翻译** 已启用，并且页面没有“部分插件未同步”。
2. 触发一条带理由的审批请求（工具审批、Auto-review 或沙箱升权），审批卡片标题下方会出现 **翻译审批说明**。
3. 点击后，译文显示在原文下方，可点击 **收起译文** 隐藏；再次展开不会重复请求。失败时点击 **重试**。
4. 翻译进行中、失败或成功后，允许 / 拒绝按钮保持可用。焦点位于翻译区域时，`Enter` / `Escape` 不会触发审批操作；翻译、收起或重试后焦点留在译文区域，成功译文以 `role="status"` 播报。

## 数据与行为边界

- 只有点击翻译按钮后才发送翻译请求；点击前不发起请求，也不自动翻译。
- 发送的内容是审批卡片当前展示的审批理由。本插件没有修改 DSH 0.4.0-rc.1 的核心工具、Auto-review 或沙箱包，因此不会走“只发送 Auto-review 原始理由或沙箱 justification”的 Host 优化。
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

## English summary

Approval reason translation is one installable DSH bundle that replaces the shipped approval card with a translation-aware card and adds an approval-reason translation UI. Install it by entering `dsh-approval-translation` in the DSH Add plugin dialog with the official npm registry selected, or install the repository directory locally. Click **Translate approval reason** on an approval card to translate the reason on demand while the original stays visible. It reuses the official reasoning translation service, settings, and cache, so the official translation component must be enabled; when it is off, the translation entry is not shown. The reason is sent only after the click, to the service selected in the official settings; the plugin does not change the approval outcome or the model's conversation context. On DSH 0.4.0-rc.1 it translates the displayed reason because core tool, Auto-review, and sandbox packages are not modified. Disable or remove the top-level bundle, not either contained component row. The two internal components are bundled in the npm package and are not published separately. English and Chinese metadata are included; other UI locales fall back to English.
