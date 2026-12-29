# WeiDisplay

WeiDisplay 是一款 macOS 菜单栏显示器工具。可以在菜单栏调节亮度和音量，在控制中心搜索分辨率、收藏刷新率、管理多屏布局和预设。外接显示器支持的操作取决于屏幕型号与连接方式。

[下载最新版本](https://github.com/williamhsu218/WeiDisplay/releases/latest) · [查看所有版本](https://github.com/williamhsu218/WeiDisplay/releases)

## 在线更新

从 0.2.14 起，右键点按菜单栏图标可选择“检查更新…”。默认每天自动检查一次，有新版本时会在菜单栏面板中提示。可以在“关于 WeiDisplay”中关闭自动检查。安装和重启需要由你确认。

0.2.13 及更早版本需要先手动升级一次。Release 中的 `appcast.xml` 供 Sparkle 自动读取，手动安装时无需下载。

## 安装

需要 macOS 14.4 或更高版本，通用安装包支持 Apple 芯片和 Intel 处理器。系统控制中心扩展需要 macOS 26 或更高版本。界面支持简体中文、繁体中文和英文。

1. 在同一个 Release 的 **Assets** 中下载 `WeiDisplay-版本号-universal.zip` 和 `SHA256SUMS`。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文件。
2. 将两个文件放到同一文件夹，在该目录下运行 `shasum -a 256 -c SHA256SUMS`。确认文件名后显示 `OK` 再继续。
3. 如果已安装旧版，先导出设置并保留原安装包。退出旧版，将解压得到的 WeiDisplay 拖入“应用程序”文件夹。请避免同时运行多个版本。

本仓库提供二进制安装包、校验值、签名更新清单和版本说明。请在安装前查看对应版本的签名与验证范围。第三方许可与致谢收录在应用的“关于 WeiDisplay”页面。
