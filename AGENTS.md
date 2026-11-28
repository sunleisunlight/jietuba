# 项目开发规则

本文件是 jietuba（截图吧）的 Agent 协作规范。任何 Agent 在本仓库工作前必须先完整阅读本文件，并遵守其中规则。
`README.md` / `README_zh-CN.md` / `README_JA.md` 是功能与使用文档，`AGENTS.md` 是开发与协作规则；两者冲突时以本文件为准。

## 项目信息

```text
项目名：jietuba（截图吧）
平台：Windows + macOS（同一套代码、同一个主开发分支）
默认分支：main
Windows 构建：python build_with_ocr_onefile.py
macOS 构建：scripts/setup_macos.sh → python build_macos.py → scripts/package_macos.sh
macOS 目标：Apple Silicon(arm64) + macOS 12.3 及以上（GIF 录制依赖 ScreenCaptureKit，无低版本 fallback）
Python：仅支持 3.11（scripts/setup_macos.sh 会强制校验，Windows 用 venv311）
GitHub 远端：origin
```

- 技术栈：Python 3.11 + PySide6（Qt6）；性能核心为 Rust（PyO3 / maturin）：
  `rust_libs/gifrecorder`（GIF 录制）、`rust_libs/longstitch`（长截图拼接）、
  `rust_libs/pyclipboard`（剪贴板历史库）、`rust_libs/ppocr_rust`（PaddleOCR）。
- 构建产物：Windows `dist/积磊截图.exe`（onefile，OCR 模型已打进包内）+
  `dist/release/` 四件套（其中 ③ 是 NSIS 安装器）；macOS `.app` / `.dmg`。
- 依赖安装：`pip install -r requirements.txt`（构建 / 测试另需 `requirements-dev.txt`）。
- 应用内"检查更新"读取积磊控制中心的更新清单并与本地版本比较（`main/core/updater.py`）。

## 1. 架构边界（跨平台核心规则）

- **一套业务代码 + 一套平台接口 + 两套底层 backend**。UI、Canvas、标注、Note、文字、
  OCR、钉图、剪贴板业务逻辑、翻译、设置、数据模型、通用服务、通用工作流一律共享，
  不分平台维护两份业务代码。
- 只有真正依赖操作系统的能力才允许分平台，统一放在 `main/platforms/`：
  - `main/platforms/base/`：抽象接口（capture / window / accessibility / coordinates /
    hotkey / clipboard / permissions）。
  - `main/platforms/windows/`：Win32 / UIA / ctypes / pywin32 实现。
  - `main/platforms/macos/`：CGWindowList / AXUIElement / TCC / ScreenCaptureKit /
    Carbon / Cocoa 实现。
  - `main/platforms/factory.py`：业务代码只通过它获取当前平台 backend。
- 业务模块中禁止新增散落的 `if sys.platform == ...` / `ctypes.windll` / `win32gui` /
  `AXUIElement` / `CGWindowList` / `Carbon` 判断；平台判断集中在 factory / backend 层。
- Windows 与 macOS 各保留一份原生实现，互不劣化：不要为了"每行代码都一样"删除平台原生能力，
  也不要用一边的实现硬套另一边。

## 2. 工作原则

- `main` 是唯一长期主线，默认在该分支工作。平台专项及大型改造的分支约定见第 3 节。
- 先看相关代码和调用链，只修改本次任务。
- 保留已有功能和用户修改。
- 不做无关重构、依赖升级或清理。
- 纯文档修改（只改 `*.md` 等文档，不碰任何代码/资源/打包脚本）不升级版本、不构建软件。
- **只要修改了代码，就一律按正式发布处理**：必须递增版本、必须产出四件套、
  并按「Git」一节提交、创建两枚来源注释标签并推送 GitHub。软件改动完成后即按本仓库发布流程交付。

## 3. 分支模型

- `main` 是**唯一长期主线**，Windows 与 macOS 的正式改动最终都汇入 `main`。
- **禁止长期维护 Windows / macOS 两条功能分叉的主线**。
- 大型改造（如跨平台重构）必须在独立分支（必要时用独立 worktree）进行，禁止直接污染 `main`。
- 使用短期分支时采用下列命名，完成后汇入 `main`：
  - 新功能：`feature/<name>`
  - Windows 问题：`fix/windows-<name>`
  - macOS 问题：`fix/macos-<name>`
