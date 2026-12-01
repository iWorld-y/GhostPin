# Changelog

## Unreleased

### Added

- 任务支持单组归属，内置组为 `默认`。新增必须指定 `--group`，查询和修改支持按组操作。
- 卡片标题行右侧依次显示优先级和组别，标记整体右对齐。组名最多显示三个汉字的文本宽度，超出部分单行尾部省略，完整组名仍保存在任务中。

### Changed

- 任务 ID 改为从 `10000` 开始的递增整数，各组共用序列，删除任务后不复用。CLI ID 参数及 JSON 的 `id` 同步改为整数。
- 任务存储升级为版本化文档，任务与下一编号在文件锁内一起提交，状态和提醒回写保留其他进程的最新修改。

### Migration

- 升级前退出旧 App 和 CLI，并一起更新应用与随包 CLI。全部历史任务（含已完成）首次成功访问时迁入 `默认`，原始数组保存在同目录 `todos.v1.backup.json`。
- 旧 UUID 不再接受为操作参数，旧程序不能读取新文档。回退说明见 `docs/task-storage.md`；原始备份不包含升级后的新增和修改。

## v1.5.0 - 2026-12-01

### Added

- macOS HUD 在交互模式下支持拖动任务。四象限视图可跨象限调整重要度和紧迫度，单列视图可在 Todo 和 Doing 之间切换。
- 今天到期或已逾期的任务拖到右侧不紧急象限时会显示原因。单列拖动期间会显示 Todo 和 Doing 落点，空分区也可以接收任务。

### Fixed

- 任务卡片的文字和状态按钮与拖动手柄垂直居中。优先级和组别标记仍与标题第一行对齐。

## v1.4.0 - 2026-11-25

### Changed

- macOS 任务优先级模型升级为正交双轴（`important` 重要度与 `urgent` 紧迫度），替代原有线性三档 `priority`（`high / medium / low`）。保留可选截止时间 `dueAt`，已逾期或本地当天到期的任务在投影与展示层自动视为紧急，不改写存储中的 `urgent`。
- 统一四象限与单列排序投影：同状态（Doing 在 Todo 前）内按有效象限 `Q1（重要·紧急）→ Q2（重要·不紧急）→ Q3（一般·紧急）→ Q4（一般·不紧急）`、截止时间升序与创建时间倒序排列；取消原有「已逾期任务全局沉底」规则。
- macOS HUD 任务卡片标记由 `高 / 中 / 低` 升级为四档有效象限标记（`急重 / 重要 / 紧急 / 稍后`），继续位于组别标记左侧并整体右对齐。
- `ghostpin-cli add` 强制显式传入 `--group`、`--important <true|false>` 与 `--urgent <true|false>`，`update` 支持独立修改 `--important` 与 `--urgent`，移除 `--priority`；JSON 输出以布尔字段 `important`、`urgent` 替代 `priority`，随包 Agent Skill 同步更新。

### Migration

- macOS 任务存储升级至 `schemaVersion: 3`。升级前请退出旧版 GhostPin App 与 CLI，安装新版本后执行 `/Applications/GhostPin.app/Contents/MacOS/ghostpin-cli init --json` 同步本地 Skill。
- 首次成功访问旧版 v2 文档时自动备份原始字节至 `todos.v2.backup.json` 并迁移至 v3（旧 `high` 映为 `important: true`，`medium`/`low`/缺失/`null` 映为 `important: false`，`urgent` 初始为 `false`，完整保留任务 ID、组别与 `nextID`）；旧 v1 UUID 数组亦支持经 `todos.v1.backup.json` 直接升级至 v3。
- 本次发布仅涉及 macOS，当前 Windows 端暂不支持读取 v3 文档；详细迁移与回退边界见 `docs/task-storage.md`。

## v1.3.0 - 2026-11-19

### Added

- macOS 桌面待办在交互模式下支持单列和四象限两种视图。四象限按优先级和截止日期归类，展示所选范围内的全部未完成任务。
- 从四象限点「单列」或切到穿透模式，列表都会收向当前屏幕较近的左侧或右侧。切回交互模式会恢复上次选择的视图；如果上次是四象限，窗口也会恢复到收起前的位置和大小。重启应用后仍会记住视图选择。

## v1.2.2 - 2026-10-20

### Changed

- GitHub Release 发布成功后，自动将同版本的发布说明和 macOS DMG 同步到 Gitee。
- Gitee 同步以 GitHub 为准，校验标签提交和附件 SHA-256，支持中断后重试；同步失败时保留已发布的 GitHub Release。

## v1.1.0 - 2026-08-20

### Added

- 新增 Windows 原生版本，使用 Rust/windows-rs、Win32 与 Direct2D 实现桌面幽灵 HUD、托盘菜单和设置窗口。
- Windows HUD 支持穿透/交互模式、任务状态推进、显示范围与屏幕位置设置，以及可选全局快捷键。
- GitHub Release 同时提供 macOS DMG 与 Windows x64 单文件 EXE，可直接下载运行。

### Changed

- `make build`、`make test`、`make package` 等现有入口会自动识别 macOS 与 Windows 平台。
- 设置页面与 HUD 的基础交互、色调和托盘图标在 macOS 与 Windows 间保持一致。

