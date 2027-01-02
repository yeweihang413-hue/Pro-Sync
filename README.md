<img src="AppIcon.png" alt="Pro Sync" width="96">

# Pro Sync 0.10.1 · Logic Pro 现场控制器 / Live Playback Controller

[中文](#中文使用说明) · [English](#english-guide) · [下载 / Download](https://github.com/yeweihang413-hue/Pro-Sync/releases/tag/V0.10.1) · [请我们喝杯咖啡 / Buy us a coffee](https://pro-sync-support.pages.dev/)

## 中文使用说明

先退出旧版，解压后从独立目录打开 **Pro Sync.app**。双机演出建议两台都使用 0.10.1。多版本同时运行会争用 MIDI 端口。本版采用本机临时签名，未经 Apple 公证，首次打开时 macOS 可能提示需要批准。


Apple 芯片，macOS 14 及以上。本机临时签名版本。原有控制功能曾在中文 Logic Pro 13.0 测试。本次新功能已做单机回环测试，尚需双机与演出设备联调。真实音频由 Logic 播放，离线演示不发 MIDI。

## 用手机和 iPad 控制 Mac

1. 先打开 Mac 上的 Pro Sync，连接 Logic 并确认本机能控制播放。点顶部蓝色的「移动控制」，选择一个网络接口，点「开启控制」。如系统询问，请允许本地网络和传入连接。先在 Mac 演示模式中熟悉操作，切换模式后需重新连接。
2. **无线** 让手机或 iPad 与 Mac 接入同一可信局域网，在 Mac 选择 Wi-Fi 地址。访客网络或启用客户端隔离的路由器可能阻止设备互访。
3. **USB-C 直连** 请先关闭移动设备的 Wi-Fi 和个人热点，再用数据线连接、解锁并信任 Mac。出现「iPhone · USB 直连」或「iPad · USB 直连」后选择该接口并开启。保持插线，使用设备相机扫描当前二维码。地址通常以 169.254 开头，不需要外网。如果接口地址变化，请使用新码重新配对。插拔后请重新检查接口。仅有充电或文件同步、未出现直连接口时，浏览器不能通过此方式直连。
4. 用系统相机扫描 Mac 的二维码即可打开本地网页，无需访问互联网。也可在[官网移动控制台](https://pro-sync.pages.dev/remote/#connect)输入 Mac 显示的地址，进入 Mac 页面后再输入六位码。默认端口 52180 可省略。端口占用时会自动改用可用端口，请复制完整地址。每台设备用新码，三分钟换码一次。「换码」保留已连接设备。「关闭并断开」撤销所有配对，播放继续。
5. 网页显示 Mac 的歌曲分组、标记、播放键下方的时间码及混音回传。选曲、切段、排队、循环和播放操作沿用 Mac 的 Logic 与双机控制。混音和手动 CUE 需在 Mac 逐项允许。推子锁、CUE 发送开关及路由仍然有效。录音、备机跟随或等待 Logic 回传时只读。短暂断线时网页暂停控制并自动重试，恢复后重新读取状态，不会重发旧指令。顶部按钮变绿并显示在线设备数时，说明已连接。切换网络、长时间休眠或重启服务后请重新扫码。

点网页左上角的四角图标切换全屏。浏览器未提供全屏功能时切换到紧凑视图。iPhone 上可在 Mac 本地页面使用 Safari 分享菜单添加到主屏幕，作为网页 App 打开，再输入当前配对码。地址变化后请重新扫码。

仅限可信的专用网络，本地 HTTP 未加密。请勿公开二维码、配对码或转发端口。请在实际演出设备上测试延迟、断线恢复和 CUE 路由。时间码用于查看，网页不传输音频。

## 播放键下方的时间码

演出、混音、MIDI CUE、双机备份共用同一块时间码显示，格式为「时、分、秒、帧」。鼠标悬停可以查看来源。打开 Logic 工程的 MTC 输出并选择 Pro Sync MTC In 后，即使不开启对外转发也能读取。正向 MTC 按完整序列显示，跳帧格式用分号区分。

没有连续的 MTC 信号时，程序尝试读取 Logic 轨道窗口的 LCD，需要授权辅助功能并自动跟随实时工程。只能读到秒时，帧位显示 `--`。两个来源都失效时显示占位符。演示模式按模拟播放位置显示。设置里的「段落旁工程时间」只控制段落标题旁的额外时钟。

## MIDI CUE 与时间码

1. 按下文「首次连接」配置 Mackie Control，保留 Beats 回传。点顶部 **MIDI CUE**，或点演出页某段的 **CUE**。编辑页选择段落不会播放。停止播放后添加歌词屏或灯光事件，同一段可以有多条。
2. 默认的虚拟输出分别叫 **Pro Sync Lyrics**、**Pro Sync Lights**、**Pro Sync MTC**。让接收软件监听对应端口，也可关闭相应输出开关后在 Pro Sync 选择硬件 MIDI 目的端。不要把演出端口接回 Logic 的乐器、控制面板或同步输入，避免误响和回路。设备离线时对应端口不发送。
3. 例如在歌词软件中把 CH 1 的 Note 60 映射到指定页，在灯控软件中把 CH 2 的 PC 7 映射到场景。在 Pro Sync 给同一段配两条相符的消息。可用 CC 发送控制值。通道 1–16，数据 0–127，Note 力度 1–127，自动发 Note Off。部分设备把 PC 0 显示为第 1 个节目。需要接收方支持 MIDI 映射或配套转换器，本版不直接输出歌词文本、视频或 DMX。
4. 偏移单位为拍，0 表示入段。循环返回会重发，建议用明确的页码或场景，避免「下一页」累计错位。按 **测试** 会在实机立即发送这一条，即使总开关关闭。核对后开启 **发送 CUE**。播放中途开启会略过已到达的事件。录音和演示不发送。CUE 跟随控制面板的音乐位置，依赖回传速度，无法保证帧精度。
5. 时间码使用 **MIDI Time Code**。在 [Logic 工程设置 → 同步 → MIDI](https://support.apple.com/en-us/102005) 中将目的端设为 **Pro Sync MTC In** 并勾选 MTC。在 Pro Sync 开启 **转发 MTC**，播放时检查「转发中」。只转发 Logic 发来的四分之一帧和完整帧，沿用原帧率。没有输入就没有输出。此项独立于界面工程时间，不产生音频 LTC。
6. CUE 按本机工程路径和标记位置保存。未保存的临时工程请先导出。移动标记或切换来源后请重新核对。通过 **CUE 文件** 导出 JSON，在备机同一标记表中导入。导入将替换该工程的 CUE，保留本机设备选择。开启状态不随文件转移。

## 双机连接与故障排练

**准备**　两台 Mac 各自打开相同的 Logic 工程和素材，核对速度图、音频缓冲、插件延迟、采样率和实际音频。关闭 Logic 自带循环，停播并退出录音，确认两边有标记和 Beats 回传。备机音频必须先送入独立监听或调音台的静音通道。两台都会发声。

**网络**　在两台的「MIDI CUE → 双机备份」选择相同模式。点刷新检查本机 IPv4 地址。主机点「启动主机」，允许本地网络及入站连接。备机填写主机对应线路的 IPv4 地址和本次配对码，点击「连接并跟随」。不要公开配对码。

| 模式 | 接法 | TCP 端口 | 从停止状态起播的预留时间 |
| --- | --- | --- | --- |
| 有线 | 同一交换机，或用网线直连两台以太网口，等待两端获得同网段 IPv4 | 49283 | 40 ms |
| Wi-Fi | 同一无线局域网，允许设备互访，避免访客网络 | 49284 | 80 ms |
| 有线 + Wi-Fi 双路 | 同时接通以上两路，建议独立网段，备机分别填写主机的两个地址 | 49283 和 49284 | 80 ms |

**开始**　双路模式先确认两路都显示延时，再从主机 Pro Sync 点击标记起播。双方用往返测时估算时钟差，预留时间用于安排同步起播，不代表实测音频延时。定位、暂停、停止和循环回跳立即发送，双路指令只执行一次。请从主机 Pro Sync 操作，直接操作 Logic、混音、录音不会被镜像。软件校验标记名称、位置和顺序，不校验音频文件、速度图或效果器。

**监测**　每路显示往返延时与最近约 3 秒的延时极差 Δ。超过 60 ms 的往返延时、超过 25 ms 的波动、单路降级、播放指令未确认、播放头停滞、状态不同或位置差超过 0.25 拍时有告警。拍差包含回传延时。先监听备机核对，必要时停播后从同一标记重启。

### 播放中自动校正

「双机备份」每约 100 ms 更新一次本机偏差。正值表示本机超前。两端记录实际 Beats 回传时刻，用最近 1.25 秒的播放速度在同一时刻比较位置。回传稀疏、抖动大、正在跳转或变速明显时可能显示「— ms」。它估算的是 Logic 播放头，无法测量声卡实际出声时刻。

「备机自动校正」默认打开，可独立关闭。偏差稳定在 40–180 ms 达 2 秒，且链路、速度和位置可信时，备机预计主机到达下一标记的时刻，只向备机 Logic 发一次定位。每次校正后至少等待 20 秒。「已发校正」统计发送次数，请检查回传是否收敛。没有后续标记、有循环或待跳转、偏差过大时请人工核对。分段过疏时建议增加标记。定位可能造成备机短暂跳音，请排练验证。此功能无法连续变速或保证采样级同步。

### 备机自动接管播放

在备机打开「MIDI CUE → 接管与校准」。「自动接管」默认开启，可关闭改用手动模式。接管范围包括 Logic 播放控制、MIDI CUE 和 MTC。软件不接管两张声卡的音频，不遥控调音台，也不会在接管时调整增益、静音或输出路由。

- **等待稳定跟播**。两台均在播放，标记表匹配，播放头向前推进，偏差不超过 0.25 拍并持续至少 0.3 秒，才会显示「已就绪」。跳转、暂停、停止、录音、循环回跳和定位确认期间可能需要重新确认。就绪仅表示播放控制可交接。
- **主机失联**。双路中断一路不接管，另一条继续工作并尝试恢复失效线路。所有连接都已关闭，或所有心跳失效且最近跟播正常时，备机接管。心跳约每 50 ms 发送一次，静默超时约 600 ms，实际时间受系统调度影响。全断也可能只是网络隔离，此时原主机可能仍在播放。
- **主机播放头停滞**。主机回传仍为播放但位置逾 1.2 秒不动，而备机近期已同步且还在推进时，备机可接管。此判定无法区分控制面板回传停滞和实际音频停顿。系统不检测声卡断声、音频静音或调音台故障。
- **备机已接管**。备机继续现有播放，不重新起播或回跳。若仍在同一段，继承已确认的当前循环和待执行的段尾跳转。曲目分组、后续歌尾停止等使用备机本地设置。按主机最后确认的开关分别接管 CUE 和 MTC。不会自动切回原主机。恢复时先停播，再结束接管并重新配对。
- **MIDI CUE**。配对前在主机导出 CUE 文件，在备机导入。跟随期间备机不发送。接管时只有启用的 CUE 内容一致且对应端口可用，才从当前位置继续发送。已经经过的事件不补发，包括故障检测间隔内的事件。
- **MTC**。两台 Logic 都要向各自的 Pro Sync MTC In 发送相同帧率和起点的时间码，并提前选择各自的外发端口。主机开启转发后，备机可自动接续本机 MTC 输入。没有输入时显示等待，不生成时间码。虚拟端口可用不代表接收设备已接通。
- **丢失确认**。启用自动接管后，主机依赖备机往返确认。约 350 ms 未获新确认时，主机暂停演出 MIDI。全断后备机最早在最后一次收到有效确认约 450 ms 后接管，静默超时或调度可能延长中断。即使只有备机故障，主机也可能关闭输出。结束受保护的会话后，请确认另一台没有发送，再手动开启。双机无法区分网络分区和设备故障，不能保证零中断或所有故障下绝无重复。
- **保护条件**。手动关闭主机会发送主动断开通知。收到该通知、未就绪、本机回传停滞或本机未播放时，不会自动执行接管或强制播放。如果预约起播前确认全断，取消备机待发的播放。需要人工介入时可在「双机备份」断开并接管。

### 按采样数校准起播

1. 在备机将补偿归零。用同一录音设备同时录两路相同的清晰瞬态，左声道为主机，右声道为备机。使用至少 1 秒的双声道 WAV 或 AIFF，建议选一个没有长静音、没有持续单频和规律重复声的片段。不要使用分别录制、起点不一致的两个文件。
2. 停止播放后，在备机「接管与校准 → 选择录音」读取文件。只在本机分析，不修改、播放或上传。应用比较最多九个时间窗口，报告主备偏差中位数和有效窗口的极差。可测范围约 ±20 ms。信号不唯一或有效窗口少于三个时不提供建议。
3. 正的测量值表示备机更晚。例如 48 kHz 下测得备机晚 48 个采样，点「应用反向补偿」后，下次预约起播将提前 1 ms。也能手动输入采样数，负值提前、正值延后。波动过大时先检查时钟和音频缓冲。补偿只影响备机下次同步起播，不改变播放中音频，不在演出中追赶或变速。重启应用后补偿归零。
4. 再录一次核验，比较整首开头和结尾。软件按样本间隔计算目标时间，并给 MIDI 播放包写入主机时间戳。Logic 控制面板的响应、插件延时、音频缓冲和独立声卡时钟仍可能产生偏差。测量分辨率和实际两机锁相精度是不同指标。持续锁相需要合适的硬件和同步配置，参见 [Apple Logic Pro 同步概述](https://support.apple.com/en-bh/guide/logicpro/lgcpfffd9371/mac)。

### 双机实机验收

- [ ] 分别用有线和 Wi-Fi 测试起播、暂停、停止、跳转、段尾循环和跨歌准备。检查各页面的时间码与 Logic 一致。
- [ ] 双路播放过程中拔掉网线，确认单路提示，检查 Wi-Fi 跳转只有一次。接回并确认两路恢复，然后单独关闭 Wi-Fi 再重复。
- [ ] 在实际插件和输出配置下，分轨录下主备同一瞬态，核对开头、最长曲目末尾及整场排练后的偏差。不要只看软件时钟。
- [ ] 排练主机故障与双路全断，验证外部音频切换、备机自动接管、主动断开不误触发和灯光歌词仅单路发送。未通过排练前请保留独立备份方案。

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

- GuideCues 会居中显示在演出页内，播放控制仍可用。点右上角关闭、按 Esc 或点击面板外的空白处退出。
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

安装包不含源码与签发工具。

[Apple 控制面板端口](https://support.apple.com/en-asia/guide/logicpro/ctls718dd91b/12.3/mac/15.6) · [输出分配](https://support.apple.com/en-gb/guide/logicpro-css/ctls72226f1e/11.2/mac/14.4) · [标记导航](https://support.apple.com/guide/logicpro-css/marker-button-overview-ctls722283e4/mac)

---

## English guide

Pro Sync is a live playback controller for Logic Pro. Build a setlist, jump between sections, loop a passage and control the mixer while Logic plays the audio. Demo mode is silent and sends no MIDI.

### Rehearsal features

Quit previous versions and use 0.10.1 on both Macs. Keep it in a separate folder. The new features have passed local loopback tests. Rehearse on both physical Macs and show hardware before use.

### Mobile control

Click the blue Remote button in the top toolbar. The button turns green when devices are connected. Choose a trusted local Wi-Fi or USB IPv4 interface and start the server. Scan the QR code with Camera, or enter the address at https://pro-sync.pages.dev/remote/#connect and enter the six-digit code on the Mac-hosted page. You can omit the default port 52180. If busy, Pro Sync selects a free port. Use the full address shown on your Mac. Each code works once and expires after three minutes. Local HTTP is unencrypted. Stop the server to revoke all devices without stopping playback.

Connect a USB-C data cable, unlock the device and trust your Mac. When USB direct appears, select it and scan the current QR code. No hotspot or Wi-Fi is needed on this link. Re-pair if the address changes. The top-left button toggles fullscreen or a compact layout where browser fullscreen is unavailable. Mixing and manual MIDI CUE require explicit permissions. Following backups and recording are read-only. Rehearse on your hardware before live use.

- Open MIDI CUE with Logic stopped. Map Pro Sync Lyrics and Pro Sync Lights in the receiving apps, or select hardware destinations. Keep these ports out of Logic instrument and synchronization inputs. Add Note, CC or PC actions per section. Offset 0 fires on entry. Loops retrigger cues. Test sends one live message even when Arm cues is off. Arm cues for playback. Demo and recording suppress output. Use Cue file to move a JSON cue sheet between matching projects. Import replaces the local cue list and preserves routing.
- In [Logic Project Settings → Synchronization → MIDI](https://support.apple.com/en-us/102005), select Pro Sync MTC In and enable MTC. Select Pro Sync MTC or an external destination, then turn on Relay MTC. This passes through incoming quarter and full frames, without generating LTC.
- Activate both Macs, open identical projects, verify Beats feedback and isolate the backup audio path. Stop both transports and turn off Logic cycle. In Dual Mac, start the primary and enter its LAN IP and pairing code on the backup. Choose matching modes. Use Ethernet on TCP 49283, Wi-Fi on 49284 or both on separate subnets. Enter both primary IPv4 addresses for dual operation. Allow local networking and inbound connections. Only marker names, order and positions are compared. Verify tempo, media and latency separately.
- Start from a marker on the primary. Only Pro Sync play, pause, stop and marker jumps are mirrored, including loop returns. Direct Logic actions do not sync. A difference above 0.25 beats or a transport mismatch raises a warning. The millisecond estimate compares timestamped Beats feedback. Positive values mean this Mac is ahead. With auto-correction enabled, stable drift of 40–180 ms for two seconds can trigger a backup-only seek at the next marker. Check the result on the display. Allow at least 20 seconds between corrections. Unstable timing, loops, queued jumps or missing markers can prevent a correction. A seek may be audible. This does not guarantee sample lock. Auto takeover is enabled by default. After at least 0.3 seconds of matching, advancing playback, a running backup may take control on total link loss or a stalled primary. The active loop and queued jump can carry over within the same section. This sends no new play or locate message. The backup inherits the last confirmed cue and MTC switches independently. Import the same cue sheet, check each local output and supply matching Logic MTC on both Macs. Past cues are skipped. Missing or mismatched cue routes and absent MTC input can prevent output.

In a protected session, the primary suspends show MIDI if acknowledgements lapse for about 350 ms, even if only the backup failed. After a link loss the backup waits at least about 450 ms from its last confirmation. Gaps and missed cues can occur. Check the other Mac before manually rearming after disconnect. A network partition can leave the primary running. Audio switching remains external. Rehearse a link failure before use.

The display below Play is always present on Stage, Mixer, MIDI CUE and Dual Mac. It monitors Logic MTC even with external relay off, then falls back to the Logic LCD. Unknown fields use dashes. Demo uses simulated time.

Paired starts allow 40 ms for Ethernet or 80 ms for Wi-Fi and dual operation. This is scheduling lead, not measured audio latency. Both paths carry the same commands with duplicate suppression. Monitor round trip, variation, missing acknowledgements, position stalls and drift. Rehearse cable and Wi-Fi failures separately. One remaining path keeps running and the missing path retries. If takeover is disabled or the backup is not ready, use manual control. After takeover, stop before re-pairing. Compare actual audio transients at the start and end of a full set.

In **Failover & trim**, choose a single stereo WAV or AIFF recorded with a common clock. Use matching material on both sides, primary left and backup right. Measure with trim at zero, apply the inverse offset and record again. Trim affects the next scheduled backup start only, up to ±20 ms. Negative values advance the start. Settings reset on quit. One-sample measurement resolution does not guarantee sample-locked playback. This feature never changes audio routing, gain or mixer settings.

### Activation, clocks and updates

Select Activate while activation is open. Pro Sync checks the signed status on GitHub without sending a device code. Activation remains valid offline after the window closes. Activate again after changing Macs or clearing credentials. Existing 0.8.2 licenses remain valid and can be imported via Restore previous license.

Enable Clock and Section clock separately in settings. Timecode needs Accessibility, live reading and a visible hours/minutes/seconds LCD in Logic’s Tracks window. Disable launch checks if preferred. Stop playback and recording, check for updates and confirm download. After verification, confirm installation and restart. Use a writable folder and recheck Accessibility after upgrading.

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

The GuideCues panel stays centered over Stage. Press Escape, click outside it or use its close button to dismiss it. Open **GuideCues** to search, preview and drag any of 108 WAV files into Logic. Files are copied to `~/Library/Application Support/Pro Sync/GuideCues`. Include audio assets when moving a project to another computer.

### Mixer and hardware outputs

Open **Mixer** and check the device name. The lock protects faders only. M mutes and S solos. Select a physical output below a fader and click **Apply output** to confirm. Cancel discards a local selection. Do not change banks or surface modes during confirmation.

A six-channel interface offers stereo pairs 1–2, 3–4 and 5–6 plus mono outputs 1 through 6. Buses and unavailable destinations are excluded. An em dash indicates an unverified route, an unused strip or missing feedback. Check the hardware assignment in Logic and click **Refresh outputs**.

### Compatibility and source builds

The previous release was tested with the Chinese interface of Logic Pro 13. Other languages, timing formats, meters and control-surface layouts may affect detection. Source and signing tools are excluded from the installation archive.