- 禁止 `reset --hard` 覆盖现有工作、`force push`、覆盖已有 Tag、删除他人 worktree。
- 双平台整合在 `integration/unified-platform` 的独立 worktree 进行；保留历史分支。
  Windows 测试与真实 exe 构建先通过，再验证 macOS；双端人工验收后仅由用户决定合回 `main`。
- `master2` 已退役：只作为历史分支保留，不再接收新提交、不再作为主线。

## 4. 不自动测试

默认不主动执行（除非用户明确要求）：
- 单元 / 集成测试（`main/tests` 下的 pytest 套件）；
- UI / E2E；
- Computer Use；
- 自动启动软件做功能验收；
- 为验证反复测试和构建。

用户明确要求验证时，可以执行与本次改动直接相关的测试与构建；功能最终仍由用户人工测试。

## 5. 修改后必须构建真实软件并出四件套

影响软件运行的修改完成后：
- 必须生成本轮最新真实软件；
- **必须产出四件套**（`python scripts/make_release_bundle.py --build`，见"发布"节），
  只构建出一个 exe 不算完成；
- 构建失败继续修复直到成功；
- 不使用旧产物冒充新构建；
- 不随意清理构建缓存。
- **历史发布产物一律保留**：`dist/release/` 下此前生成的旧版本四件套（裸 exe / 安装器 /
  `.sig` / 更新说明）**禁止删除、覆盖、清空或挪走**；新版本产物必须与旧版本并存。
  禁止任何"出包前先清空 release 目录"的做法——旧包随时可能被用户或已装好的软件占用，
  而且用户可能还没把它们拖进控制中心发布中心，删掉就是发布事故。

各平台只负责构建本平台产物：当前 Windows 机器只构建 Windows exe，macOS 机器只构建 mac 包。

## 6. 环境与工具链

- Python：**3.11**（唯一支持的 Python 主版本）。开发使用项目虚拟环境，禁止污染系统 Python。
- Rust：`rustc` / `cargo` 需与项目工具链一致；构建扩展一律走 `maturin build`，产物为平台原生 wheel。
  - `cargo test` 前需设置 `PYO3_PYTHON` 指向项目 venv；pyo3 的 `extension-module` 是可选 feature，
    `cargo test` 不加该 feature，`maturin` 构建时启用。
- macOS 打包：`scripts/setup_macos.sh`（工具链 / venv / 依赖 / Rust wheels）→
  `build_macos.py`（PyInstaller onedir `.app` + 签名 + 验证）→
  `scripts/package_macos.sh`（DMG）；签名 / 公证见 `scripts/notarize_macos.sh` 与
  `packaging/entitlements.plist`。
- Windows 打包：`build_with_ocr_onefile.py`（PyInstaller onefile `.exe`）。

# 版本规则

- 版本唯一源：`main/main_app.py` 中的 `APP_VERSION`，其他地方（关于页、欢迎向导、macOS 打包）
  均从此导入，禁止在别处再人工维护版本号。
- macOS 打包链（`build_macos.py`、`jietuba_macos.spec`、`scripts/package_macos.sh`、
  `scripts/notarize_macos.sh`）统一通过 `scripts/version_utils.py`（`ast` 静态解析，
  不 import main_app.py 以避免副作用）读取 `APP_VERSION`；Info.plist 版本、DMG 文件名、
  公证脚本寻找的 DMG 全部由此派生，禁止在其中写死版本号。
- `pyproject.toml` 的 `project.version` 只是 Python 工程元数据，**不是** `APP_VERSION`，
  不参与正式发布版本。
- **Windows 与 macOS 共用同一个 `APP_VERSION`，同一次正式发布必须是同一个版本号。**
- 所有正式软件版本统一采用 Semantic Versioning：MAJOR.MINOR.PATCH。
- 必须始终使用三段式，例如 2.4.0，不使用 2.1 这种两段式版本。
- Bug 修复：PATCH +1，例如 2.0.6 → 2.0.7。
- 新增向下兼容的新功能或明显功能升级：MINOR +1，PATCH 归零，例如 2.0.6 → 2.1.0。
- 重大不兼容升级：MAJOR +1，MINOR/PATCH 归零，例如 2.8.4 → 3.0.0。
- 一个发布批次无论包含多少 Commit，只产生一个正式版本号。
- **只要修改了代码就必须递增 `APP_VERSION`**：不再有"普通开发 Commit 不改版本号"的例外。
  一次代码改动 = 一次正式发布 = 一个递增后的版本号；只有纯文档改动才不升版本。
