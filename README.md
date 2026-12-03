# NiceServer releases

[中文](#中文) · [English](#english)

## 中文

这里发布“服务器小助手”（NiceServer）的 Windows 安装包。源码在另一个私有仓库里。

### 第一次安装

1. 在右侧 **Releases** 里打开最新版本，下载 `NiceServer-X.Y.Z-win-x64.msi`。
2. 双击安装。程序装在当前用户目录下，不需要管理员权限，也不需要联网。
3. 装好后，桌面和开始菜单会出现“服务器小助手”。

已经装了 1.0.0 或 1.1.0 的电脑，需要按上面的步骤手动安装一次 1.2.0。之后的版本会自动更新。

### 自动更新

从 1.2.0 起，程序会在启动时和之后大约每 6 小时检查一次这个仓库。发现新版本后：

- 在后台下载安装包，下载前会先核对签名；
- 关闭程序时自动静默安装，下次打开就是新版本；
- 也可以点顶栏的“新版本 X.Y.Z · 重启更新”立即更新，更新后程序会自动重新打开；
- 有上传、下载等操作正在进行时不会更新；
- 更新前会自动备份作业记录数据库。

在“设置 → 更新”里可以查看当前版本、手动检查更新，或关闭自动更新。如果实验室网络连不上 GitHub，那里会显示原因，程序其他功能照常使用。

### 每个版本包含的文件

- `NiceServer-X.Y.Z-win-x64.msi`：安装包
- `NiceServer-X.Y.Z.manifest.json`：版本号、文件名、大小和 SHA-256
- `NiceServer-X.Y.Z.manifest.sig`：清单的 Ed25519 签名

程序只安装签名有效、且大小和 SHA-256 都与清单一致的安装包。签名公钥指纹：`d27ac9326315048b`。

手动下载的安装包可以这样核对，结果应与清单里的 `sha256` 一致：

```powershell
(Get-FileHash .\NiceServer-X.Y.Z-win-x64.msi -Algorithm SHA256).Hash
```

## English

Installers for 服务器小助手 (NiceServer). The source code lives in a separate private repository.

Each release `vX.Y.Z` has three files:

- `NiceServer-X.Y.Z-win-x64.msi`: the per-user Windows installer
- `NiceServer-X.Y.Z.manifest.json`: version, file name, size and SHA-256 of the installer
- `NiceServer-X.Y.Z.manifest.sig`: an Ed25519 signature of the manifest

Installed copies (1.2.0 and later) check this repository for new releases. Before installing anything, they verify the signature against the public key built into the app, then check the installer's size and SHA-256 against the manifest.

Release signing key fingerprint (first 16 hex digits of the SHA-256 of the raw public key): `d27ac9326315048b`

### Installing by hand

Download the `.msi` and double-click it. Copies on 1.0.0 or 1.1.0 need to do this once; after that, updates install automatically when the app closes. To check a download, compare the installer's SHA-256 with the `sha256` value in the manifest:

```powershell
(Get-FileHash .\NiceServer-X.Y.Z-win-x64.msi -Algorithm SHA256).Hash
```
