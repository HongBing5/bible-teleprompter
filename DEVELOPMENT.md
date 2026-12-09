# 圣经提词器 · 维护者文档

> 这份文档是给**维护者（我自己）**看的：打包、发版、踩坑记录。
> 普通用户看到的是 [README.md](README.md)，那里只有介绍、下载、快捷键和赞助。

---

## 目录结构

```
Bible\
├── 圣经提词器.html              ← 【唯一源码】单文件、离线、含更新提醒 + 署名扫光
├── 圣经提词器-使用说明书.html   ← 说明书可编辑源（改文字后用 make_manual_pdf.py 重出 PDF）
├── 圣经提词器-使用说明书.pdf    ← 说明书成品
├── make_manual_pdf.py          ← 说明书 PDF 生成脚本（reportlab，内嵌中文字体）
├── version.json                ← 【版本号唯一真源】更新检测 + 打包命名都读它
├── .gitattributes              ← 强制 *.sh 用 LF 换行（CRLF 会让 Mac 的 bash 报错）
├── .github\workflows\release.yml ← 云端打包（Windows exe + macOS app，打 tag 自动发版）
├── README.md                   ← 用户向主页（朋友看的）
├── DEVELOPMENT.md              ← 本文件，维护者文档
├── assets\                     ← README 用的图片资源
└── build_exe\                  ← 【纯打包工程，不发给用户】
    ├── app_main.py             ← pywebview 壳（把 HTML 写到临时文件用 file:// 加载，已修黑屏）
    ├── bible-teleprompter.spec ← Windows 打包配置（版本号自动读 version.json）
    ├── build_mac.sh            ← macOS 打包脚本（云 Mac / 本地 Mac 都能跑）
    ├── make_version_info.py    ← 从 version.json 生成 version_info.txt（免手改）
    ├── make_icns.py            ← 从 logo.png 生成 macOS 图标 app.icns
    ├── app.ico / logo.png      ← 图标（Windows 用 ico，macOS 用 icns，同源派生）
    ├── version_info.txt        ← exe 版本信息（由 make_version_info.py 自动生成）
    ├── 重新打包.bat            ← 改完 HTML 后双击即重出 exe（Windows 双击运行）
    └── dist\
        └── bible-teleprompter_vX.Y.Z.exe ← 本地打包产物（ASCII 名，避免 GitHub 附件中文被吞）
```

> 约定：**根目录 = 源码与交付物；`build_exe/` = 仅用于重建的打包工程，不发给用户。**
> `build_exe/build/`、`build_exe/dist/`、`build_exe/app.icns` 已被 `.gitignore` 忽略；成品通过 **GitHub Releases** 分发，不进仓库。

---

## 本地打包（Windows）

1. 编辑根目录的 `圣经提词器.html`（界面、文案、版本号等）。
2. 双击 `build_exe/重新打包.bat` —— 自动同步版本号、清理旧产物、打包并弹出资源管理器定位。
3. 产物在 `build_exe/dist/`。

> 打包时 `bible-teleprompter.spec` 直接读取**上级根目录**的 `圣经提词器.html`，`build_exe/` 下不保留重复拷贝，请始终改根目录那份。

**macOS 打包**：Windows 上无法交叉编译出 `.app`，必须在 Mac 上或走云端 CI（见下）。

---

## 云端打包 Mac 版（GitHub Actions）

Windows 电脑打不出 macOS 的 `.app`，所以 Mac 版走 **GitHub Actions 的云 Mac 机器**（免费、无需自己有 Mac）。

| 平台 | 谁构建 | 产物 |
|------|--------|------|
| Windows | `windows-latest` | `bible-teleprompter_vX.Y.Z.exe` |
| macOS | `macos-latest` | `bible-teleprompter_vX.Y.Z-macOS.zip`（内含 `圣经提词器.app`） |

- **正式发版**：打 tag 推送 → 两个 job 构建 → `release` job 建 Release 并上传双平台附件。
- **只自测不发版**：Actions 页选「发布新版本（打包 exe + app）」→ **Run workflow** → 页面底部 `Artifacts` 下载产物。

**Release 描述不用手写**：workflow 里 `generate_release_notes: true` + 一段 `body` 模板，GitHub 自动拼成「用户视角说明 + commit 列表」。版本号用 `${{ github.ref_name }}` 自动填充；要改文案就改 workflow 里的 `body:`。

