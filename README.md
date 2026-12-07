# 服务器小助手 · NiceServer

[中文说明书](#中文说明书) · [English](#english)

在 Windows 上准备、上传、提交和诊断 Abaqus PBS 作业的桌面工具：扫描算例、一键生成 PBS 脚本、上传并提交、跟踪作业状态、下载结果、诊断异常退出。

**[⬇ 下载最新版本](https://github.com/TedzzZhang/NiceServer/releases/latest)**：打开后在 Assets 里下载 `NiceServer-X.Y.Z-win-x64.msi`，另外两个文件是给程序校验用的，不用管。

---

## 中文说明书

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
每个版本附带 `.manifest.json`（版本号、文件名、大小、SHA-256）和 `.manifest.sig`（Ed25519 签名）。在 PowerShell 里运行下面的命令，结果应与清单里的 `sha256` 一致：

```powershell
(Get-FileHash .\NiceServer-X.Y.Z-win-x64.msi -Algorithm SHA256).Hash
```

签名公钥指纹：`d27ac9326315048b`。自动更新时程序会自动完成签名和哈希校验。

---

## English

**服务器小助手 (NiceServer)** is a Windows desktop tool for preparing, uploading, submitting and diagnosing Abaqus PBS jobs. The UI is in Simplified Chinese. The source code lives in a separate private repository; this repository hosts the installers and the user guide.

### Install

Download `NiceServer-X.Y.Z-win-x64.msi` from the [latest release](https://github.com/TedzzZhang/NiceServer/releases/latest) and double-click it. It installs per user (no admin rights, no network needed). Copies on 1.0.0 or 1.1.0 need to install once by hand; from 1.2.0 on, updates install automatically when the app closes.

### Workflow

1. **连接 (Connect)**: enter SSH host, port, user and key or password; verify the SHA256 host fingerprint on first connect.
2. **Step 1**: scan a local case folder, generate PBS scripts from the standard template (queue, node, cores), or edit resources of existing scripts.
3. **Step 2**: upload in-app (preview, then upload or upload-and-submit) or via FileZilla.
4. **Step 3**: scan the remote folder, select cases and submit. Each submission gets a local serial number recorded with its PBS job ID.
5. **Job records**: track status and resource usage, read log evidence, download results, move remote files to a recoverable trash.
6. **Diagnosis**: diagnose failed runs remotely or from a downloaded local copy, and copy an editable AI prompt that bundles the case info, resources, solver progress and error lines.

The app does not cancel running jobs; use `qdel` on the server for that.

### Release files

Each release `vX.Y.Z` contains the installer, `NiceServer-X.Y.Z.manifest.json` (version, file name, size, SHA-256) and `NiceServer-X.Y.Z.manifest.sig` (Ed25519 signature of the manifest). Installed copies verify the signature against the built-in public key, then check size and SHA-256, before installing. Signing key fingerprint: `d27ac9326315048b`.