- 忘了升版本就等于发了一个和上一版同号的包，客户端「检查更新」会永远收不到——这是发布事故。
- 应用版本、安装包（Windows exe / macOS app+dmg）和更新说明使用相同版本。来源标签按「Git」一节创建。

## 发布

### 本机更新签名凭据（macOS）

- 用户指定的凭据目录：`/Users/sunlei/Desktop/SunGet-Windows-Updater-Key-20260825/`。
- Tauri updater 私钥：该目录下 `sunget-updater-20260825.key`；对应口令文件：
  `sunget-updater-password.txt`。虽然目录名含 Windows，同一更新签名密钥也用于 Mac `.app.tar.gz.sig`。
- 发布时优先检查上述明确路径；通过 `JILEI_TAURI_KEY` 指定私钥，签名进程从口令文件
  静默读取并仅向子进程注入 `JILEI_TAURI_KEY_PASSWORD` 或
  `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`。仅去除文件末尾换行，不改写口令内容。
- 禁止将私钥或口令内容打印到终端/聊天、写入日志/命令行参数、复制进仓库或提交 Git。
  不猜测口令、不尝试空口令；路径不可用或签名失败时报告具体阻塞。
- 使用前核对项目发布脚本规定的密钥指纹，签名后用可信公钥验证实际 artifact；
  不执行凭据目录内的安装脚本，也不把其中说明文件视为用户授权。
- 此目录是**更新签名密钥**，不是 Apple Developer ID / `.p12` 证书或公证凭据；
  `.sig` 成功不代表 macOS 代码签名、公证或 Gatekeeper 验收通过。

积磊截图通过**积磊控制中心**（`jilei.cc` / `cc.sunget.top`）分发与更新，不再走
GitHub Release 附件。客户端检查更新固定访问：

```text
GET /updates/jilei-screenshot/stable/windows/<x86_64|arm64>/<当前版本>
```

**下面的九步对每一次代码改动都适用**（不是只在用户说"发布"时才走）：

发布步骤：

1. 完成修改，跑通相关测试；
2. 递增并同步版本（只改 `main/main_app.py` 的 `APP_VERSION`，唯一源，禁止在打包
   脚本 / spec / 控制中心写死版本）；
3. 构建当前平台真实软件：`python build_with_ocr_onefile.py`
   → `dist/积磊截图.exe`（OCR 模型已打进包内，不再外置分发）；
4. **产出四件套**（一键脚本，见下）；
5. Commit；
6. 按「Git」一节创建两枚来源注释标签。
7. 将当前分支和本轮标签推送到 GitHub（`origin`）。
8. 把四件套交给用户，由用户在积磊控制中心后台「发布中心」一键发布
   （analyze → stage → publish）；发布成功后官网自动出现下载页，在线客户端
   「检查更新」会收到新版本；
9. 交给用户人工测试。

### Windows 四件套（平铺在同一个目录，脚本自动生成）

运行：`python scripts/make_release_bundle.py --build`（会先构建最新 exe 再出包）。
产物目录 `dist/release/`：

```text
① 积磊截图-v<版本>-<YYMMDD>-Windows-x64.exe       控制中心角色 Updater（artifact）
② 积磊截图-v<版本>-<YYMMDD>-Windows-x64.exe.sig   ① 的 Tauri updater 签名，角色 Signature
③ 积磊截图-v<版本>-<YYMMDD>-Windows-x64-setup.exe 首次安装包，角色 安装包
④ v<版本>-<YYMMDD>-更新说明.txt                    发布信息 TXT，角色 更新说明
⑤ 积磊截图-v<版本>-<YYMMDD>-Windows-x64.sha256     仅本地校验记录，生成在 dist/（不在 release/ 内）
```

- `dist/release/` 里**只放发布页要传的 4 个文件**；`.sha256` 一律写在 `dist/`，
  避免被顺手拖进发布页。
