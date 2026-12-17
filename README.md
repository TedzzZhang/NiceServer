# 服务器小助手 · NiceServer

[中文说明书](#中文说明书) · [English](#english)

在 Windows 上准备、提交、诊断 Abaqus PBS 作业，在 Android 手机上查看进度、分析报错、读取可用节点并接收状态通知。两端都可以直接连接服务器。

| 平台 · Platform | 下载 · Download | 使用说明 · Guide |
| --- | --- | --- |
| Windows x64 | [最新版 · Latest MSI](https://github.com/TedzzZhang/NiceServer/releases/latest) | [中文](#windows-桌面端) · [English](#windows-desktop) |
| Android 8.0+ | **[Niceserver 0.3.0 预览版 · Preview APK](https://github.com/TedzzZhang/NiceServer/releases/download/android-v0.3.0/Niceserver-0.3.0-android.apk)** | [中文](#android-手机端) · [English](#android-app) |

[Android 版本说明 · Release notes](https://github.com/TedzzZhang/NiceServer/releases/tag/android-v0.3.0) · [APK SHA-256](https://github.com/TedzzZhang/NiceServer/releases/download/android-v0.3.0/Niceserver-0.3.0-android.apk.sha256)

---

## 中文说明书

### Android 手机端

**[下载签名 APK](https://github.com/TedzzZhang/NiceServer/releases/download/android-v0.3.0/Niceserver-0.3.0-android.apk)**，在手机上打开并按系统提示安装。需要时仅允许用于打开此文件的应用安装 APK。旧版用户请先覆盖安装 0.3.0，原有设置会保留。

1. 首次打开会显示**演示数据**。点“推进演示”可体验状态变化。连接后，手机独立读取服务器，电脑无需保持开机。
2. 打开 **设置 → 连接服务器**，填写 SSH 地址、端口、用户名、密码。点“测试连接”，向管理员核对主机 SHA-256 指纹，确认一致后再选择“保存并连接”。手机需要能访问集群。凭据由手机本机加密保存。
3. 在**作业**页点 **选择文件夹**，进入服务器上的算例目录并点 **选择此文件夹**。应用按 PBS 工作目录筛选作业，自动查找求解文件时最多向下扫描 3 层。点已选目录可以更换或取消绑定。未绑定时按当前账号查看 PBS 作业。
4. 点状态数量筛选作业，点作业查看详情、资源和可读取的日志。在**节点**页查看可用节点及空闲核数。手机端为只读工具。
5. 在 **设置 → 系统通知** 中允许通知，按需开启开始、完成、失败、取消和进度阈值提醒。点击通知可直接打开相应作业。

进度条显示 Abaqus **当前分析步** 的进度，需要能从 `.sta` 和 `.inp` 取得有效数据。“仅文件”表示发现了求解记录，无法据此确认作业仍在运行。此类记录不会触发 PBS 状态通知。作业离开队列后缺少结束证据时显示“待确认”。

前台默认每 30 秒刷新，可手动刷新或调整间隔。约每 5 分钟重新查找文件，首页手动刷新可立即重新扫描。后台通过 Android WorkManager 约每 15 分钟检查一次，网络、省电和休眠可能延迟提醒。服务器需能通过 SSH 执行 `qstat -f`，节点信息来自 `pbsnodes -a`，目录与求解文件通过 SFTP 读取。

#### 手机自动更新

在 **设置 → 应用更新** 查看版本、点 **立即检查**，或关闭默认开启的 **自动检查并下载**。手机进入前台时会检查，成功后 6 小时内跳过重复查询。联网时后台约每 12 小时检查一次。下载可能使用移动数据，需要能访问 GitHub。

新版下载完成后会核对文件摘要、应用包名、版本和签名。点 **安装更新**，按 Android 提示确认。第一次可能需要允许 Niceserver 安装未知应用。点 **稍后** 可回到设置页继续安装。更新与作业监控互相独立。

设置页下方的 **作者介绍** 里可以打开 [TedZhang 的 GitHub 主页](https://github.com/TedzzZhang)。

#### 诊断与分析

- **分析一条作业**。点 **作业 → 作业详情 → 查看诊断**。对照 PBS 记录和求解日志，区分求解完成、错误、超时、取消和证据冲突。点 **查看上下文** 核对文件名、报错原句和前后行。
- **分析一个结果文件夹**。在底部 **诊断** 选择 **选择服务器文件夹 → 诊断此文件夹**，或点 **选择手机文件夹** 离线查看已下载的算例。请选择包含结果文件的那一层，有多个算例时再选要看的对象。单次诊断不会更换首页监控目录。
- **分析步** 显示 Standard 或 Explicit 的最后增量、步时间和可解析的 INP 步定义。**资源** 显示当前步估时、CPU 与内存用量，可按需查询目录大小和服务器空间。未读到个人配额时会标明显示的是整个文件系统的空间。
- **PBS 检查** 核对脚本、队列、核数、输入文件和子程序。可在 **诊断设置** 修改本站参考值与提示词模板。**预览 AI 排查提示词** 在手机本地生成可编辑的文本，默认隐藏常见标识。复制前请核对敏感信息。应用不会自动发送日志给 AI 服务。

报告读取 `.sta`、`.msg`、`.dat`、`.log`、PBS 输出等文本的末尾片段。每个服务器日志最多读取 96 KiB，手机日志最多 128 KiB。手机不读取 Windows 提交前快照或 ODB 场数据。脚本被改写或多个作业可能共用同一份输出时，无法核实的文件可单独查看。请结合原始文件确认结果。独立诊断不会修改 PBS 状态或触发通知。

### Windows 桌面端

打开 [Windows 最新版](https://github.com/TedzzZhang/NiceServer/releases/latest)，从 Assets 下载 `NiceServer-X.Y.Z-win-x64.msi`。另外两个文件供桌面程序校验更新。

### 目录

1. [安装](#1-安装)
2. [连接服务器](#2-连接服务器)
3. [第 1 步：扫描本地算例、生成 PBS](#3-第-1-步扫描本地算例生成-pbs)
4. [第 2 步：上传](#4-第-2-步上传)
5. [第 3 步：提交](#5-第-3-步提交)
6. [作业记录：查看进度、下载结果](#6-作业记录查看进度下载结果)
7. [队列与节点、回传诊断](#7-队列与节点回传诊断)
8. [设置](#8-设置)
9. [自动更新](#9-自动更新)
10. [数据位置、换电脑、卸载](#10-数据位置换电脑卸载)
11. [常见问题](#11-常见问题)

### 1. 安装

1. 打开 [最新版本](https://github.com/TedzzZhang/NiceServer/releases/latest)，下载 `NiceServer-X.Y.Z-win-x64.msi`。
2. 双击安装。需要 64 位 Windows；程序装在当前用户目录下，**不需要管理员权限，也不需要联网**（安装包自带 Python 和 SSH 组件）。
3. 装好后，桌面和开始菜单会出现“服务器小助手”。双击打开即可；再次双击会切回已经打开的窗口。

> 已经装了 1.0.0 或 1.1.0 的电脑，需要按上面的步骤手动安装一次新版本。从 1.2.0 起会自动更新。

关闭窗口只会停止本机程序，已经提交到服务器的作业照常由 PBS 运行。

### 2. 连接服务器

点顶栏的 **连接**，填写平时用 SSH 登录的信息：

| 项目 | 说明 |
|---|---|
| 服务器地址 | 例如 `192.168.x.x` 或主机名 |
| 端口 | 一般是 `22` |
| SSH 用户名 | 你在服务器上的账号 |
| 私钥文件（可选） | 用密钥登录时选择私钥文件 |
| 密码（可选） | 用密码登录时填写 |

第一次连接时会显示服务器的 **SHA256 主机指纹**，请与管理员给的指纹核对一致后，再点“确认指纹并连接”。以后连接同一台服务器不再询问。

不用连接也能做的事：扫描本地算例、生成和修改 PBS、查看和整理本地作业记录。

### 3. 第 1 步：扫描本地算例、生成 PBS

**扫描**：填写本地算例的根目录（或点“最近扫描”里 7 天内用过的目录），点“扫描本地 PBS”。程序会列出每个算例目录及其 PBS 脚本。

**一键生成 PBS**：

1. 点“一键生成 PBS…”，核对 **队列**、**节点编号**、**核数** 和用户子程序。
2. 节点框已带固定前缀 `node`，填 `06` 就是 `node06`。
3. 缺少 PBS 的算例默认勾选。要重写已有脚本，在预览中核对文件名并勾选覆盖，程序会按标准模板替换整个脚本。
4. 预览之后如果原文件又被改动，需要重新预览。

**修改已有 PBS 的资源**：勾选要改的 PBS，连接服务器后可以点“扫描空闲节点”，从列表里选节点，自动带入当时的空闲核数；也可以手动填写。**点“保存所选 PBS”才会真正写入文件。**

> 每个作业请放在独立的算例目录里，一个目录一个 INP，便于分别提交和追踪。

### 4. 第 2 步：上传

两种方式任选：

- **在程序里上传**：选择远端目标文件夹，点“预览上传”核对文件清单，然后选“只上传”或“上传并提交…”。
- **用 FileZilla 上传**：点顶栏“打开 FileZilla”，把算例文件夹拖到服务器上自己的目录。每个算例用独立的子目录。程序会自动找到 FileZilla；便携版或自定义安装位置可以在“设置”里指定 `filezilla.exe`。

### 5. 第 3 步：提交

1. 点“扫描远端并去提交”，或选“扫描上次上传的文件夹”。
2. 勾选要提交的算例，点“提交所选算例”。
3. 批量提交时每一项单独显示结果（成功的作业号或失败原因）。

每次提交前程序会分配一个**本地序号**；收到 PBS 回执后，作业号、序号、仿真名、服务器账号、远端目录、PBS 文件和提交参数会存成同一条记录。重复提交同一算例时，程序会提示你核对旧记录，确认后另分配新序号。

如果提交时网络中断，这条记录会标成“回执待核对”，序号保留。查到实际作业号后可以补登记；只有人工确认确实没提交成功时，才释放这个序号。

### 6. 作业记录：查看进度、下载结果

“作业记录”按状态分组：**全部 / 已提交·进行中 / 回执待核对 / 求解完成 / 异常·被拒·待确认 / 已取消**。可以按本地序号、PBS 作业号或仿真名搜索；打开“自动刷新”可以定时更新状态。

- **详情**：查看作业号、进度、资源用量（内存、虚拟内存、CPU 时间、墙钟时间，来自 `qstat -f`）、日志依据（原文句子和出处文件）和结果目录；路径可以一键复制。
- **下载结果**：已结束的作业在操作栏或详情里点“下载结果…”，选本地保存位置，预览清单后开始下载。运行中的作业可以下载当前快照。多个作业一起下载：勾选后用顶部的“下载结果…”。
- **删除远端文件…**：默认移入服务器上的 `~/.abaqus_jobs_trash/` 回收站，可以在“连接 → 远端回收站”里还原或清空。
- **删除本地记录…**：只从本机列表里移除，不影响服务器上的作业和文件，离线也能操作。

### 7. 队列与节点、回传诊断

- **队列与节点**：点“读取队列与节点”，查看服务器作业队列，以及每个节点的“空闲 / 总核数”、可用内存和总内存，方便挑节点。
- **诊断**：作业异常退出时，程序会读取这次作业相关的日志片段（每个文件最多最后 96 KiB），给出结论，并附上原文和出处文件，例如在哪一步、第几个增量、因什么信号退出。
- **回传诊断（离线）**：结果已经下载到本地时，可以选中本地的单次运行目录做“离线诊断本地副本”，不需要连接服务器，也不用打开 ODB。
- **复制给 AI 的提示词**：诊断后点“离线诊断 / 提示词”，程序会把算例信息、PBS 资源、资源用量、求解进度和报错原文整理成一段提示词。可以先在“提示词（可编辑）”里修改，再一键复制，粘贴给 Claude、ChatGPT 等 AI 帮忙分析原因。

### 8. 设置

点右上角 **设置**：

- **外观模式**：跟随系统 / 浅色 / 深色。
- **FileZilla 程序位置**：自动查找，或手动指定 `filezilla.exe`。
- **更新**：查看当前版本、检查更新、开关自动更新。
- **显示趣味语句**：默认关闭，打开后空白处和等待时会显示短句。

### 9. 自动更新

从 1.2.0 起，程序在启动时和之后约每 6 小时检查一次本仓库的新版本。发现新版本后：

- 在后台下载安装包，下载前先核对签名；
- 关闭程序时自动静默安装，下次打开就是新版本；
- 也可以点顶栏的“新版本 X.Y.Z · 重启更新”立即更新，更新后自动重新打开；
- 有上传、下载等操作正在进行时不会更新；
- 更新前自动备份作业记录数据库。

实验室网络连不上 GitHub 时，“设置 → 更新”里会显示原因，其他功能照常使用。此时可以在能上网的电脑上下载 MSI，拷过去手动安装。

### 10. 数据位置、换电脑、卸载

| 内容 | 位置 |
|---|---|
| 作业记录库 | `%LOCALAPPDATA%\SoftMaterialContact\ServerJobs\jobs.sqlite3` |
| 启动日志 | `%LOCALAPPDATA%\SoftMaterialContact\ServerJobs\desktop.log` |
| 更新安装日志 | `%LOCALAPPDATA%\SoftMaterialContact\ServerJobs\updates\install.log` |

- **换电脑**：先关闭程序，把 `jobs.sqlite3` 复制到新电脑的同一位置。
- **卸载**：Windows“设置 → 应用”里找到“服务器小助手”，选择“卸载”。作业记录和连接配置会保留。

### 11. 常见问题

**连接时提示主机指纹不一致？**
不要继续连接，先联系服务器管理员确认。可能是服务器重装过，也可能是网络被劫持。

**提交后一直显示“回执待核对”？**
提交时连接中断了。去服务器上用 `qstat` 查一下实际作业号，再在记录里补登记。

**自动更新失败？**
看“设置 → 更新”里的原因和 `updates\install.log`。也可以直接下载最新 MSI 手动安装，记录不会丢。

**手动下载的安装包怎么确认没被篡改？**
每个 Windows 版本附带 `.manifest.json`（版本号、文件名、大小、SHA-256）和 `.manifest.sig`（Ed25519 签名）。在 PowerShell 里运行下面的命令，结果应与清单里的 `sha256` 一致：

```powershell
(Get-FileHash .\NiceServer-X.Y.Z-win-x64.msi -Algorithm SHA256).Hash
```

签名公钥指纹：`d27ac9326315048b`。自动更新时程序会自动完成签名和哈希校验。

---

## English

### Android app

[Download the signed APK](https://github.com/TedzzZhang/NiceServer/releases/download/android-v0.3.0/Niceserver-0.3.0-android.apk) for Android 8.0 or later. Open it on your phone and follow the installation prompts. If needed, allow installs only for the app opening this file. Install 0.3.0 over an older signed version once to keep your settings.

1. The first launch shows **演示数据** (demo data). Tap **推进演示** to try simulated events. The phone connects directly to the cluster, so the desktop app can stay closed.
2. Open **设置 → 连接服务器** (Settings → Connect). Enter the SSH host, port, username and password. Tap **测试连接** (Test), verify the server's SHA-256 fingerprint with your administrator, then choose **保存并连接** (Save and connect). Your phone must have network access to the cluster. Credentials are encrypted on the device.
3. Under **作业** (Jobs), tap **选择文件夹** (Choose folder). Browse to a server directory and tap **选择此文件夹** (Use this folder) to filter by PBS working directory. The file search includes up to three levels of subfolders. Tap the selected directory to change or remove the filter. Without a folder the list covers your PBS account.
4. Tap a status count to filter jobs or a job to view details, resource usage and available log excerpts. **节点** (Nodes) lists available nodes and free cores. The Android app is read-only.
5. Under **设置 → 系统通知** (Settings → Notifications), allow notifications and select job starts, successful exits, failures, cancellations or a progress threshold. Tap an alert to open that job.

Percentages describe the **current Abaqus step** when the corresponding `.sta` and `.inp` files provide enough data. **仅文件** (file only) entries do not confirm an active job or trigger PBS alerts. Jobs that leave the queue without a confirmed outcome show **待确认** (unconfirmed).

Refresh manually or adjust the 30-second foreground interval. File discovery runs at five-minute intervals or on a manual refresh from Jobs. WorkManager checks roughly every 15 minutes in the background. Power management, sleep and network conditions may delay notifications. The app reads `qstat -f` and `pbsnodes -a` over SSH and uses SFTP for folders and solver files.

#### Android updates

Open **设置 → 应用更新** (Settings → App updates) to see the installed version, check now, or turn off automatic checks and downloads. The app checks on opening, with a six-hour interval after a successful check. It also checks roughly every 12 hours in the background when online. Downloads require GitHub access and may use mobile data.

After the app checks the file digest, package, version and signature, tap **安装更新** and confirm installation in Android. On the first update, allow installs from Niceserver if prompted. Tap **稍后** to install later from Settings. Job monitoring works independently of app updates.

See **作者介绍** (About the author) in Settings for [TedZhang’s GitHub profile](https://github.com/TedzzZhang).

#### Diagnostics

- Open a job and tap **查看诊断** (View report) to compare PBS status with solver output. Check for completion, errors, timeouts, cancellations and conflicting evidence. Tap **查看上下文** for the source file, exact message and surrounding lines.
- To inspect a case without a job record, open **诊断** (Diagnostics). Choose **选择服务器文件夹 → 诊断此文件夹** for a server folder or **选择手机文件夹** for a downloaded folder on your phone. Choose the directory containing the results, then select a case if prompted. This leaves the monitored folder unchanged.
- **分析步** (Steps) shows the last Standard or Explicit increment, step time and available INP step definitions. **资源** (Resources) shows current-step estimates, CPU and memory readings. Request folder size and disk space on demand. If no personal quota is available, the report labels filesystem-wide figures.
- **PBS 检查** (PBS checks) inspects the script, queue, CPU allocation, input and user subroutine. **诊断设置** lets you edit site defaults and the prompt template. **预览 AI 排查提示词** creates an editable prompt locally with common identifiers hidden by default. Review it before copying. The app does not send logs to an AI service.

Reports use tails of `.sta`, `.msg`, `.dat`, `.log` and other text outputs, including numbered PBS files. Each log is limited to 96 KiB on the server or 128 KiB on the phone. The app has no Windows pre-submission snapshots and does not read ODB field data. If scripts changed or jobs may share output, inspect ambiguous files separately. Confirm the result against the original files. Standalone reports do not change PBS status or trigger notifications.

### Windows desktop

Open the [latest Windows release](https://github.com/TedzzZhang/NiceServer/releases/latest) and download `NiceServer-X.Y.Z-win-x64.msi` under Assets. The desktop app uses the two companion files to verify updates.

**服务器小助手 (NiceServer)** is a Windows desktop tool for preparing, uploading, submitting and diagnosing Abaqus PBS jobs: scan case folders, generate PBS scripts in one click, upload and submit, track job status, download results and diagnose failed runs. The source code lives in a separate private repository; this repository hosts the installers and this user guide.

The app's interface is in Simplified Chinese. This guide quotes each button or label in Chinese with an English gloss, so you can match it on screen.

### Contents

1. [Install](#1-install)
2. [Connect to the server](#2-connect-to-the-server)
3. [Step 1: Scan local cases and generate PBS](#3-step-1-scan-local-cases-and-generate-pbs)
4. [Step 2: Upload](#4-step-2-upload)
5. [Step 3: Submit](#5-step-3-submit)
6. [Job records: progress and results](#6-job-records-progress-and-results)
7. [Queue, nodes and diagnosis](#7-queue-nodes-and-diagnosis)
8. [Settings](#8-settings)
9. [Automatic updates](#9-automatic-updates)
10. [Data, moving to a new PC, uninstalling](#10-data-moving-to-a-new-pc-uninstalling)
11. [FAQ](#11-faq)

### 1. Install

1. Open the [latest release](https://github.com/TedzzZhang/NiceServer/releases/latest) and download `NiceServer-X.Y.Z-win-x64.msi`. The other two files are used by the app for verification; you can ignore them.
2. Double-click the installer. It needs 64-bit Windows and installs for the current user only: **no administrator rights and no network connection are required** (Python and the SSH components are bundled).
3. A shortcut named “服务器小助手” appears on the desktop and in the Start menu. Double-click to open it; double-clicking again brings the open window to the front.

> PCs with 1.0.0 or 1.1.0 need to install a newer version by hand once. From 1.2.0 on, updates install automatically.

Closing the window only stops the app on your PC. Jobs already submitted keep running under PBS on the server.

### 2. Connect to the server

Click **连接 (Connect)** in the top bar and enter the details you normally use for SSH:

| Field | Meaning |
|---|---|
| 服务器地址 (Server address) | e.g. `192.168.x.x` or a host name |
| 端口 (Port) | usually `22` |
| SSH 用户名 (SSH user name) | your account on the server |
| 私钥文件（可选）(Private key, optional) | pick your key file if you log in with a key |
| 密码（可选）(Password, optional) | fill in if you log in with a password |

On first connection the app shows the server's **SHA256 host fingerprint**. Check that it matches the fingerprint from your administrator, then click **确认指纹并连接 (Confirm fingerprint and connect)**. You are not asked again for the same server.

Without connecting you can still scan local cases, generate and edit PBS scripts, and view or tidy your local job records.

### 3. Step 1: Scan local cases and generate PBS

**Scan**: enter the root folder of your local cases (or click a folder under **最近扫描 (Recent scans)**, which lists folders used in the last 7 days), then click **扫描本地 PBS (Scan local PBS)**. The app lists each case folder and its PBS script.

**Generate PBS in one click**:

1. Click **一键生成 PBS… (Generate PBS…)** and check the **队列 (queue)**, **节点编号 (node number)**, **核数 (cores)** and user subroutine.
2. The node box already has the fixed prefix `node`: entering `06` means `node06`.
3. Cases without a PBS script are ticked by default. To rewrite an existing script, check the target file name in the preview and tick overwrite; the app replaces the whole script with the standard template.
4. If the original file changes after you preview, preview again.

**Edit resources of existing PBS scripts**: tick the scripts to change. Once connected, click **扫描空闲节点 (Scan idle nodes)** and pick a node from the list; its current idle core count is filled in. You can also type values by hand. **Nothing is written until you click 保存所选 PBS (Save selected PBS).**

> Keep each job in its own case folder, one INP per folder, so jobs can be submitted and tracked separately.

### 4. Step 2: Upload

Use either method:

- **Upload in the app**: choose the remote target folder, click **预览上传 (Preview upload)** to check the file list, then choose **只上传 (Upload only)** or **上传并提交… (Upload and submit…)**.
- **Upload with FileZilla**: click **打开 FileZilla (Open FileZilla)** in the top bar and drag your case folders into your directory on the server, one subfolder per case. The app finds FileZilla automatically; for a portable or custom install, set `filezilla.exe` under Settings.

### 5. Step 3: Submit

1. Click **扫描远端并去提交 (Scan remote and go to submit)**, or **扫描上次上传的文件夹 (Scan the last uploaded folder)**.
2. Tick the cases to submit and click **提交所选算例 (Submit selected cases)**.
3. In a batch, each item shows its own result: the job ID on success, or the reason it failed.

Before each submission the app assigns a **local serial number**. When PBS returns a receipt, the job ID, serial, simulation name, server account, remote folder, PBS file and submission parameters are saved as one record. If you submit the same case again, the app asks you to check the earlier record first and gives the rerun a new serial once you confirm.

If the connection drops during submission, the record is marked **回执待核对 (Receipt to be verified)** and the serial is kept. Once you find the real job ID you can register it; release the serial only after confirming by hand that the job really was not submitted.

### 6. Job records: progress and results

Job records are grouped by status: **全部 (All) / 已提交·进行中 (Submitted / running) / 回执待核对 (Receipt to be verified) / 求解完成 (Solved) / 异常·被拒·待确认 (Abnormal / rejected / to confirm) / 已取消 (Cancelled)**. Search by local serial, PBS job ID or simulation name; turn on **自动刷新 (Auto refresh)** to update status periodically.

- **详情 (Details)**: job ID, progress, resource usage (memory, virtual memory, CPU time and walltime, from `qstat -f`), log evidence (the original sentence and the file it came from) and the result folder. Paths can be copied in one click.
- **下载结果… (Download results…)**: for a finished job, click it in the action bar or in Details, choose a local folder, review the file list and start. For a running job you can download the current snapshot. To download several jobs at once, tick them and use **下载结果…** at the top.
- **删除远端文件… (Delete remote files…)**: files are moved to a recycle bin on the server, `~/.abaqus_jobs_trash/`, by default. Restore or empty it under **连接 → 远端回收站 (Connect → Remote recycle bin)**.
- **删除本地记录… (Delete local records…)**: removes entries from your local list only. Jobs and files on the server are not touched, and this works offline.

### 7. Queue, nodes and diagnosis

- **队列与节点 (Queue and nodes)**: click **读取队列与节点 (Read queue and nodes)** to see the server's job queue and, for each node, idle / total cores, available memory and total memory, to help pick a node.
- **诊断 (Diagnose)**: when a job exits abnormally, the app reads the log excerpts for that job (at most the last 96 KiB of each file) and gives a verdict with the original lines and their source files, e.g. which step, which increment, and which signal ended the run.
- **回传诊断 (Offline diagnosis)**: once results are downloaded, pick a local single-run folder and use **离线诊断本地副本 (Diagnose local copy offline)**. No server connection is needed and no ODB is opened.
- **复制给 AI 的提示词 (Copy prompt for AI)**: after diagnosing, click **离线诊断 / 提示词 (Offline diagnosis / prompt)**. The app assembles the case info, PBS resources, resource usage, solver progress and error lines into a prompt. Edit it in **提示词（可编辑）(Prompt, editable)** if you like, copy it, and paste it into Claude, ChatGPT or another AI to help find the cause.

The app does not cancel running jobs; use `qdel` on the server for that.

### 8. Settings

Click **设置 (Settings)** at the top right:

- **外观模式 (Appearance)**: 跟随系统 (follow system) / 浅色模式 (light) / 深色模式 (dark).
- **FileZilla 程序位置 (FileZilla location)**: find automatically, or point to `filezilla.exe`.
- **更新 (Updates)**: see the current version, check for updates, turn automatic updates on or off.
- **显示趣味语句 (Show fun quotes)**: off by default; when on, short quotes appear in empty areas and while waiting.

### 9. Automatic updates

From 1.2.0 on, the app checks this repository for a new version at startup and about every 6 hours after that. When it finds one:

- it downloads the installer in the background and verifies the signature first;
- it installs silently when you close the app, so the next launch runs the new version;
- or click **新版本 X.Y.Z · 重启更新 (New version X.Y.Z · Restart to update)** in the top bar to update now; the app reopens afterwards;
- it does not update while an upload or download is running;
- it backs up the job record database before updating.

If the lab network cannot reach GitHub, **设置 → 更新** shows why, and everything else keeps working. In that case, download the MSI on a PC with internet access and install it by hand.

### 10. Data, moving to a new PC, uninstalling

| Item | Location |
|---|---|
| Job record database | `%LOCALAPPDATA%\SoftMaterialContact\ServerJobs\jobs.sqlite3` |
| Startup log | `%LOCALAPPDATA%\SoftMaterialContact\ServerJobs\desktop.log` |
| Update install log | `%LOCALAPPDATA%\SoftMaterialContact\ServerJobs\updates\install.log` |

- **Moving to a new PC**: close the app, then copy `jobs.sqlite3` to the same location on the new PC.
- **Uninstalling**: in Windows **Settings → Apps**, find “服务器小助手” and choose **Uninstall**. Job records and connection settings are kept.

### 11. FAQ

**The host fingerprint does not match when connecting?**
Do not connect. Ask the server administrator first: the server may have been reinstalled, or the connection may be intercepted.

**A job stays at 回执待核对 (Receipt to be verified)?**
The connection dropped during submission. Look up the real job ID on the server with `qstat`, then register it in the record.

**An automatic update failed?**
Check the reason under **设置 → 更新** and in `updates\install.log`. You can also download the latest MSI and install it by hand; your records are kept.

**How do I check that a downloaded installer has not been tampered with?**
Each Windows release includes `.manifest.json` (version, file name, size, SHA-256) and `.manifest.sig` (Ed25519 signature). Run the command below in PowerShell; the result should match the `sha256` value in the manifest:

```powershell
(Get-FileHash .\NiceServer-X.Y.Z-win-x64.msi -Algorithm SHA256).Hash
```

Signing key fingerprint (first 16 hex digits of the SHA-256 of the raw public key): `d27ac9326315048b`. Automatic updates verify the signature and hash for you.
