# Muse 桌面端部署安装

在 Windows 上用月域（内测版）开源的一键安装助手，下载、安装并部署 Meta 官方 Muse 桌面端，并补上桌面快捷方式和官方图标。

来源：
- 抖音作品：月域（内测版）《Muse桌面端装不上？一键安装助手开源了》
- 仓库：https://github.com/170KK/muse-windows-installer
- 安装包：https://github.com/170KK/muse-windows-installer/releases/latest/download/Muse-OneClick-Windows-x64.zip

这是非官方安装助手。它从微软更新服务下载官方 Muse 包（产品 ID 9PPFK9B2FP5M，包名 Facebook.Muse），并校验签名和发布者。它不能提供地区资格、账号或订阅。

## 适用环境

- Windows 10 2004（内部版本 19041）及以上，或 Windows 11
- Intel / AMD 64 位
- 能访问微软服务的网络；如使用代理，先打开系统代理
- 大约预留 2 GB 空间
- 不需要另外安装 Python、Git、Node.js 或 WinGet

## 安装步骤

1. 下载最新的 `Muse-OneClick-Windows-x64.zip`（约 11 MB）。
2. 右键选择「全部解压」。用 WinRAR 时，打开压缩包后点「解压到」再确定。不要在压缩包窗口里直接运行。
3. 打开解压后的文件夹，双击 **一键安装启动器.cmd**。如果系统隐藏了扩展名，找灰色齿轮图标的那个，不要点蓝色的 Install-Muse。
4. 等待它检查并下载缺少的组件。下载过程中不要关窗口。
5. 看到 Muse 窗口打开即可。以后从开始菜单搜索 Muse 启动，不必再运行安装器。

只检查、不安装：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Install-Muse.ps1 -CheckOnly
```

## 安装器会做什么

- 检查当前用户是否已安装 Muse、Windows App Runtime 2、WebView2，只下载缺少的组件。
- 已装好时再次运行只检查窗口，不重复安装，也不会自动升级已有 Muse，不会卸载其他程序。
- 下载的 Muse 包必须通过签名、发布者和应用身份检查。不要关闭签名校验。
- 首次启动若微软许可服务被解析到 198.18.0.0/15，且连接检查失败，脚本可能请求管理员权限，临时写入带 `# Muse temporary` 标记的 hosts 记录，结束后自动还原。可以拒绝，脚本会继续尝试直接启动。不要强制结束这个网络助手。

## 桌面快捷方式

安装器不会在桌面创建快捷方式。需要时自己建一个：

- 目标：`explorer.exe`
- 参数：`shell:AppsFolder\Facebook.Muse_8xx8rvfyw5nnt!App`

如果快捷方式图标变成了程序自带的灰色图标，不要用 `Muse.Root.exe` 当图标。官方图标在安装目录的 `Assets\muse.ico`。把它复制到不会随版本路径变化的位置，例如 `%LOCALAPPDATA%\MuseDesktop\muse.ico`，再把快捷方式的图标指到这个文件。官方图标是白底圆圈加蓝色 M。

安装目录示例：

`C:\Program Files\WindowsApps\Facebook.Muse_<版本>_x64__8xx8rvfyw5nnt\Assets\muse.ico`

## 排查

- 下载失败：检查代理和系统时间后重试。
- 签名校验失败：确认日期正确，更新 Windows 和受信任根证书，重新下载。
- 组件安装失败：看报错里的组件名和退出码。
- 安装成功却打不开：确认 Microsoft Store 能打开。若出现 0x800705B4 或 0x80072EFD，检查代理虚拟 IP 和微软许可域名连通性。
- 闪退 0x80131506：Muse 的 .NET 运行时异常，先检查 Windows 更新。
- 意外断电后 hosts 里若留下临时记录，先备份 hosts，再只删除带 `# Muse temporary` 标记的行。

## 本机记录（2026-12-25）

在 DESKTOP-RH5KK0O（Windows 10 专业版 64 位）用 v0.1.2 安装成功，Muse 版本 7.19.0.0。安装包保存在 `C:\Users\Administrator\Downloads\Muse-OneClick\`。桌面快捷方式为 `Muse.lnk`，图标已换成官方 `muse.ico`。
