【注：软件还处在极不完善的阶段】
[README.md](https://github.com/user-attachments/files/36813749/README.md)
# Ink Nexus · 墨枢

> 本地优先（Local-first）的个人知识库与写作工作台：笔记、双链、白板、思维导图、RAG 知识库、AI 助手、待办任务，一个应用全部搞定。

**语言 / Language**：简体中文（默认） ｜ [English](README.en.md)

基于 **Tauri 2 + Rust + React 19 + TypeScript + SQLite** 构建，数据全部保存在本机，离线可用。

---

## ✨ 功能特性

- **页面树 + Notion 式编辑器**
  - 正文块直接拖动、把手（`+` / `⠿`）拖动、Marquee 框选整块、Ctrl+B 整块加粗
  - 页面块：`[[标题|id]]` 双链渲染为「📄 标题」整块，可整体移动/删除；前端任何位置不暴露原始 `[[…]]` 标记
  - 侧边预览（Alt+Click）：在当前页右侧接入预览页（侧边 / 居中 / 整页 / 新建选项卡）
  - 模板、导出 Markdown / Word / HTML / Markdown+CSV（含子页面）、页面整理（层级整理、清理）
- **搜索与组织**：全局全文搜索、标签、置顶、回收站、草稿、页面多选批量移动/导出/回收站
- **知识图谱 / 白板 / 每日日记 / 任务看板**：待办与笔记任务双向汇总，支持定时提醒与桌面便签
- **思维导图**：页面关联库（与页面树双向同步）+ 多个独立库；节点树索引、右键菜单、多选批量删除、位置/视角自动保存
- **RAG 知识库 & AI 助手**：导入文档建立检索库，对话问答并引用来源；可接入多家模型服务
- **多窗口**：新窗口即完整应用窗口（侧栏/模块切换齐全），笔记/待办/设置跨窗口实时同步；托盘退出记住每个窗口的界面与位置，下次启动原样恢复
- **安全**：单篇笔记 / 文件夹加密（Vault）、应用启动锁
- **同步**：WebDAV / S3 / 局域网同步（电脑当主机，手机 APK 填配对码即可连电脑）

## 📦 平台与下载

| 设备 | 安装包 | 说明 |
| --- | --- | --- |
| **Windows 10 / 11 (x64)** | `InkNexus-0.9.14-windows-x64-installer.zip`（内含 `Ink Nexus_0.9.14_x64-setup.exe`） | NSIS 安装包，双击安装；需要系统自带 WebView2 |
| **Android 8.0+ (arm64-v8a)** | `InkNexus-0.9.14-android-arm64.apk` | 与电脑版配合做局域网同步；包名 `com.inknexus.app` |

> 安装包在发布页（Releases）附件中获取。Android 仅支持 64 位 ARM 设备（2018 年后的主流手机均支持）。
> macOS / Linux 源码可编译但暂无官方安装包。

## 🚀 从源码构建

前置环境：

- Node.js ≥ 20、pnpm、Rust ≥ 1.90（多工具链环境可 `rustup override set stable`）
- Windows：Visual Studio Build Tools（C++ 桌面开发）+ WebView2 Runtime

```bash
pnpm install
pnpm build:mcp        # 编译 kb-mcp sidecar（首次必做）
pnpm tauri build      # 生成 Windows NSIS 安装包
```

### Android APK

额外需要：JDK 17+（推荐 21）、Android SDK（`platforms;android-36`、`build-tools;36.0.0`、`platform-tools`）、NDK `27.0.12077973`、Rust 目标 `rustup target add aarch64-linux-android`。

```bash
# 环境变量：JAVA_HOME、ANDROID_HOME、NDK_HOME（指向 .../ndk/27.0.12077973）
pnpm tauri android build --apk --target aarch64
```

说明：

- `src-tauri/gen/android` 为已初始化的 Android 工程，`applicationId = com.inknexus.app`。
- Gradle 内的 Rust 构建任务（`buildSrc/.../BuildTask.kt`）直接以 `node` 调用仓库内 `@tauri-apps/cli`，不依赖全局 pnpm。
- release 签名：在 `src-tauri/gen/android/` 放置 `key.properties` 与 `kb-release.jks`（均已 gitignore，**请勿提交**）；未配置时产出未签名 APK，可用 `zipalign` + `apksigner` 手动签名。
- Rust 链接器由 tauri CLI 按 `NDK_HOME` 自动注入，无需手改 `.cargo/config.toml`。

## 🗂 仓库结构

```
src/                 前端（React 19 + Ant Design + Zustand + Tiptap）
src-tauri/           Rust 后端（Tauri Commands / Services / SQLite / 同步 / RAG / AI）
  kb-core/           可复用的知识库核心库
  mcp/               kb-mcp sidecar（外部 agent 接入）
  gen/android/       Android 工程
public/pg/           思维导图引擎（project-graph）的预构建 Web 资源包
scripts/             构建脚本（kb-mcp 编译、安装器模板校验）
docs/  templates/    文档与模板
```

> `public/pg/` 是开源项目 **project-graph**（`@graphif/project-graph`，GPL-3.0-only）的构建产物，随仓库提供以便直接构建运行；其源码不包含在本仓库内。

## 📄 许可证

本项目以 **[GNU AGPL-3.0-or-later](LICENSE)** 协议开源。

本项目基于开源项目 [Knowledge Base](https://github.com/bkywksj/knowledge-base)（AGPL-3.0，原作者：抓蛙师 / AgileFR）二次开发并更名为 Ink Nexus（墨枢）。原项目版权归其作者所有；完整修改声明与第三方组件归属见 [NOTICE.md](NOTICE.md)。

| 使用场景 | 是否允许 | 要求 |
| --- | --- | --- |
| 个人学习 / 研究 / 非商业使用 | ✅ | 遵守 AGPL-3.0 |
| 开源项目二次开发 | ✅ | 派生作品须以 AGPL-3.0 开源 |
| 分发修改版 / 打包销售 / SaaS | ✅ | 随附完整源码、保留版权与许可声明、注明修改 |
| 闭源分发 / 闭源 SaaS | ❌ | 违反 AGPL-3.0 |

## 🤝 贡献

欢迎提交 Issue 与 Pull Request，贡献代码将以 AGPL-3.0-or-later 协议发布。