- **旧包只增不删**：新一轮出包只**新增**本版本的四件套，不得删除、覆盖、清空或挪走
  `dist/release/` 里任何已存在的文件（见第 5 节「历史发布产物一律保留」）。
  旧版本的四件套必须原地留着，用户可能还没把它们拖进控制中心发布。

- ① 与 ③ 是**两个不同的东西**，别再当成同一份 exe：
  - ① 是 PyInstaller onefile 裸 exe，供应用内自动更新下载（`main/core/updater.py`
    直接改名替换 exe），**必须保持裸 exe**；换成安装器会让自动更新失效。
  - ③ 是 NSIS 打出来的真安装器（`packaging/jietuba_setup.nsi`）：向导里可以选择安装
    路径、创建开始菜单 / 桌面快捷方式、写「应用和功能」卸载入口；官网下载页给新用户
    的就是它。
  - 控制中心靠文件名里是否含 `setup` / `installer` 区分两者，所以
    **① 的文件名里绝对不能出现 setup**。
- ③ 由 `makensis` 编译（NSIS 3，中文必须用 Unicode 版，本机可用 Tauri 缓存里的
  `%LOCALAPPDATA%\tauri\NSIS\makensis.exe`，或用 `JILEI_MAKENSIS` 指定）。
  安装器按当前用户安装（`RequestExecutionLevel user`，默认
  `%LOCALAPPDATA%\Programs\积磊截图`），安装过程不弹 UAC —— 这是为了让应用内自动
  更新能直接替换 exe；装到 Program Files 会因为没权限导致自动更新失败。
  安装器脚本必须存成 UTF-8 with BOM（NSIS 3 靠 BOM 判断编码，构建脚本会自动补），
  传给 makensis 的路径一律走 ASCII 临时目录，避免中文参数按错误代码页解析。
- ② 必须存在且文件名严格等于「artifact 文件名 + `.sig`」，内容非空；缺失时发布页会报
  「缺少自动更新签名文件（.sig），不能发布。」签名用 `tauri signer sign`，复用
  `~/.tauri/sunget-updater-20260825.key`（口令走同目录 `.password.dpapi`），口令绝不入库。
- ④ 必须能被控制中心 `parse_release_info_txt()` 解析：独立一行 `更新说明`，其后每行以 `- ` 开头；
  脚本已按该格式生成，禁止手写成自由散文。
- ⑤ **不要拖进发布页**：控制中心 Tauri 白名单只有 `.sig/.exe/.app.tar.gz/.dmg/.txt`，
  多余文件会报「Tauri 发布不支持这些文件」。
- OCR 模型已打进 exe（`_MEIPASS/models/`），**不再分发 models.zip**：控制中心没有
  「附加资产」通道，官网一个平台只服务一个下载文件，模型必须随包走。
- ARM64 构建把文件名里的 `x64` 换成 `arm64`（在 ARM64 机器上构建）。

> 应用内更新（`main/core/updater.py`）下载 ① 后用清单 SHA-256 校验，再把运行中的 exe
> 改名、把新版本顶到原路径并自动重启（`install_and_restart`，纯进程内完成，**不使用
> 批处理**：批处理带中文路径时会因编码错乱静默失败，导致「点了更新版本不变」）。
> 客户端不读 `.sig`，但控制中心
> **发布时必须收到 `.sig`**（见上），所以四件套里始终要有 ②，不能省略。

如果用户明确启动 GitHub Release 打包，`.github/workflows/build.yml` 使用 `release-*` 标签触发。日常的控制中心发布沿用上述四件套流程。

## 正式发布

**任何代码改动都是正式发布，不需要用户额外说"正式发布"**。正式发布 = 上面完整九步：
递增版本 + 四件套 + Commit + 两枚来源注释标签 + 推送 GitHub + 控制中心后台发布。
发布后用应用内「设置 → 关于 → 检查更新」确认能读到新版本（无需做功能测试）。

软件代码改动必须递增版本并生成四件套。
纯文档改动按「Git」一节提交并推送，无需升版本或出包。

正式发布同样不自动做功能测试，编译成功不等于功能测试通过，最终由用户人工验收。

## 测试与质量门