> - `build_mac.sh` 必须 **LF 换行**（`.gitattributes` 已强制），否则 bash 报 `\r: command not found`。
> - macOS 的 `--add-data` 分隔符是 `:`，Windows 是 `;`。
> - 未签名 app 首次打开被 Gatekeeper 拦是正常的，用户**右键 → 打开**即可；彻底消除需 Apple 开发者账号（99 美元/年）。
> - 当前 `macos-latest` 构建 **Apple Silicon（M 系列）**版；Intel 老 Mac 需另加 `macos-13` job（该 runner 有被 GitHub 弃用的风险）。

---

## 发版检查清单

### 第 1 步：改版本号（只需 2 处，README 不用改）

`version.json` 是**唯一真源**，spec 的 exe 名、`version_info.txt`、bat 的产物定位都已自动派生：

| # | 文件 | 字段 | 改什么 |
|---|------|------|--------|
| 1 | `version.json`（第 2 行） | `"version"` | `"旧号"` → `"新号"`（改这里，打包命名自动跟上） |
| 2 | `圣经提词器.html`（约第 1009 行） | `const APP_VERSION` | `'旧号'` → `'新号'`（决定用户端是否弹更新红点，必须改） |

> README 面向用户，不写死版本号（下载区用 `vX.Y.Z` 占位 + 指向 releases/latest），所以**发版不用改 README**。
> 若这次功能变化需要更新主页介绍文案，再顺手改 README。

### 第 2 步：提交并打 tag

```bash
git add .
git commit -m "feat(X.Y.Z): 说明这次改了什么"
git tag vX.Y.Z                    # 必须与 version.json 一致，且不能重复用旧 tag
git push origin main --tags
```

CI 自动构建双平台并建 Release。`vX.Y.Z` 的 `v` 必须是小写（大写 tag 已在历史上出现过，容易混乱）。

> **手动发版（备用）**：本地双击 `重新打包.bat` 出 exe → Releases → Draft a new release → Tag `vX.Y.Z`、Title `圣经提词器 vX.Y.Z`、勾 **Set as the latest release** → 拖入 exe（**ASCII 名**，中文名会被吞）→ Publish。Mac 版手动打包需在 Mac 上跑 `build_mac.sh`。

> **push 注意**：密码填 **PAT** 不是登录密码；凭据助手用 `manager-core`（不是 `credential-manager-core`）；直连超时可在 VSCode 终端重试。本次会话的环境变量代理 `http_proxy=127.0.0.1:8784` 不支持 CONNECT，需要 `env -u http_proxy -u https_proxy git push` 绕过。

### 第 3 步：验证更新链路

用旧版软件打开 → 署名右上角红点呼吸闪烁 → 点它跳到 `releases/latest` 下载页，即更新提醒生效。

更新地址已固定：`UPDATE_INFO_URL` 读 `version.json`，`UPDATE_FALLBACK_URL` 跳 `releases/latest`。

---

## 已知坑（开发备忘）

- **pywebview 打包大体积 HTML 必须用 file:// 加载**：直接把 ~7MB HTML 当字符串传给 WebView2（`NavigateToString`）部分环境会静默失败、只露深色背景（黑屏）。`app_main.py` 已改为先写临时文件再 `file://` 加载。
- **打包别留重复 HTML**：源码只在根目录一份，靠 spec 的 `datas=[('../圣经提词器.html','.')]` 读取。
- **Release 附件必须 ASCII 名**：中文名会被 GitHub 截断/吞掉，始终用 `bible-teleprompter_vX.Y.Z.exe`。
- **`.sh` 必须 LF 换行**：Windows 默认转 CRLF 会让云 Mac 报 `\r: command not found`，已用 `.gitattributes` 强制。
- **macOS 不要加 `--collect-all webview`**：会把 Windows 专有依赖（pythonnet 等）收进来导致失败；只加 `--hidden-import webview.platforms.cocoa`。
- **Windows runner 控制台是 cp1252**：Python `print` 中文会 `UnicodeEncodeError` 让构建失败；workflow 已设 `PYTHONUTF8=1`，两个 `make_*.py` 日志用纯 ASCII。
- **spec 里 `SPECPATH` 在 PyInstaller 6.22 是目录不是文件路径**：`bible-teleprompter.spec` 已兼容两种写法（遇到过 `FileNotFoundError: version.json`）。
- **macOS 系统 WebKit 不支持 CSS 容器查询 `cqw`**：`clamp(72px, 9cqw, 96px)` 整条被丢弃 → `grid-template-columns` 失效 → 网格塌成单列（目录按钮占满整行）。已改用 JS 实测宽度写入 CSS 变量 `--pw`，**不要再引入 `cqw` / `container-type`**。
- **`remote rejected (failed)` 是 GitHub 侧瞬时故障**：不是本地网络或凭据问题，重试一次通常就好，别急着改 PAT/代理。
