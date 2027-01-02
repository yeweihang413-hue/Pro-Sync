# 更新日志 / Changelog

## Pro Sync 0.10.1

**Pro Sync 0.10.1 · 构建 20** 适用于 Apple 芯片 Mac，要求 macOS 14 或更高版本。请下载 **Pro-Sync-0.10.1-macOS-arm64.zip**。应用采用本机临时签名，未经 Apple 公证。

- **USB 直连** 用数据线连接 iPhone 或 iPad，解锁并信任 Mac。在「移动控制」选择系统提供的「USB 直连」接口，开启后扫码。此模式无需 Wi-Fi 或个人热点。若地址变化，请使用最新二维码重新配对。
- **全屏切换** 点击[移动控制台](https://pro-sync.pages.dev/remote/)左上角按钮。浏览器不支持全屏时切换至紧凑布局。要使用新版实控页面，请更新 Mac 端。
- **双机接管** 修复主机播放头停滞前的最后一帧可能被跳过、使备机失去接管就绪状态的问题。

仅在可信网络使用，本地 HTTP 未加密。已验证一台 iPhone 的 USB 网页访问。播放控制和全屏切换已在浏览器测试，演出前请用实际设备和工程联调。

**Pro Sync 0.10.1 · Build 20** requires Apple silicon and macOS 14 or later. Ad hoc signed, not notarized by Apple.

- Select USB direct when a compatible interface appears after connecting and trusting your Mac. Scan the current QR code. Wi-Fi and Personal Hotspot are unnecessary on this link.
- Use the top-left fullscreen toggle or the compact fallback. Update the Mac app to get the new local control page.
- Fixed a missed position update that could prevent takeover when the primary playhead stalled.

Local HTTP is unencrypted. USB page access was checked on one iPhone. Rehearse controls, fullscreen and failover with your show equipment.

## Pro Sync 0.10.0

**Pro Sync 0.10.0 · 构建 19** 适用于 Apple 芯片 Mac，要求 macOS 14 或更高版本。请下载 **Pro-Sync-0.10.0-macOS-arm64.zip**。应用采用本机临时签名，未经 Apple 公证。

- 在 Mac 顶部点击蓝色「移动控制」，选择网络并开启。用手机或 iPad 的系统相机扫码，或打开[移动控制台](https://pro-sync.pages.dev/remote/)输入 Mac 地址和一次性配对码。设备上线后按钮变绿并显示数量。
- 手机与 iPad 可同时查看当前曲目、段落和时间码，控制播放、暂停、停止、立即切段、段尾排队和循环。远程混音、手动 MIDI CUE 分别授权，录音和备机跟随期间只读。
- 记住上次使用的接口，自动刷新网络列表。默认端口 52180 被占用时自动换端口。断线时暂停控制，恢复后读取 Mac 当前状态，忽略重复或过期指令。

请使用可信局域网，本地 HTTP 未加密。USB-C 直连需要系统建立 USB 网络。网页不传输音频。已完成本机回环测试，演出前请用实际移动设备、网络和 Logic 工程排练。已安装 0.10.0 测试版的用户请退出后手动替换应用。

**Pro Sync 0.10.0 · Build 19** requires Apple silicon and macOS 14 or later. The app is ad hoc signed and has not been notarized by Apple.

- Click Remote in the top toolbar. Choose a network and scan the QR code or enter the Mac address at [Mobile control](https://pro-sync.pages.dev/remote/). Enter the one-time code on the Mac-hosted page.
- Control playback, jump or queue sections, loop and view timecode from a phone and iPad. Mixer changes and manual MIDI cues require separate permissions. Recording and following backups are read-only.
- Pro Sync remembers the last interface, refreshes network options and switches ports if 52180 is busy. Controls pause during dropouts. Reconnection refreshes state without replaying old commands.

Use a trusted network. Local HTTP is unencrypted. USB-C requires an active USB network. Tested over local loopback. Rehearse with your devices and show project. If you have a previous 0.10.0 test build, quit and replace it manually.

## Pro Sync 0.9.3

支持 Apple 芯片 Mac 和 macOS 14 及以上。请下载 **Pro-Sync-0.9.3-macOS-arm64.zip**。两台 Mac 都须升级到 0.9.3 并重新配对。应用采用临时签名，未经 Apple 公证。

- 「双机备份」支持有线、Wi-Fi 和双路连接。实时显示两台 Logic 播放头的估算偏差。备机偏差稳定在 40–180 毫秒达 2 秒时，可在下一个标记自动重新定位。没有可用标记时仅监测。
- 主机失联或播放头停滞时，已稳定跟播的备机可接管播放控制、MIDI CUE 和 MTC。先同步 CUE 文件，核对两边的端口，并让两台 Logic 分别输出 MTC。故障期间错过的 CUE 不补发。
- 歌词屏和灯光支持 Note、CC、PC。各页面在播放键下方显示时间码。改进 Guide CUE 音频设置窗口和起播偏差校准。

自动接管开启后，主机丢失往返确认会暂停演出 MIDI，即使故障发生在备机。接管可能短暂断码。软件不切换音频，不控制调音台。已通过单机回环和漂移模拟测试，无法保证采样级同步。请在实机上排练校正、故障和恢复。

[双机设置与排练说明](https://github.com/yeweihang413-hue/Pro-Sync#双机连接与故障排练) · [官网](https://pro-sync.pages.dev/)

### English

Install 0.9.3 on both Macs and pair again. Requires Apple silicon and macOS 14 or later. Ad hoc signed, without Apple notarization.

- Monitor estimated playhead drift over Ethernet, Wi-Fi or both. After two seconds of stable drift between 40 and 180 ms, the backup can seek at the next marker.
- A running, synchronized backup can take control and inherit enabled MIDI cues and MTC. Match cue sheets and configure routing and Logic MTC on each Mac. Past cues are skipped.
- Send Note, CC and PC cues to lyrics and lighting systems. Monitor timecode below Play on every page. Includes start trim and Guide CUE window improvements.

Loss of backup confirmation can suspend primary show MIDI. Expect possible gaps. Audio switching stays external. Tested with local loopback and simulated drift. Rehearse with both Macs and the actual show equipment before use. Sample lock is not guaranteed.

## Pro Sync 0.8.3

下载 **Pro-Sync-0.8.3-macOS-arm64.zip**，解压后将应用移到「应用程序」。支持 Apple 芯片 Mac，要求 macOS 14 或更高版本。本版采用临时签名，未经 Apple 公证。

- 首次使用请在开放期间联网点击「立即激活」。设备码留在本机，无需发送给发布者。
- 激活后可离线演出。关闭入口只影响新激活。
- 0.8.2 已有授权继续有效。已激活用户可在停止播放和录音后，从设置中检查更新。请在演出前完成升级和排练。

### English

Download **Pro-Sync-0.8.3-macOS-arm64.zip**, unzip it and move the app to Applications. Requires Apple silicon and macOS 14 or later. Ad hoc signed and not notarized by Apple.

- Select **Activate** online while activation is open. Your device code stays on your Mac.
- Once activated, Pro Sync works offline even after the activation window closes.
- Existing 0.8.2 licenses remain valid. Activated users can stop playback and recording, then check for updates in Settings. Update and rehearse before performing.

## Pro Sync 0.8.2

**升级前请留意** 本版开始需要设备授权。请保留原版本，先在排练时激活并验证新版本。Apple 芯片，macOS 14+，临时签名，未经 Apple 公证。

- 下载下方 **Pro-Sync-0.8.2-macOS-arm64.zip**，解压并移入应用程序。首次打开复制设备码给发布者，导入返回的 .prosynclicense 文件。激活后可离线演出，同一台 Mac 后续升级沿用授权。
- 点击标记行定位并播放，循环勾选区更大。设置中保留立即跳转和循环段尾模式，新增单击段尾切换、双击立即跳转。优化连续向后定位，减少等待播放头回传的时间。
- 现实时间和 Logic 工程时间可单独开关，开启两项时上下显示。
- 新增应用及资源完整性验证。可在设置中检查 GitHub 更新，下载和安装分别确认。0.8.1 需要手动升级。

## English

**Activation required from this release.** Keep your previous build and rehearse before switching. Apple silicon, macOS 14+, ad hoc signed and not notarized.

- Extract **Pro-Sync-0.8.2-macOS-arm64.zip** and move the app to Applications. Send the device code to the publisher and import the returned .prosynclicense file. Activation works offline and persists across compatible updates on the same Mac.
- Click a cue row to locate and play. Larger loop controls. Choose immediate, loop end, or single click to queue at section end and double click to jump now. Fewer commands for forward jumps and less waiting for position feedback.
- Independently toggle the clock and Logic timecode.
- Added integrity checks and verified GitHub updates with separate download and installation prompts. Upgrade manually from 0.8.1.

## 0.8.1
新版图标和中英文说明。Updated app icon and bilingual guide.
