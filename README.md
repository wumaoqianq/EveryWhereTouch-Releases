# EveryWhereTouch 下载中心

EveryWhereTouch 支持从电脑、手机和浏览器访问已授权的远程桌面。这里提供安装包、文件校验和客户端更新清单。

**[下载 1.0.3-beta.1 测试版](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/tag/v1.0.3-beta.1)**　[全部版本](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases)

## 纯文件访问

建议两端一起升级。macOS 和 Ubuntu 被控端接入独立文件管理。按目标系统显示目录、个人文件夹和已挂载卷的入口。受系统保护、无权访问、链接或无法安全映射的项目会受限，跨文件系统移动请先复制并核对。

使用账户打开纯文件会话时，请用被控端当前登录且允许访问的系统账户。自定义账户需额外验证该系统账户，固定密码和长期 Key 也需补充验证。二次验证密码不保存。已明确授予文件权限的配对设备沿用独立授权。文件操作受系统权限和设备授权共同限制。

## 选择安装包

**[Windows 客户端](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.3-beta.1/EveryWhereTouch-1.0.3-beta.1-x64-setup.exe)** · [macOS 通用版](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.3-beta.1/EveryWhereTouch-1.0.3-beta.1-macos-universal.dmg) · [Ubuntu 客户端](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.3-beta.1/EveryWhereTouch-1.0.3-beta.1-ubuntu-amd64.deb) · [Android 测试版](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.3-beta.1/EveryWhereTouch-1.0.3-beta.1-android-test.apk)

**设备发现中心 Hub**　[Windows x64](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.1-beta.14/EveryWhereTouch-Hub-1.0.1-beta.14-x64-setup.exe) · [Debian 12 / Ubuntu amd64](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.1-beta.14/EveryWhereTouch-Hub-1.0.1-beta.14-amd64.deb)

请以对应版本页面的附件为准。安装前保存工作并结束远程会话。

| 平台 | 文件名后缀 | 安装方式 |
| --- | --- | --- |
| Windows x64 | `x64-setup.exe` | 运行标准安装器，按提示安装或升级 |
| macOS | `macos-universal.dmg` | Intel 与 Apple 芯片共用一个包，拖入「应用程序」 |
| Ubuntu amd64 | `ubuntu-amd64.deb` | 使用系统软件安装器 |
| Android | `android-test.apk` | 点击下载的测试包，按系统提示安装 |

