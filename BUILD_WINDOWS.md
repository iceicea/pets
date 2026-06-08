# Windows 开发与构建指南

## 环境准备

### 1. 安装 Node.js
前往 [nodejs.org](https://nodejs.org/) 下载 LTS 版本（推荐 20.x 或 22.x），安装时勾选“自动安装必要工具”。

验证安装：
```powershell
node --version
npm --version
```

### 2. 安装 Rust
前往 [rustup.rs](https://rustup.rs/) 下载 `rustup-init.exe`，运行后选择默认安装。

验证安装：
```powershell
rustc --version
cargo --version
```

### 3. 安装 Visual Studio Build Tools（必需）
Tauri 在 Windows 上编译需要 MSVC 工具链。

**方式 A：安装 Visual Studio Community 2022**（推荐）
1. 下载 [Visual Studio 2022](https://visualstudio.microsoft.com/zh-hans/downloads/)
2. 安装时勾选「使用 C++ 的桌面开发」工作负载
3. 确保以下组件已勾选：
   - MSVC v143 - VS 2022 C++ x64/x86 生成工具
   - Windows 11 SDK（或 Windows 10 SDK）

**方式 B：仅安装 Build Tools**（轻量）
```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --override "--wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.Windows11SDK.22621"
```

### 4. 安装 WebView2 Runtime
Windows 10/11 通常已预装。如果没有，下载 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) 安装。

验证：
```powershell
# 检查 WebView2 是否已安装
reg query "HKLM\SOFTWARE\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}" 2>nul && echo "已安装" || echo "未安装"
```

---

## 克隆与安装

```powershell
git clone <your-repo-url> desktop-pet
cd desktop-pet
npm install
```

---

## 开发运行

```powershell
npm run tauri dev
```

首次运行会编译 Rust 依赖（约 5-10 分钟），后续运行会快很多。

桌宠窗口和主面板会自动显示：
- **桌宠**：浮于桌面的透明窗口，会自动随鼠标行为切换动作
- **主面板**：形象管理、设置等操作界面

---

## 打包为安装器

```powershell
npm run tauri build
```

构建产物位于 `src-tauri/target/release/bundle/`：
- `msi/` — MSI 安装包
- `nsis/` — NSIS 安装包（`.exe`）
- `Desktop Pet_<version>_x64-setup.exe` — 推荐分发给用户的安装器

---

## 常见问题

### 编译报错 `error: linker 'link.exe' not found`
MSVC 工具链未安装或未配置。重新运行 Visual Studio Installer，确保勾选「使用 C++ 的桌面开发」。

### 桌宠窗口不透明 / 有背景色
检查 Windows 版本 ≥ 10.0.19041（Windows 10 20H1+）。透明窗口依赖 DWM 合成，旧版本不支持。

### 原生全屏游戏上看不到桌宠
Windows 上 `HWND_TOPMOST` 无法覆盖真正的全屏独占模式（Fullscreen Exclusive，简称 FSE）。这是 Windows 的硬限制，与 macOS 一致（macOS 的 NSPanel 也无法覆盖原生全屏 Space）。无边框窗口全屏（Borderless Fullscreen）可正常覆盖。

### 右键菜单中文显示乱码
确保系统语言支持中文。Windows 10/11 设置 → 时间和语言 → 语言 → 添加中文语言包。

### NSIS 打包报错
安装 [NSIS](https://nsis.sourceforge.io/Download) 或使用 MSI 格式（默认同时生成）。也可以只构建 MSI 包，修改 `tauri.conf.json` 中 `bundle.targets` 为 `["msi"]`。
