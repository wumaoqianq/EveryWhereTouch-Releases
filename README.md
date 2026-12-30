# EveryWhereTouch 下载中心

EveryWhereTouch 支持从电脑、手机和浏览器访问已授权的远程桌面。这里提供安装包、文件校验和客户端更新清单。

**[下载 1.0.1-beta.7 测试版](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/tag/v1.0.1-beta.7)**　[全部版本](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases)

## 选择安装包

请以对应版本页面的附件为准。安装前保存工作并结束远程会话。

| 平台 | 文件名后缀 | 安装方式 |
| --- | --- | --- |
| Windows x64 | `x64-setup.exe` | 运行标准安装器，按提示安装或升级 |
| macOS | `macos-universal.dmg` | Intel 与 Apple 芯片共用一个包，拖入「应用程序」 |
| Ubuntu amd64 | `ubuntu-amd64.deb` | 使用系统软件安装器 |
| Android | `android-test.apk` | 点击下载的测试包，按系统提示安装 |

自建发现中心时，另选 `EveryWhereTouch-Hub-` 开头的 Windows x64 安装器或 Debian 12 / Ubuntu amd64 服务包。只在服务器上安装一次。[安装、配置及卸载说明](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.1-beta.7/EveryWhereTouch-Hub-1.0.1-beta.7-README.md) · [服务包校验](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.1-beta.7/EveryWhereTouch-Hub-1.0.1-beta.7-SHA256SUMS.txt)

浏览器无需单独安装。被控端开启访问后，使用浏览器打开该电脑的 HTTPS 入口并核对证书。首次使用 macOS 或 Ubuntu 可能需要在目标电脑上允许共享屏幕和输入。

## 本版变化

**Beta 7** 新增独立设备发现中心。在管理页复制完整接入地址，仅分享给可信的人。桌面端在「网络跳板 → 标准 TURN → 设备发现中心」粘贴地址，打开「设备码互联」输入对方的设备码。双方建立互见关系后可用设备 ID 访问。无地址或原线路都不通时，客户端会向中心重新查询。设备码不授予远控权限。Android 可按设备码添加在线设备并使用 ID 直连。

**Beta 6** 支持在桌面端检测和选择未配对设备的已知线路，Windows 剪贴板共享授权改为独立窗口。手机网页上，双指并行滑动操作滚轮。捏合或张开双指的同时可以拖动画面，缩放后保持两指不离屏还能继续移动。请先升级提供网页的电脑，再刷新网页。

**四端 Beta 4** 中，Android 改用原生主控，新增线路、会话、文件管理、终端和 SSH。手机网页与 Android 双指直接滑动控制滚轮，捏合缩放后保持两指不离屏可平移画面。Ubuntu 新增可选的锁屏控制台，由管理员启用，首次安装默认关闭。

## 如何更新

已有 1.0.0-beta.2 及以上版本的用户可从桌面端「系统设置 → 检查更新」或 Android 启动页或设置中检查新版。桌面端通过校验后打开安装器，由你确认安装。Android 会打开浏览器下载对应 APK。移动 Web 随被控端更新，升级后请刷新页面。

手动下载后，可以在 Windows 使用 `Get-FileHash 文件名`，在 macOS 使用 `shasum -a 256 文件名`，在 Linux 使用 `sha256sum 文件名`，对照同一发布页的 `SHA256SUMS.txt`。校验不一致时请停止安装。

这是预发布版本。Windows 使用本地签名，macOS 尚未公证，Android 使用测试签名。请在测试设备上验证，保留数据备份。