自建发现中心时，另选 `EveryWhereTouch-Hub-` 开头的 Windows x64 安装器或 Debian 12 / Ubuntu amd64 服务包。只在服务器上安装一次。[安装、配置及卸载说明](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.1-beta.14/EveryWhereTouch-Hub-1.0.1-beta.14-README.md) · [服务包校验](https://github.com/wumaoqianq/EveryWhereTouch-Releases/releases/download/v1.0.1-beta.14/EveryWhereTouch-Hub-1.0.1-beta.14-SHA256SUMS.txt)

浏览器无需单独安装。被控端开启访问后，使用浏览器打开该电脑的 HTTPS 入口并核对证书。首次使用 macOS 或 Ubuntu 可能需要在目标电脑上允许共享屏幕和输入。

## 本版变化

**1.0.3 Beta 1** 改进 Windows 跨盘文件复制、剪切和系统图标显示。文件管理支持与本机双向复制，文件和终端标签显示目标电脑名。切换桌面标签时保留虚拟输入设备。Windows 升级时复用匹配的防火墙规则，并为配置步骤设置超时。建议两端一起升级。

**1.0.2 Beta 9** 增加文件剪贴板双向传输进度，修复 Mac 文件粘贴失败后无法继续的问题。Mac 会话优先显示系统电脑名称。修复在 Mac 访达复制新文件后，Windows 资源管理器仍尝试粘贴上一次文件的问题。建议主控端和被控端一起升级。在远程画面中复制后，切回本机资源管理器或桌面按 Ctrl+V，传输结束前请保留远端剪贴板中的文件。

**1.0.2 Beta 8** 桌面更新支持取消、断点续传和后台继续。临时断网会自动切换下载地址并重试。新机制在装好本版后的下次更新生效。旧版如果下载困难，可直接使用上方标准安装包升级。

**1.0.2 Beta 7** 桌面托盘逐项显示并复制设备码、ID 和当前连接地址。macOS 从旧版升级到本版，请先退出旧版，在访达打开下载的磁盘映像，把应用拖入「应用程序」并替换，再重新打开。本版后续更新可在下载校验后点击「安装并重启」，无写入权限时按访达指引操作。

**1.0.2 Beta 6** 在桌面托盘查看控制台和后台状态、复制本机地址、管理自启或打开活跃会话与设置。Windows 和 macOS 右键打开，Linux 请从托盘菜单选择「快捷面板」。退出前会提示对当前连接和后台的影响。

**1.0.2 Beta 5** 在「系统设置 → 快捷键」查看使用说明、修改退出键，或为远程工具栏「更多」添加和排序常用组合。点击有控制权限的远程画面后，当前画面接收键盘快捷键，失焦时释放。按 Ctrl + Alt + Shift + Enter 退出全屏或释放锁定的鼠标，Mac 上对应 Control + Option + Shift + Return。网页请通过画面工具栏进入全屏。系统或浏览器保留键可在“更多”中发送。

**1.0.2 Beta 4** 独立文件管理单独获取文件通道，修复部分 Windows 服务在校验登录会话时拒绝文件访问（4408）的问题。改进 PowerShell 与 CMD 之间的切换。请同时更新主控和被控端并建立新会话。

**1.0.2 Beta 3** 删除个人设备卡片时同步清理该设备的访问记录、保存的连接凭据和历史地址。改进 Mac 的 Command 快捷键、系统菜单粘贴、截图传输和文件识别，兼容缺少部分超时接口的 WebView。建议主控端和被控端一起升级。

**1.0.2 Beta 2** 文件与纯终端可在原标签重新验证，Windows PowerShell 和 CMD 可在同一终端中切换。连接开启网络跳板的设备后，外网桌面端可在设备列表查看该跳板发现的内网设备与地址。请同时更新主控端与被控端。

**1.0.2 Beta 1** 通过域名或 IP 登录后，桌面端会合并已验证设备的地址、设备编号和可用的中继线路。在「设备详情与权限」可以查看对方上次登录时提供的设备码。组内发现与 Hub 自动发现可同时使用。Web 当前画面主动粘贴不再逐次确认。桌面端和 Web 端都可以从「关于软件」查看使用场景与安装说明。建议两端都升级，并重新打开网页。独立 Hub 沿用 Beta 14。

**Beta 15** 修复 Web 多标签断线后的服务端本机重连，改进从浏览器向远端粘贴图片。请更新提供网页的电脑，在保存工作后重新打开页面获取新版。其他远端和 Hub 无须为这两项修复换码或重装。

**Beta 14** 在两台从未连接过的桌面设备上，可直接输入设备码查询地址并连接。直连失败时客户端自动尝试交换可用的 TURN 地址，仍需双方有可用的 TURN 线路并在目标机器上完成登录。Android 主控继续使用直连。

设备码绑定本中心的设备身份。请同时升级 Hub 和桌面客户端，保留中心数据库及设备身份。只有在客户端验证本机账户后才能刷新设备码。Hub 管理页新增操作记录。

升级前请保存工作并结束远程会话。旧版本更新时若长时间没有进度，可在本页下载对应的完整安装包。

Ubuntu Wayland 在解锁后快速恢复共享时直接显示桌面，减少全屏状态提示和采集内存分配。建议用 `sudo apt install ./EveryWhereTouch-1.0.3-beta.1-ubuntu-amd64.deb` 安装并保留推荐依赖 `python3-gst-1.0`。

**Beta 14** 的发现中心新装默认监听 TCP 9443。开放登记时，桌面端填写域名或 IP 加端口就能领取设备码，输入对方的设备码后双方互见。Android 主控可以用同一地址和目标设备码添加在线设备。远程桌面仍需目标设备授权。公开登记有频率和数量限制，普通服务地址不包含共享 TURN 授权。

已有私有中心保留原有设置。Windows 覆盖安装时可勾选「开放登记」，已有管理员密码时两个密码框留空即可保留。Linux 将配置文件里的 `private` 设为 `false` 并重启服务。网页管理仍需管理员密码。客户端和 Hub 独立升级。

**Beta 7** 新增独立设备发现中心。在管理页复制完整接入地址，仅分享给可信的人。桌面端在「网络跳板 → 标准 TURN → 设备发现中心」粘贴地址，打开「设备码互联」输入对方的设备码。双方建立互见关系后可用设备 ID 访问。无地址或原线路都不通时，客户端会向中心重新查询。设备码不授予远控权限。Android 可按设备码添加在线设备并使用 ID 直连。

**Beta 6** 支持在桌面端检测和选择未配对设备的已知线路，Windows 剪贴板共享授权改为独立窗口。手机网页上，双指并行滑动操作滚轮。捏合或张开双指的同时可以拖动画面，缩放后保持两指不离屏还能继续移动。请先升级提供网页的电脑，再刷新网页。

**四端 Beta 4** 中，Android 改用原生主控，新增线路、会话、文件管理、终端和 SSH。手机网页与 Android 双指直接滑动控制滚轮，捏合缩放后保持两指不离屏可平移画面。Ubuntu 新增可选的锁屏控制台，由管理员启用，首次安装默认关闭。

## 如何更新

已有 1.0.0-beta.2 及以上版本的用户可从桌面端「系统设置 → 检查更新」或 Android 启动页或设置中检查新版。桌面端通过校验后打开安装器，由你确认安装。Android 会打开浏览器下载对应 APK。移动 Web 随被控端更新，升级后请刷新页面。

手动下载后，可以在 Windows 使用 `Get-FileHash 文件名`，在 macOS 使用 `shasum -a 256 文件名`，在 Linux 使用 `sha256sum 文件名`，对照同一发布页的 `SHA256SUMS.txt`。校验不一致时请停止安装。

这是预发布版本。Windows 使用本地签名，macOS 尚未公证，Android 使用测试签名。请在测试设备上验证，保留数据备份。
