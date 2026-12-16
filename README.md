# RovetifyYT : YouTube Android Gemini AI 视频助手

<div align="center">

![Version](https://img.shields.io/badge/Version-v0.2-blue?style=flat-square)
![Xposed API](https://img.shields.io/badge/libxposed-API%20102-purple?style=flat-square)
![Android](https://img.shields.io/badge/Android-9.0%2B%20(API%2028~37)-brightgreen?style=flat-square)
![Target](https://img.shields.io/badge/Target-YouTube%20Android-red?style=flat-square&logo=youtube)
![License](https://img.shields.io/badge/License-MIT-orange?style=flat-square)

**专为 YouTube Android 客户端打造的轻量级无界面 LSPosed 模块，将网页版 [Rovetify](https://github.com/Rove24/Rovetify) 体验完整带到手机端原生播放器。**

[核心特性](#-核心特性) • [系统要求](#-系统要求与兼容性) • [安装与使用](#-安装与使用) • [相关项目](#-相关项目) • [免责声明](#-免责声明)

</div>

---

## 📖 项目简介

**RovetifyYT** 是 [Rove24/Rovetify](https://github.com/Rove24/Rovetify) 的 Android 客户端原生移植与演进版本。它基于 **libxposed API 102** 与 **DexKit** 构建，无独立桌面应用图标，免重打包直接注入官方 YouTube 客户端。

模块在视频播放器顶部悬浮控制栏注入实心 **Gemini 四角星图标**，并在 YouTube 原生设置页顶部注入独立选项入口。点击即可唤起遵循 YouTube 2026 最新设计语言打造的**非模态底部抽屉**，一边看视频一边完成 AI 深度总结、多轮视频助教提问、双语同步字幕阅读与文本导出。

---

## ✨ 核心特性

### 1. 🤖 Gemini 原生多模态视频总结
- **不强依赖字幕**：直接通过 Gemini `generateContent` 多模态 `fileUri` 分析整段 YouTube 视频，无字幕视频同样可一键总结。
- **内置多模型与提示词工作台**：内置 7 款常用 Gemini 模型（默认 `Gemini 3.5 Flash Lite`）；支持按 7 种界面语言隔离保存多套自定义提示词，随时新增、重命名、切换与编辑（默认配置防误删）。
- **实时思考动画与精准秒跳**：自带 Gemini 四色渐变旋转思考光环与实时计时器；点击总结中的任意时间胶囊，直接调用宿主播放器 `seekTo` 无感跳转，不闪烁重加载。
- **随时重新总结**：无冷却时间限制，一键清空当前结果并重新生成；支持一键复制总结内容。

### 2. 💬 多轮上下文视频助教
- **完整上下文记忆**：以当前视频转录字幕（无字幕时自动降级为 AI 总结）作为系统知识上下文，并在同一视频内保留完整多轮对话历史，支持连续追问与深入展开。
- **纯净气泡交互**：支持 Markdown 加粗渲染、单条 AI 回复快捷复制、对话一键清空确认，以及默认快捷提问词与多行自适应输入。

### 3. 🌐 双通道原生字幕、双语对照与导出
- **双通道提取**：优先零网络损耗截获宿主字幕时间轴；若未开启 CC，后台通过 Innertube 主动拉取原生字幕流，免去手动点开 CC 的繁琐步骤。
- **实时进度同步**：每 0.5 秒跟随视频播放进度高亮当前行并平滑滚动居中；手动浏览历史字幕时自动暂停跟随，底部浮现「与视频时间同步」胶囊按钮一键回位；点击任意字幕行直接跳转播放。
- **免 Key 双语翻译**：内置 7 语种免 API Key Google 分块翻译（每 60 句一块），原文与左侧竖线缩进译文清晰对照，支持一键取消还原原文。
- **实时检索与导出**：内置底部悬浮搜索栏实时过滤字幕；支持将带时间戳的原文/双语字幕导出为 `.txt` 至 `Download/RovetifyYT/`（兼容系统分享菜单）。

### 4. 🎨 2026 YouTube 原生视觉与非模态交互
- **对齐 YouTube 21.49+ 设计体系**：基于解包提取的 `yt_sys_color_baseline` 语义色板（暗色 `#212121` / `#181818` / `#3EA6FF` / `#263850`；亮色 `#FFFFFF` / `#F9F9F9` / `#065FD4` / `#DEF1FF`）与 `16dp` 顶部圆角、全胶囊 Tab/按钮、实心四角星图标打造，自动识别宿主深/浅色主题并支持抽屉内手动切换。
- **视频归视频，弹窗归弹窗**：采用挂载在宿主 Activity 的**非模态底部浮层**，上方视频区域 100% 触摸穿透，抽屉展开时照常暂停/播放、拖进度条、双击快进或切换清晰度；竖屏默认高度自动贴合视频画面下沿，顶部手柄支持 40%–94% 自由拖拽调节。
- **关闭仅隐藏，后台持续运行**：点击关闭、下滑收起或侧滑返回仅隐藏浮层，绝不中断正在进行的总结、字幕拉取、分块翻译或助教思考；再次点开瞬间恢复原状，**仅在切换视频时自动重置会话**。
- **系统级细节适配**：原生支持 Android 13+ `OnBackInvokedCallback` 预测性返回手势（按「视频助教 → 搜索栏 → 隐藏浮层」逐层回退，隐藏后立即交还宿主）；自动避让底部手势小白条与软键盘顶起。

### 5. ⚡ 纯粹无界面 API 102 现代架构
- **无应用图标**：无桌面 Launcher 入口，所有配置直接集成于 YouTube「设置 → RovetifyYT」独立选项抽屉弹窗与主面板设置按钮中。
- **精准入口布局**：播放器顶部实心 Gemini 图标精准位于字幕（CC）按钮右侧、设置齿轮左侧，兼容同时安装 [PolyglotYT](https://github.com/Dr-TSNG/PolyglotYT) 等字幕翻译模块。
- **高性能低损耗**：基于 `libxposed API 102`（`staticScope=true`，仅作用域 `com.google.android.youtube`，非目标进程自动 `detach()`）与 DexKit 版本签名缓存，仅在 YouTube 换版首次启动时扫描一次，平时零冷启动开销。

---

## 📱 系统要求与兼容性

- **系统版本**：Android 9.0 (API 28) ~ Android 17 (API 37)
- **框架支持**：支持 `libxposed API 101 / 102` 的现代 LSPosed 框架
- **目标应用**：YouTube 官方客户端 (`com.google.android.youtube`)，已在 `21.49.127` 验证通过并借助 DexKit 支持跨版本自适应
- **多语言界面**：内置简体中文、繁體中文、English、日本語、한국어、Español、Português (Brasil) 7 种语言

---

## 🚀 安装与使用

1. 在 Magisk / KernelSU / APatch 环境下安装并启用支持 **API 102** 的 **LSPosed**。
2. 前往 [Releases](https://github.com/Rove24/RovetifyYT/releases) 下载最新 `RovetifyYT` APK 并安装。
3. 打开 LSPosed 管理器，启用 **RovetifyYT**（作用域已静态指向 **YouTube**）。
4. 强行停止一次 YouTube 并重新打开。
5. 进入 YouTube **设置 → RovetifyYT**，填入从 [Google AI Studio](https://aistudio.google.com/apikey) 获取的 Gemini API Key、选择模型并保存。
6. 播放任意视频，点击播放器右上角 **字幕按钮右侧、设置按钮左侧的实心 Gemini 图标** 即可唤起总结抽屉。

---

## 🔗 相关项目

- **网页版脚本**：[Rove24/Rovetify](https://github.com/Rove24/Rovetify)（Tampermonkey / GreasyFork 桌面与移动网页版）

---

## 📄 免责声明

本项目基于 [MIT License](./LICENSE) 开源，仅供个人学习与技术交流使用。Gemini API 调用需使用用户自行申请的 API Key，产生的数据仅在本地设备与 Google API 之间直连传输。