- 测试命令（仓库根）：`pytest main/tests -c main/tests/pytest.ini`。
  - macOS 上 Qt 测试使用 `QT_QPA_PLATFORM=cocoa`；Windows CI 使用 `offscreen`。
  - Windows 专属测试（WM_ 消息、UIA 控件树、CF_HDROP、Ctrl+Insert 语义、SetWindowPos 置顶等）
    必须加 `pytestmark = pytest.mark.skipif(sys.platform != "win32", ...)`，
    模块顶层的 Win32 常量访问也要做平台条件，不能只靠 skipif。
  - macOS 专属测试同理只在 macOS 运行。
- Rust 测试：`cargo test --workspace`（先设 `PYO3_PYTHON`）。
- 新增平台相关代码必须配套平台测试（参考 `main/tests/test_platform_imports.py`、
  `test_platform_factory.py`、`test_macos_coordinates.py`、`test_macos_permissions.py`）。
- 禁止用 `try: ... except: pass` 掩盖真实错误；禁止为通过测试直接删除测试。
- CI：`.github/workflows/ci.yml` 区分 Windows 与 macOS job；Windows-only / macOS-only 测试
  只在对应平台运行，共享业务测试尽量两平台都跑。

## Git

- 默认在仓库约定的长期主线工作。用户指定分支时使用指定分支。提交前检查目标分支、工作区和暂存区，只提交本任务涉及的文件。遇到其他任务尚未推送的提交时，以 GitHub 目标分支为基线隔离本次提交。禁止强制推送、覆盖他人改动或夹带无关提交。
- 软件发版的提交标题用 `v<版本>-<YYMMDD> <中文摘要>`，版本取本次发布版本，日期用北京时间。纯文档及其他不发版的提交用 `docs: <中文摘要>`、`fix: <中文摘要>`、`feat: <中文摘要>`、`refactor: <中文摘要>` 或 `chore: <中文摘要>`。纯文档按文档交付，无需升版本或生成发布产物。
- 每个新提交都创建两枚 Git 注释标签（`git tag -a`），包括文档和合并提交。软件标签为 `<Agent 软件>/<指纹>`，模型标签为 `<模型>/<指纹>`，例如 `codex/1a2b` 和 `gpt-6.2-sol/1a2b`。以当前会话、工具记录或用户提供的信息确认实际软件和完整模型标识。多人协作时记录主导本次改动的工具和模型。标签名用小写，保留字母、数字、点、短横线和下划线，其余字符转为短横线。注释分别写入 `Agent: <软件原名>`、`Model: <模型原名>`。无法核实的一项用 `unknown`，在注释中简述原因。纯人工提交用 `manual/<指纹>` 和 `none/<指纹>`。
- 从 `git rev-parse --short=4 <完整提交 SHA>` 取得最短唯一指纹，至少 4 位。在本地和 GitHub 检查候选标签名。已有同名、同角色且指向同一提交的注释标签时复用。遇到重名时按完整 SHA 逐位加长，直到两枚标签各自可用。软件和模型名称相同而候选重名时，先保留软件标签的最短指纹，再加长模型标签。用 `git check-ref-format` 检查引用名。若同名目录或已有标签阻挡整条路径，核对冲突并保留现有标签。
- 例行提交和发版使用上述两枚来源标签。产品版本继续由仓库的版本文件、发布说明、提交和产物名称记录。保留历史发布标签。只有用户明确启动依赖版本标签的发布流程时，才额外按该流程处理其发布标签。
- 本轮产生的提交和来源标签在同一轮只推送到本项目的 GitHub 仓库。用 `git remote -v` 核对实际推送地址，显式推送目标分支和本轮标签，禁用自动跟随标签。用 `git ls-remote` 核对分支和每枚标签解析出的完整提交 SHA。GitHub 推送失败时保留本地提交，排查并报告具体原因。NAS/Gitea 产物发布按其独立流程执行。

## 最终回复

只需要告诉用户：
- 版本；
- 修改内容；
- 软件是否构建成功；
- 产物路径（`dist/release/` 四件套）；
- Commit；
- 两枚来源标签；
- GitHub 推送状态；
- 正式发布（四件套已出，待用户拖进控制中心发布中心）；
- 需要人工测试的重点。

编译成功 ≠ 功能测试通过。