## v1.0.2 - 2026-08-18

### Changed

- 全部 SwiftPM 目标切换为 Swift 6 语言模式，并保持完整并发安全检查。
- 明确 App、窗口、提醒与快捷键回调的 MainActor 边界，移除 CLI 共享日期格式化器；现有 CLI、HUD、通知与数据格式保持不变。
- 刷新仓库 Agent 指引，补充 Swift 6 构建约束与当前项目边界。

## v1.0.1 - 2026-08-18

### Added

- 可选交互模式全局快捷键（默认关闭）：在设置「高级」页打开开关并录制快捷键（Command/Option/Control/Shift 修饰键组合或 F1–F20 功能键），在穿透与交互模式之间快速切换。
- 快捷键保存前执行 macOS 系统快捷键预检；已知系统冲突或注册失败会阻止保存并提示，第三方软件的快捷键冲突无法完全自动检测。
- 设置「高级」页点击「当前快捷键」行即可开始录制（Esc 取消），并提供清除按钮删除已保存的快捷键配置。
- 设置窗口打开期间，应用临时以常规形态出现在 Cmd+Tab 应用切换器与调度中心（含应用图标）；关闭设置后恢复无 Dock 图标的菜单栏常驻形态。

### Changed

- 设置页由单一表单调整为「HUD」与「高级」两个 Tab，原有 HUD 与登录启动设置行为不变。
- README 与架构说明更新为「全局快捷键可选、默认关闭」；Carbon 链接恢复，仅用于该单一快捷键注册。

## v1.0.0 - 2026-08-17

### Changed

- CLI 补齐优先级、截止日期和描述的新增与修改，并为根命令及每条子命令提供 `-h` / `--help`。
- Agent 任务操作统一使用已安装应用内的 CLI Skill 和完整路径。
- 产品更名为 GhostPin：App、CLI、Skill、DMG 和当前使用说明统一采用 GhostPin 名称。
- CLI 更名为 `ghostpin-cli`，旧的 `todopin-cli` 不再随 App 分发；完整路径为 `/Applications/GhostPin.app/Contents/MacOS/ghostpin-cli`。
- 首次升级时将 `~/Library/Application Support/TodoPin/todos.json` 迁移到 `~/Library/Application Support/GhostPin/todos.json`，保留旧文件作为回退快照；新文件创建后不再双写。

### Migration

- 升级前退出旧 TodoPin.app 并将其从 `/Applications` 移除，再安装 GhostPin.app，避免两个版本同时运行。
- 若需要回退，先停止 App 并备份两个目录中的 `todos.json`，确认要回退的数据后再手动复制；GhostPin 的新任务不会自动写回旧目录。

## v0.0.1 - 2026-08-13

Agent native 版发布:任务的新增、修改、删除全部通过 MCP 完成,应用退化为纯展示壳(桌面幽灵 HUD + 托盘 + 本地通知)。

### Added

- Agent native 设计理念:所有写操作收敛到 MCP Server(`todopin-cli mcp`),App 仅负责展示与通知。
- 托盘原生菜单:未完成数量徽标、显示/隐藏桌面便签、交互模式开关、设置、退出。
- HUD「勾选完成」作为唯一 UI 写入口,其余操作走 MCP。
- 一键发布脚本 `script/release.sh` + `script/VERSION` 版本号管理(`TodoPin-<版本>.dmg`)。

### Changed

- 幽灵 HUD 退化为只读展示:标题、优先级、截止时间、描述、过期删除线。
- 穿透/交互模式切换从全局快捷键改为托盘「交互模式」开关。
- 托盘图标改用 SF Symbol 大头针(`mappin.circle.fill`),菜单栏模板化环境稳定显示。
- 设置页仅保留 HUD 展示参数与登录启动。

### Removed

- 语音录入全套:whisper.cpp 依赖、语音快捷键、语音语言与模型下载(含 `script/fetch_models.sh`)。
- 每日汇总:`DailySummary`/`SummaryStore`/21:30 汇总通知。
- 来源标记:`TodoSource` 与 `TodoItem.source` 字段(CLI/MCP JSON 输出 11→10 字段,旧数据零迁移)。
- 全部 UI 操作入口:文本快速录入面板、中文时间解析、菜单栏任务面板、HUD 编辑交互。
- 全局快捷键系统:`HotKeyService`/`HotKeyShortcut`/Carbon 注册。
- 每小时未完成提醒(`ReminderPolicy`/`ReminderSettings`)。

## v0.1.0 - 2026-06-14

Initial open source release of TodoPin.

### Added

- Local-first macOS menu bar todo app built with SwiftUI and Swift Package Manager.
- Quick text capture with editable todos and reminder time parsing.
- Optional local voice capture through whisper.cpp.
- Separate global shortcuts for text quick-add and voice capture.
- Desktop sticky notes with a quieter inactive visual state.
- Local JSON storage under Application Support.
- Local macOS notifications for reminders and unfinished todos.
- Settings for shortcuts, voice model installation, launch at login, and desktop note behavior.
- DMG packaging script with optional model bundling.

### Privacy

- No cloud sync, account system, analytics, or telemetry.
- Voice input works locally when the optional model is installed.
- The release DMG does not bundle the speech model by default.
