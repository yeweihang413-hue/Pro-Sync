<img src="AppIcon.png" alt="Pro Sync" width="96">

# Pro Sync 0.8.3 · Logic Pro 现场控制器 / Live Playback Controller

[中文](#中文使用说明) · [English](#english-guide) · [下载 / Download](https://github.com/yeweihang413-hue/Pro-Sync/releases/tag/V0.8.3) · [请我们喝杯咖啡 / Buy us a coffee](https://pro-sync-support.pages.dev/)

## 中文使用说明

解压发布包，将 **Pro Sync.app** 移到「应用程序」。本版采用本机临时签名，未经 Apple 公证，首次打开时 macOS 可能提示需要批准。


Apple 芯片，macOS 14 及以上。本机临时签名版本。在 Logic Pro 13.0 的中文界面测试。真实音频由 Logic 播放，离线演示不发 MIDI。

## 激活、时间和更新

首次使用请在开放期间联网点击「立即激活」。应用从 GitHub 读取开放状态，设备码不会上传。成功后本机离线可用，即使关闭入口也不会中断演出。换设备或清除本地凭据后需重新激活。0.8.2 已有授权继续有效，可通过「恢复已有授权」重新导入。

在设置中分别开启现实时间和工程时间。工程时间依赖辅助功能、实时读取和 Logic 轨道窗口 LCD 的时分秒显示。无法读取时显示占位符。启动检查更新可关闭。停止播放和录音后在设置里检查更新，确认下载，通过验证后再确认安装并重启。应用需放在可写目录。旧版请手动下载，升级后请复查辅助功能权限。

## 首次连接

1. 保持 Pro Sync 运行，点右上角齿轮进入设置。若在离线演示中，点「返回 Logic」。
2. 从 Logic Pro 控制面板（Control Surfaces）进入设置（Setup），选择新建 → 安装 → Mackie Designs → Mackie Control → 添加。已有 Pro Sync 设备时无需重复添加。
3. Input Port 选 Pro Sync To Logic，Output Port 选 Pro Sync From Logic。保持控制面板启用，使用默认通道分配和音量模式。位置回传选择 Beats 模式，按 4/4 和十六分音符分割换算。点「刷新输出」可重新请求输出模式。
4. 先在排练工程核对双向推子和轨道顺序。通道名是 Logic 发送的缩写。检查自动化写入状态。左上角锁只锁定推子，M 为静音，S 为独奏。

## 演出与曲目单

- 主页面显示歌曲、段落和控制，点击左上角「推子」进入混音页面，点击「演出」返回。位置以 Logic 控制面板的 Beats 回传为准，当前段落会高亮。没有可靠回传时，请勿依赖自动停止。
- 默认优先读取 Logic 的实时标记列表。新版按照「前奏」「Intro」、歌曲名和段落名的组合分歌。推荐使用「歌名｜前奏」「歌名｜主歌」「歌名｜副歌」或反复出现的前奏分组。没有标题时显示歌曲编号。分歌依赖标记名称，无法从没有任何标记的音频中准确判断曲界。这里的演出工程指 Logic 工程，不直接打开 Ableton .als 文件。
- 拖动左侧歌曲改变演出顺序，或从「…」上移、下移。点歌名浏览段落，点三角从歌首播放，点「…」可只定位到歌首。点右侧标记行定位并播放。上一标记和下一标记始终按 Logic 时间线移动。曲目顺序和分组按本机工程路径保存。
- 在「管理」中创建、重命名和整理文件夹。按住 ⌘ 点标记行多选后可将段落拖给左侧歌曲。Logic 标记不会移动。自动分组后的名称和边界请在演出前核对，尤其是重名段落、变拍号、移动或删除标记、切换工程时。
- 识别到多首各含多个段落的歌曲后默认打开「歌尾停止并准备下一首」。可从左下角关闭。歌尾采用最后一段的有效长度、下一首的起点或工程结束位置。如果工程结束远晚于音频，请将播放头放在最后一段内的实际结束位置，点该歌曲「… → 用当前播放头设为歌尾」。也可将该歌末尾的结束标记命名为「END」。应用收到停止回传后会定位到曲目单下一首，等待你按播放。最后一首停止后不自动从头开始。循环和手动跳转优先。
- 提示音默认关闭。打开「段落提示音」后，应用按「提示提前量」播放匹配的 GuideCues，例如主歌 1 对应 Verse-1。每个段落可选具体文件或静音。
- 「提示音输出」同时控制段落提示和 GuideCues 试听。默认跟随 Mac 系统输出。要送往独立监听，请选择声卡，再选立体声对或单声道，例如 Scarlett 4i4 → Output 3–4。声卡内部路由决定物理接口，请先确认监听分配。内置提示为单声道，选择立体声对时左右输出相同。
- 输出选择自动保存，不改变 Logic 通道或 Mac 默认设备。指定声卡离线时提示音静音，请重新连接或在菜单点「刷新设备」后重选。
- 「提示提前量」水平推子可选 0 到 8 拍，每半拍一档，点下方刻度可快速设定。设置会自动保存。0 拍为入段时播放。设置 2 拍时，假如副歌从第 17 小节开始，在 4/4 拍下会在第 16 小节第 3 拍提示。按播放头位置跟随变速，实际提前量不超过当前段长度的一半，避免短段连续提示。
- 循环时提示下一轮的当前段，已排队切换时提示排队目标。歌尾自动停止时不预报下一首。直接从段首开始或立即跳转时，未提前播过的提示会在入段时补播。
- 时间跟随、歌尾停止和回跳依赖 MIDI 回传与软件调度，存在延迟，不能保证采样级无缝。请在排练中确认实际效果。

## 标记循环

- 勾选标记下方的「标记循环」，或用顶部循环按钮切换当前段。勾选后续段落会在进入时生效。按「下一标记」会根据所选模式退出循环并切换，取消勾选则继续向后播放，暂停保留勾选。勾选只在本次会话有效。
- Pro Sync 在段尾向 Logic 发送定位指令。启用时若 Logic Cycle 已打开会将其关闭，退出时不会自动恢复。保持 Pro Sync 运行。录音时不发送循环回跳。回跳未确认会退出循环并提示。
- 回传和定位会有延迟，段尾可能出现短暂串音或提前回跳，无法保证采样级无缝。第 9 段起由应用组合定位指令，演出前请在实际工程排练确认。

## 循环时切换标记

打开右上角齿轮，在「循环时切换标记」中选择模式。应用会记住选择。

- **立即跳转（默认）** 保留原来的操作，点击后立即定位。
- **循环段尾** 循环播放标记 2 时，点击标记 3 或顶部「下一标记」，本轮标记 2 播完后解除它的循环并自然进入标记 3。标记 3 如果也勾选了循环，就会接着循环。非循环播放时仍立即跳转。
- **单击 / 双击** 播放中单击其他标记排队，当前段结束后切换，即使没有勾选循环也生效。双击立即切换。末段需有明确终点。
- 「段尾切至」显示目标。重新点击其他可用目标可替换，点 × 可取消并继续循环。暂停保留等待，Pro Sync 停止键、取消当前循环或切回立即模式会清除等待。
- 顺接下一段无需发送定位命令。跨段切换受 Logic 回传延迟及定位能力限制。第 9 段起也可直接点选目标。

## GuideCues 与语言

- 在左侧打开 GuideCues，按分类或名称查找、试听，拖动音频文件到 Logic 编排区。应用内置 108 个 WAV，首次打开素材库会复制到 ~/Library/Application Support/Pro Sync/GuideCues。跨电脑使用时，请在 Logic 保存工程时一并复制音频。
- 点右上角齿轮，在「语言 / Language」中切换中文和 English。工程中的名称和自建文件夹保留原文。

## 每路输出

- 在「推子」页面上方核对 Logic 使用的音频设备。点推子下方的输出菜单，选择设备实际提供的立体声对或单声道。选择只改变本地预选，点「取消」不发送指令，点「应用输出」后才会逐档核对 Logic 回传并确认。
- 以本机 Scarlett 4i4 为例，可选 1–2、3–4、5–6 和单声道 1 至 6。菜单不提供 Bus、辅助通道或超出声卡范围的输出。已有工程中的 Bus 分配不会被自动更改。
- 输出为「—」表示没有确认到可用硬件路由，可能为总线、主控、空通道、自定义名称或没有回传。请先在 Logic 把该通道接到硬件输出，再点击「刷新输出」。切换声卡后请核对设备名称。应用期间请勿切换通道组。若提示回传不符，在 Logic 检查器核对实际路由。

## 实时标记与新工程

1. 打开 Logic 工程和 Pro Sync，点击「标记来源 → 实时读取 Logic 标记」。如提示权限，在 macOS 系统设置的「隐私与安全性 → 辅助功能」允许当前版本的 Pro Sync。换版本后若授权无效，可移除旧条目再添加新版。
2. 使用默认自动跟随时，Pro Sync 会尝试在新工程打开 Logic 的标记列表。底部显示「工程名 · 实时标记」即已连接。新工程无需先保存或导入音频。新增、删除和完成重命名后，应用直接读取列表。最后一个标记删除后列表会清空。
3. 实时读取需要保持 Logic 的标记列表可用。若面板收起、显示其他编辑器或未更新，点击「刷新标记」或按 ⌘R。也可在 Logic 按 D 后选「标记」，或从「浏览」打开单独的标记列表。未保存工程的分组只在当前会话使用，正式整理曲目前请先保存工程。
4. 未授权时，程序通过媒体路径识别已保存的工程。也可以在「标记来源」手选 .logicx 工程包。此时只跟随磁盘快照，尚未写盘的编辑需等自动保存或在 Logic 按 ⌘S。没有媒体时，建议启用实时读取。手选文件及 MIDI 文件模式不会自动切换工程，点「自动跟随 Logic 工程」可退出。
5. 本版按本机 Logic Pro 13 中文环境、4/4 拍、十六分音符分割测试。其他界面语言、时间格式、变拍号和控制面板配置可能影响识别。跟随 MIDI 文件时，只在标记数和间距一致时按已读工程校正整体偏移。

- Logic 的标准 Mackie Control 绝对定位键只有 F1 到 F8。后续标记用第 8 段或已到达的后续段作为基准，快速发送所需的向后定位指令，检查回传。定位未确认时请先核对工程与列表来源。
- 右上角太阳或月亮切换黑白风格。

## 源码

使用 macOS Command Line Tools，在源码目录运行 ./build.sh 构建本机签名应用。退出 Pro Sync 后可运行 ./test.sh 测试虚拟端口与界面。

[Apple 控制面板端口](https://support.apple.com/en-asia/guide/logicpro/ctls718dd91b/12.3/mac/15.6) · [输出分配](https://support.apple.com/en-gb/guide/logicpro-css/ctls72226f1e/11.2/mac/14.4) · [标记导航](https://support.apple.com/guide/logicpro-css/marker-button-overview-ctls722283e4/mac)

---

## English guide

Pro Sync is a live playback controller for Logic Pro. Build a setlist, jump between sections, loop a passage and control the mixer while Logic plays the audio. Demo mode is silent and sends no MIDI.

### Activation, clocks and updates

Select Activate while activation is open. Pro Sync checks the signed status on GitHub without sending a device code. Activation remains valid offline after the window closes. Activate again after changing Macs or clearing credentials. Existing 0.8.2 licenses remain valid and can be imported via Restore previous license.

Enable Clock and Timecode separately in settings. Timecode needs Accessibility, live reading and a visible hours/minutes/seconds LCD in Logic’s Tracks window. Disable launch checks if preferred. Stop playback and recording, check for updates and confirm download. After verification, confirm installation and restart. Use a writable folder and recheck Accessibility after upgrading.

### Install and connect

1. Use an Apple silicon Mac running macOS 14 or later. Extract the release ZIP and move **Pro Sync.app** to Applications. This build is ad hoc signed and has not been notarized by Apple. macOS may request approval before opening it.
2. Open Pro Sync, leave Demo mode and open your Logic project. In Logic Pro, go to **Control Surfaces → Setup → New → Install** and add **Mackie Designs → Mackie Control** once.
3. Set the ports as shown below. Leave the surface enabled with its default channel assignment and volume mode. Use Beats for position feedback. The current timing conversion assumes 4/4 and sixteenth-note divisions.

| Logic setting | Port |
| --- | --- |
| Input Port | Pro Sync To Logic |
| Output Port | Pro Sync From Logic |

4. In Pro Sync settings, choose English or Simplified Chinese. The sun and moon buttons switch appearance. Project names and user folders keep their original text.
5. Check the track order and two-way fader response in rehearsal. Logic may abbreviate names. Check automation write modes before moving faders.

### Live markers and new projects

Choose **Marker source → Read live markers** and grant the current Pro Sync app Accessibility access in macOS System Settings → Privacy & Security. If an old permission no longer works after an update, remove the old entry and add the new app.

Pro Sync tries to open the Logic marker list when you open a project. Look for **Live markers** at the bottom. Unsaved projects and projects without audio files are supported. Keep the list open. Add, rename or delete markers in Logic and finish editing to see the change. Removing the last marker clears the list. Save a new project before spending time on custom groups. Unsaved projects keep grouping only for the session.

If the list is hidden, click **Refresh markers** or press ⌘R in Pro Sync. You can also press D in Logic and select Markers or open the separate Marker List window.

Without Accessibility access, automatic detection uses the project's open media paths. If detection fails, select a saved .logicx package manually. Disk mode updates after Logic saves or autosaves. Press ⌘S in Logic to write pending changes. MIDI file mode follows Marker events in the selected file. A common offset is corrected when count and spacing match the loaded project. Return to **Follow Logic project** to resume automatic switching.

### Build and run a setlist

- Use song names and section labels such as “First Song | Intro” and “First Song | Chorus”. Repeated Intro markers can start new songs. Review automatic grouping, especially after moving markers or reusing names. Pro Sync reads Logic markers and cannot infer boundaries from unmarked audio or open Ableton Live projects.
- Drag songs to reorder the performance or use **… → Move up / Move down**. This leaves the Logic timeline intact. Click a title to browse, the triangle to start a song or **Cue song** to locate without starting. Click a section row to locate and play. Previous and Next follow Logic timeline order.
- Use **Edit** to create or rename folders. Command-click multiple rows and drag them to a song. Grouping and setlist order are saved locally per project path.
- **Stop and cue next song** can turn on automatically for multiple multi-section songs. Pro Sync uses the final marker’s valid length, the next song boundary or the project end. If audio ends earlier, position the playhead in the final section and choose **… → Set end at playhead**. Alternatively, use END as the final marker. After Logic confirms stop, the next song in setlist order is cued and waits for Play. The last song stops without wrapping.

### Loops and jumps

Use **Loop cue** on a section or the main Loop button. Future sections are armed for entry. Pause retains loop selections for this session. Uncheck to continue normally. If the last section has no usable end, add an end marker. Pro Sync sends locate commands and may turn off Logic Cycle. It does not restore the previous Cycle state. Leave Pro Sync running. Loop returns are disabled while recording.

Under **While looping**, choose **Immediate**, **Loop end** or **Click / Double**. In the third mode, click another row during playback to queue it at section end even without looping, or double-click to jump now. Add an end marker if the last section has no end. The second option waits for the current pass to end. Click another target to replace the queued jump or × to cancel it. Stop, leaving the loop or switching to immediate mode clears the queue. Adjacent sections can play through naturally.

Mackie Control has eight direct marker keys. Later targets use marker 8 or a later current marker followed by forward steps and position checks. MIDI feedback and software scheduling introduce latency. Rehearse loops, stops and transitions before a show. Sample-accurate switching is not guaranteed.

### Guide cues

Guide cues start disabled. Enable them to hear a matching clip on section changes, or choose a specific clip or mute per section. **Cue lead** ranges from 0 to 8 beats in half-beat steps. Zero plays on entry. A two-beat lead for a chorus starting at bar 17 cues on beat 3 of bar 16 in 4/4. Lead follows the playhead and is capped at half the current section. Loops announce the next pass or the queued target. Auto-stop suppresses cues for the next song.

**Cue output** applies to section cues and library previews. Choose System default, a stereo pair or a single hardware channel. Mono cues play equally on both sides of a selected pair. A disconnected selected device silences cues. Reconnect, refresh devices and reselect the output. Check that the destination feeds the monitor mix.

Open **GuideCues** to search, preview and drag any of 108 WAV files into Logic. Files are copied to `~/Library/Application Support/Pro Sync/GuideCues`. Include audio assets when moving a project to another computer.

### Mixer and hardware outputs

Open **Mixer** and check the device name. The lock protects faders only. M mutes and S solos. Select a physical output below a fader and click **Apply output** to confirm. Cancel discards a local selection. Do not change banks or surface modes during confirmation.

A six-channel interface offers stereo pairs 1–2, 3–4 and 5–6 plus mono outputs 1 through 6. Buses and unavailable destinations are excluded. An em dash indicates an unverified route, an unused strip or missing feedback. Check the hardware assignment in Logic and click **Refresh outputs**.

### Compatibility and source builds

Tested with the Chinese interface of Logic Pro 13. Other languages, timing formats, meters and control-surface layouts may affect detection. If you have the source package, use macOS Command Line Tools and run `./build.sh`. Quit Pro Sync before running `./test.sh`.
