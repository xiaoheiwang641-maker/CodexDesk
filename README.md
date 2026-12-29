# CodexDesk · Codex 账号与用量

在 Windows 上查看各个 Codex 账号的剩余额度和本地重置时间。可以先添加账号，等手头的任务结束再切换。

**[直接下载 Windows 应用程序（EXE）](https://github.com/xiaoheiwang641-maker/CodexDesk/releases/download/v2.1.3/CodexDesk.exe)**　·　[下载程序和使用说明（ZIP）](https://github.com/xiaoheiwang641-maker/CodexDesk/releases/download/v2.1.3/CodexDesk-v2.1.3-windows-x64.zip)　·　[版本与校验值](https://github.com/xiaoheiwang641-maker/CodexDesk/releases/tag/v2.1.3)　·　[使用说明](GUIDE.md)

![CodexDesk 在一个窗口内显示三个模拟账号的用量、重置时间和切换按钮](dashboard.png)

*图中的邮箱、用量和时间均为演示数据。CodexDesk 是独立开发的第三方工具，与 OpenAI 无隶属关系。*

## 开始使用

1. 准备 Windows x64、.NET Framework 4.8 和 Microsoft Store 安装的 x64 版 Codex。先在 Codex 里完成首次登录。
2. 下载 EXE 或 ZIP，先核对校验值。若下载的是 ZIP，请先解压。以普通用户身份运行 `CodexDesk.exe`，无需安装服务。
3. 点 **核对登录**，确认默认账号。点 **查额度** 查看该账号的剩余百分比和本地重置时间。

| 你想做的事 | 选哪个按钮 |
| --- | --- |
| 保存另一个登录，继续当前任务 | **＋ 添加账号**，在本机浏览器完成授权 |
| 更换某一行保存的登录 | **更换登录**，先核对编号。操作默认行时需要退出 Codex |
| 将已添加的账号用于桌面应用 | 保存任务后点 **切换账号**，等 Codex 重开并核对账号 |
| 看所有可用账号的剩余额度 | **刷新全部**，跳过已暂停或需要重新登录的账号 |
| 在分享屏幕时保护隐私 | 勾选 **隐藏邮箱**，仅本次运行有效 |

## 使用前请了解

- **切换会更改本机默认登录**，也可能影响共用该登录的命令行工具和编辑器。已有项目和历史保留在同一台电脑上。仅在这些账号都有权访问同一批资料时使用。
- **登录文件包含敏感信息**。本工具使用 Windows 用户目录权限保护备用登录，未额外加密。请阅读[本地数据说明](GUIDE.md#本地数据与隐私)，不要分享登录目录、授权链接或验证码。
- **用一次** 在确认后会发送一条真实的短请求，可能消耗额度。单纯查看用量请选 **查额度**。
- 账号权限、设备限制和用量由服务端决定。本工具不自动轮换账号，不修改设备标识。

## 关于下载

本仓库用于发布 Windows 程序和文档，应用源码未上传。GitHub 在 Releases 中自动生成的 `Source code` 归档只包含仓库里的公开资料。**请从页面顶部下载 EXE 或 ZIP，两者包含相同的应用程序。**

此版本未使用代码签名证书。请从本仓库的 Releases 下载，核对 SHA-256。遇到问题时，请仅提供程序版本、Windows 版本、复现步骤和脱敏后的错误提示。
