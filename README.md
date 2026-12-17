# NiceServer · 服务器小助手

用电脑提交 Abaqus 作业，用手机看进度、查报错、收通知。

| 下载安装包 · Download | 安装方法 |
| --- | --- |
| **[Windows 64 位 · 下载 MSI](https://github.com/TedzzZhang/NiceServer/releases/download/v1.2.0/NiceServer-1.2.0-win-x64.msi)** | 双击安装包，装好后打开桌面的「服务器小助手」。 |
| **[Android 8.0 及以上 · 下载 APK](https://github.com/TedzzZhang/NiceServer/releases/download/android-v0.3.0/Niceserver-0.3.0-android.apk)** | 在手机上打开安装包，按提示安装。已有旧版可直接覆盖安装。 |

首次连接前，确认设备能访问服务器，准备好服务器地址、端口、账号和密码。首次出现服务器指纹时，和管理员核对后再确认。

## Windows 桌面端

1. 点右上角 **连接**，填写服务器信息并登录。
2. 在 **准备与上传** 选择本地算例文件夹，点 **扫描本地 PBS**。还没有脚本就点 **一键生成 PBS**，选好节点和核数，预览后生成。
3. 选择服务器上的目标文件夹，点 **预览上传**，确认文件后点 **上传并提交**。
4. 在 **作业记录** 查看进度。计算结束后点 **下载结果**，选择保存位置。

## Android 手机端

1. 首次打开会看到演示数据。进入 **设置 → 连接服务器**，填写登录信息，点 **测试连接 → 保存并连接**。
2. 在 **作业 → 选择文件夹** 打开服务器上存放算例的目录，点 **选择此文件夹**。手机会自动刷新进度，电脑可以关机。
3. 点作业看详情，遇到报错点 **查看诊断**。想收到开始、完成或失败提醒，在 **设置 → 系统通知** 里开启。

<details>
<summary>English quick start</summary>

### Windows desktop

Download the MSI above, double-click it and open **服务器小助手**. Select **连接** to sign in. Verify the server fingerprint with your administrator on first use.

Choose your local case folder and click **扫描本地 PBS**. If you need a script, select **一键生成 PBS**. Choose a server folder, click **预览上传**, then **上传并提交**. Track jobs and download results under **作业记录**.

### Android app

Open the APK above on your phone and follow the installation prompts. The app starts in demo mode. Sign in under **设置 → 连接服务器**, then go to **作业 → 选择文件夹** and select your server folder. Tap a job for progress or **查看诊断** for errors. Enable alerts under **设置 → 系统通知**.

</details>
