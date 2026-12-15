> [!IMPORTANT]
> Remove this line to confirm you've reviewed this PR before submitting.
# Zed 汉化版 (ZH_CN) · LoongArch64

[![Zed](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/zed-industries/zed/main/assets/badge/v0.json)](https://zed.dev)
[![Release](https://img.shields.io/github/v/release/acdcGGE/zed-loong64?label=release)](https://github.com/acdcGGE/zed-loong64/releases/latest)

本仓库是面向龙芯 **LoongArch64（loong64）** 的 Zed 分支：在 [ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN) 的简体中文汉化与上游 [zed-industries/zed](https://github.com/zed-industries/zed) `main`（1.32.0）基础上，加入 loong64 平台移植补丁，并提供 loong64 原生 deb / pacman 安装包（简体中文汉化版 + 上游原版）。

Zed 是一款高性能、多人协作代码编辑器，由 [Atom](https://github.com/atom/atom) 和 [Tree-sitter](https://github.com/tree-sitter/tree-sitter) 的创建者开发。

## 目录

- [下载与安装](#下载与安装)
- [汉化](#汉化)
- [与上游的关系](#与上游的关系)
- [从源码构建](#从源码构建)
- [常见问题](#常见问题)
- [反馈与讨论](#反馈与讨论)
- [贡献](#贡献)
- [贡献者](#贡献者)
- [许可证](#许可证)

## 下载与安装

本仓库的安装包发布在 [Releases 页面](https://github.com/acdcGGE/zed-loong64/releases/latest)（当前 `zed-loong64-1.32`，基于 Zed 1.32.0，仅 loong64 架构）：

| 包 | 说明 | 安装方式 |
| --- | --- | --- |
| `zed-zhcn_1.32.0-1_loong64.deb` | Deepin / Debian（loong64）· 简体中文汉化版 | `sudo apt install ./zed-zhcn_1.32.0-1_loong64.deb` |
| `zed-zhcn-1.32.0-1-loong64.pkg.tar.zst` | Arch Linux（loong64）· 简体中文汉化版 | `sudo pacman -U zed-zhcn-1.32.0-1-loong64.pkg.tar.zst` |
| `zed_1.32.0-1_loong64.deb` | Deepin / Debian（loong64）· 上游原版（无汉化） | `sudo apt install ./zed_1.32.0-1_loong64.deb` |
| `zed-1.32.0-1-loong64.pkg.tar.zst` | Arch Linux（loong64）· 上游原版（无汉化） | `sudo pacman -U zed-1.32.0-1-loong64.pkg.tar.zst` |

安装包要点：

- **未签名**：包为本地构建产物，系统可能提示未知来源。
- **依赖**：需要 glibc ≥ 2.38 及 X11 / xkbcommon / ALSA / fontconfig / freetype 运行库（Deepin 25 龙芯 3A5000 实测通过）；`apt install` / `pacman -U` 会自动解析依赖。
- **平台说明**：loong64 目前没有 Ubuntu 官方发行版，deb 包面向 Deepin 25（Debian 系，glibc 2.38）构建并实测；其他 Debian 系 loong64 发行版（glibc ≥ 2.38）可尝试 `apt install`，Arch 系用 pacman 包。
- **汉化版与原版互斥**：deb 包名为 `zed-zhcn`（原版 `zed`），pacman 包名为 `zed-zhcn`（原版 `zed`），二者 `Conflicts` / `Replaces`，同一系统只装一个。
- **校验**：下载 `SHA256SUMS` 后在同目录执行 `sha256sum -c SHA256SUMS`。
- **非 loong64 平台**：x86_64 / Windows / macOS 安装包请使用汉化上游的 [ReachForStar/zed-ZH_CN Releases](https://github.com/ReachForStar/zed-ZH_CN/releases/latest)。

卸载：

| 系统 | 卸载方式 |
| --- | --- |
| Deepin / Debian | `sudo apt remove zed-zhcn`（原版为 `zed`） |
| Arch Linux | `sudo pacman -R zed-zhcn`（原版为 `zed`） |

## 汉化

汉化通过 `crates/zed_i18n` 实现，当前已翻译 **70 个模块**的界面文本，涵盖：

- 编辑器核心 UI（命令面板、文件查找、诊断、项目面板、搜索、大纲、终端等）
- AI / Agent 面板（agent_ui、ai_onboarding 等）
- 调试器界面（debugger_ui、debugger_tools）
- Git 相关（git_ui、collab_ui）
- 文档与媒体预览（markdown_preview、image_viewer、office_preview、csv_preview、svg_preview）
- 设置与选择器面板（settings_ui、keymap_editor、主题/语言/编码选择器等）
- 扩展管理、反馈、自动更新等

### 切换语言

默认语言为简体中文（`ui_language` 的默认值是 `zh-CN`），无需额外配置。改用英文界面，在设置界面「语言」下拉中选择 English，或在 `settings.json` 中写：

```json
{
  "ui_language": "en"
}
```

大部分界面即时切换，应用菜单需重启后生效。

### 翻译文件结构

```
crates/zed_i18n/locales/
├── en/            # 英文（上游原始文本）
├── zh-CN/         # 简体中文翻译（70 个 .toml 文件）
├── en.toml
└── zh-CN.toml
```

每个 crate 对应一个 `<crate_name>.<locale>.toml` 文件；通过 `t!` 宏在运行时按 key 查找译文，`zh-CN` 缺失的键回退到 `en`（再缺失则显示键名）。

### 参与翻译

1. 在 `crates/zed_i18n/locales/zh-CN/` 下找到对应模块的 `.toml` 文件
2. 补全或修正翻译 key，`en/` 与 `zh-CN/` 两侧键集合必须一致
3. 本地校验键完整性：`python3 scripts/i18n/check-missing-keys.py`（当前 en / zh-CN 各 4079 键、代码静态引用 3990 键，0 问题）
4. 汉化改动请提交 PR 至汉化上游 [ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN)

批量替换流程与类型适配规则见 [汉化口径与批量替换工作流](docs/wiki/concepts/i18n-localization-workflow.md)。

## 与上游的关系

本仓库同时跟踪两条线：

- **上游编辑器**：[zed-industries/zed](https://github.com/zed-industries/zed) `main`，当前基线 `635c316ad0`（Zed 1.32.0）
- **汉化分支**：[ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN)（i18n 体系与 fork 特性来源）

仓库分支：

| 分支 | 内容 |
| --- | --- |
| `main` | 上游 `main` 基线镜像 |
| `loongarch64` @ `6e94aa5b79` | 上游 1.32.0 + loong64 平台支持补丁（`ccd4bf6953`、`ddb9d90706`）+ `PKGBUILD`（`pkgver=1.32.0`），英文原版 |
| `zh-cn-loong64` | loong64 分支 + zed-ZH_CN 汉化（默认简体中文），当前发布分支 |

### 本 fork 相比上游 Zed 的主要改动

- **loong64 平台支持补丁**：`crates/audio`、`crates/call`、`crates/crashes`、`crates/livekit_client`、`crates/sandbox_linux` 等 9 个文件（193 行）的平台适配，以及 Arch Linux `PKGBUILD`。
- **i18n 体系**：来自 zed-ZH_CN，通过 `crates/zed_i18n` 为 70 个模块实现运行时语言切换（`ui_language`：`zh-CN` / `en`）。
- **继承的 fork 特性**：`tabular_data_preview` 内联设置面板、`fs_watcher` 健康检查、Agent / Agent UI 增强（可恢复消息、混淆字符扫描、Markdown 内联图表缓存等）。
- **发布方式**：loong64 安装包在 x86_64 宿主机上交叉编译（`loongarch64-unknown-linux-gnu`，链接 glibc 2.38 sysroot，避免引入 `GLIBC_2.39+` 依赖）后手工上传 GitHub Release（标签 `zed-loong64-<版本>`）；仓库内 `.github/workflows` 保持 fork 原有内容，不走 CI 自动出包。
- **版本号**：与上游一致，当前 `1.32.0`（`crates/zed/Cargo.toml` 与 `Cargo.lock` 同步）。

## 从源码构建

开发文档：

- [macOS 构建指南](./docs/src/development/macos.md)
- [Linux 构建指南](./docs/src/development/linux.md)
- [Windows 构建指南](./docs/src/development/windows.md)

loong64 构建：

- **Arch Linux（loong64）原生构建**：仓库根目录 `PKGBUILD` 直接编译当前工作树，执行 `makepkg -f` 后得到 `zed-<版本>-<rel>-loong64.pkg.tar.zst`。
- **x86_64 交叉编译**：

```bash
cargo build --release --locked --target loongarch64-unknown-linux-gnu -p zed -p cli
```

  需要 glibc 2.38 的目标 sysroot（Deepin 25 龙芯系统的版本）；若 sysroot 中使用更新的 glibc，二进制会带入 `GLIBC_2.39` 弱符号版本需求，在 glibc 2.38 实机上无法启动。deb / pacman 包由 `mkpkgs.sh` 从交叉编译产物生成。

## 常见问题

**官方的 Zed 下载后界面仍是英文？**
[zed.dev](https://zed.dev/download) 提供的是上游英文版；loong64 中文界面与 loong64 原版请用本仓库 [Releases](https://github.com/acdcGGE/zed-loong64/releases/latest) 的安装包。

**用 `.deb` 安装后，应用内自动更新反复下载同一版本？**
应用内自动更新只支持 `zed.app` 布局的原地替换，不通过 `dpkg` 写入系统目录：从 deb 包启动时，更新内容会写到 `~/.local/zed.app`，下次从桌面项启动仍是系统里的旧版本。升级请重新下载对应版本的 `.deb` 安装；不再需要系统副本时执行 `sudo apt remove zed-zhcn` 清理。pacman 包由包管理器更新（`ZED_UPDATE_EXPLANATION` 已说明由 pacman 接管）。

**应用内「查看更新说明」是空白页？**
汉化版版本号与上游正式发布线一致（当前 `1.32.0`），但本仓库 Release 使用 `zed-loong64-*` 标签，且应用内更新检查仍沿用汉化上游仓库的地址；更新说明为空时请直接打开 [本仓库 Releases 页面](https://github.com/acdcGGE/zed-loong64/releases/latest) 查看。

**界面里仍有英文？**
未翻译的 key 会回退为英文原文，这是增量汉化的预期行为。翻译问题请到汉化上游 [ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN/issues/new/choose) 反馈。

## 反馈与讨论

- **loong64 移植、打包与运行问题**：在本仓库 [Issues](https://github.com/acdcGGE/zed-loong64/issues/new/choose) 提交，注明龙芯机型、系统版本（如 Deepin 25 / glibc 2.38）与复现步骤。
- **汉化翻译、上游汉化功能问题**：到 [ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN) 的 [Issues](https://github.com/ReachForStar/zed-ZH_CN/issues/new/choose) 与 [Discussions](https://github.com/ReachForStar/zed-ZH_CN/discussions) 反馈。

## 贡献

- loong64 平台支持、构建与打包相关改动请提交 PR 至本仓库。
- 汉化相关改动请提交 PR 至汉化上游 [ReachForStar/zed-ZH_CN](https://github.com/ReachForStar/zed-ZH_CN)。
- 本仓库不向上游 `zed-industries/zed` 推送分支；上游仅用于 fetch 与合并。

## 贡献者

- **ReachForStar 及 zed-ZH_CN 贡献者**：简体中文汉化、i18n 体系与相关 fork 特性，完整列表见 [CONTRIBUTORS.md](./CONTRIBUTORS.md)。
- **acdcGGE**：LoongArch64 平台移植、交叉编译与 loong64 安装包发布。

上游 Zed 的全部历史作者不在此重复列出，见 [zed-industries/zed](https://github.com/zed-industries/zed/graphs/contributors)。

## 许可证

Zed 源代码主要采用 GPL-3.0-or-later 许可，标注部分采用 Apache-2.0。

第三方依赖的许可信息必须正确提供以通过 CI。

我们使用 [`cargo-about`](https://github.com/EmbarkStudios/cargo-about) 自动合规开源许可。如果 CI 失败，检查以下情况：

- 你创建的 crate 报 `no license specified`？在 Cargo.toml 的 `[package]` 下添加 `publish = false`。
- 依赖报 `failed to satisfy license requirements`？确认该项目的许可证及合规方式，然后将 SPDX 标识符添加到 `script/licenses/zed-licenses.toml` 的 `accepted` 数组。
- `cargo-about` 找不到依赖的许可证？在 `script/licenses/zed-licenses.toml` 末尾添加 clarification 字段，参见 [cargo-about 文档](https://embarkstudios.github.io/cargo-about/cli/generate/config.html#crate-configuration)。

## 赞助

Zed 由 **Zed Industries, Inc.** 开发。如希望支持上游项目，可通过其 GitHub Sponsors 赞助，资金直接进入 Zed Industries，不附带任何特权。

![Zed screenshot](./assets/readme/screenshot.png)

---

## 关键词 / Keywords

**中文**
Zed 汉化、Zed 汉化版、Zed 中文、Zed 中文版、Zed 简体中文、Zed 中文设置、Zed 中文教程、Zed 改中文、Zed 语言设置、Zed 界面汉化、代码编辑器汉化、中文代码编辑器、中文 AI 编辑器、编辑器国际化、i18n 中文翻译、Zed 翻译补丁、高性能编辑器中文、协作编辑器汉化、Zed 龙芯、Zed LoongArch、Zed loong64、龙芯代码编辑器

**English**
Zed Chinese localization, Zed zh-CN, Zed Simplified Chinese, Zed Chinese translation, Zed language pack, Zed i18n, Zed localization patch, Zed editor Chinese, Chinese code editor, Chinese AI code editor, Rust editor internationalization, GPUI i18n, Zed UI translation, Zed LoongArch, zed-loong64, Zed on Loongson

**相关技术 / Related**
Zed, Zed editor, Rust, GPUI, rust-i18n, i18n, internationalization, localization, 国际化, 本地化, 多语言, multi-language, code editor, 代码编辑器, AI editor, collaborative editing, 协作编辑, LoongArch, Loongson, loong64
