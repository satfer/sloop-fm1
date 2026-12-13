<p align="center"><img src="../assets/logo/sloop-logo.png" alt="SLOOP" width="420"></p>

<p align="center"><b>为 M-VAVE FM-1 打造的现场演奏型 Groovebox 固件，适合各种风格。</b><br>
免费开源（GPL-3.0），基于 Leo Kuroshita / Hügelton Instruments 的 <a href="https://github.com/hugelton/Felucca">Felucca</a>。</p>

<p align="center">
<a href="https://isod89.github.io/sloop-fm1/"><b>通过浏览器安装</b></a> ·
<a href="GUIDE.md">完整指南</a> ·
<a href="SLOOP.md">手册</a> ·
<a href="DEMARRAGE-RAPIDE-FR.md">法语快速入门中译本</a> ·
<a href="https://isod89.github.io/sloop-fm1/webapp/editor/">网页编辑器</a> ·
<a href="https://github.com/isod89/sloop-fm1/releases">版本发布</a> ·
<a href="https://github.com/isod89/sloop-fm1/issues">报告问题</a>
</p>

---

SLOOP 将 FM-1 变成一台可现场演奏的四轨 Groovebox，拥有**三台合成器和一台鼓机**（白键上有 16 种鼓声），十二种合成引擎，153 个音色，37 套鼓组，可使用自己的采样，亲手演奏编排歌曲，还支持 USB 音频、插孔 MIDI 输入和 MIDI 时钟。现在又加入了**物理建模**（吉他、西塔琴、钟铃、手鼓）、**噪声**引擎、**支持 DX7 音色的六算子 FM**、**参数锁**、**微移**、**加花**、段落**快速串联**和**将音序器送到 MIDI 输出**的功能。House、techno、hip-hop、trap、drum & bass、amapiano、synthwave、lo-fi、ambient、chiptune，风格由你决定。没有出厂乐句，也不用先载入什么，听到的一切都是你自己演奏的。

> **当前状态。** 2.8.5（采用较新 UC25HQ80 闪存芯片的 FM-1 现在可以保存和更新，之前被当成了未知芯片）。2.8.4（修复 3.5 mm 和 USB 输出的音尾失真，UNISON 不再同相叠加声部，PHYS 弦乐音准校正，NZ ARCADE、SAMPLE 和 GRAIN 能跟随键盘最高音区的音高，用力按功能层按钮也能打开页面，REC READY 中旋钮只改变对应的参数，支持用 V16 恢复官方固件）。2.8.3（在其他音下方保持长音，POLY 轨上按住的音在叠弹录音和回放时持续发声，包括自由录音。叠录时它能跨过已有的音，SEQ → NOTES 的 LEN 也能延伸到后续音符的下方，比如旋律下持续的低音。MONO 或 LEGATO 音色会提示 *MONO: SET VOICE POLY*。MIDI 消息突发后不再卡音。节奏密集时底鼓不再消失。快速轻按按钮不再闪出功能层页面。重复播放采样或切片时从 ATK 开始，不再有咔哒声。第二核心误读时 FM-1 不再崩溃，SLOOP 以单核继续运行）。2.8.1（按住 OCT+ 打开的单步音符面板现在以窄条形式出现在屏幕底部，取代原先盖在音序器上的方框，让钢琴卷帘和鼓网格一直完整可见。再次打开时停在上次使用的行，方便快速执行 MOVE）。2.8 为合成器轨提供 NOTES 钢琴卷帘编辑器，鼓轨也有同样的单步面板。主屏显示正在播放的 A–D 段落，各滤波器可调共振，鼓轨也可用 FX 滤波器，鼓声 TUNE 可调噪声类音色，即时效果可调淡入淡出，MIDI 时钟输入更稳，支持 MIDI Bank Select。修复了 USB RESCUE，浏览器安装器通过握手识别 FM-1 加载器。移除了浏览器内的恢复原厂功能，请用 M-UPGRADE。继 2.6 的 27 种即时效果、INSERT 和 MIDI LEARN 后，2.7 引入双处理器核心、十五种琶音模式、KBD HOLD、鼓声 TUNE 和 DECAY、收藏音色、循环采样、QUANT off、MIDI 3 和自定义屏幕配色。仍是测试版，安装风险自行承担。若有发现，欢迎[反馈](https://github.com/isod89/sloop-fm1/issues)。更新会保留工程、预设、采样和设置，随时可回退（见[回退](#回退)）。

## 目录

1. [2.8、2.7 和 2.6 的新功能](#28-新功能)
2. [截图](#截图)
3. [功能](#功能)
4. [安装](#安装)
5. [60 秒做出第一段节奏](#60-秒做出第一段节奏)
6. [操作方法](#操作方法)
7. [菜单与 FM-1 设备设置](#菜单与-fm-1-设备设置)
8. [MIDI 与 USB 音频](#midi-与-usb-音频)
9. [网页编辑器](#网页编辑器)
10. [兼容性](#兼容性)
11. [故障排查](#故障排查)
12. [规格](#规格)
13. [文档](#文档)
14. [构建与测试](#构建与测试)
15. [参与贡献](#参与贡献)
16. [贡献者与致谢](#贡献者与致谢)
17. [许可协议](#许可协议)

---

## 2.8 新功能

已有 3,000 位朋友关注 SLOOP，感谢大家！2.8 让你能更细致地创作和打磨音乐，其中大部分改进都源自大家的留言和问题反馈。

- **NOTES 编辑器**为合成器轨提供钢琴卷帘式音符编辑器（SEQ → NOTES）。KNOB 1 选择音符（和弦内逐音选择），KNOB 2 调音高，KNOB 3 调时值，KNOB 4 调力度。PRESETS 缩放，EDIT 删除。在某一步按住 OCT+ 打开单步面板，可用 SLIDE、NUDGE、FILL、MOVE、COPY、DELETE。
- **DRUMS 网格也有同样的单步面板**，在鼓轨某一步按住 OCT+，可用 RATCHET、NUDGE、FILL、MOVE、COPY、DELETE，逐步调整律动。
- **屏幕显示正在播放的段落**，TRACKS 画面以各段的专属颜色显示当前段落（A 至 D）。
- **滤波器共振**，单轨滤波器增加共振调节，范围从 0（与之前一样干净）到 10（AUDIO → FILTER RESO）。
- **鼓轨也能使用 FX 滤波器**，FX → FILTER 页现可用于鼓轨，能实时扫频、塑造整套鼓的声音。
- **噪声类鼓声也能用 TUNE**，合成鼓组的 TUNE 现在能调节没有固定音高的鼓声（闭镲、沙锤、拍手）的明亮度。
- **即时效果切入更平滑**，可设置即时效果的淡入淡出时间，从瞬时到约三分之一秒（按住 FX，再转 SELECT）。
- **MIDI Bank Select（CC 0）** 可访问 Program Change 的 128 个编号以外的所有预设，先是剩余出厂音色，然后按槽位排列用户预设。

**修复。** USB RESCUE（开机时按住 OCT-）现在能可靠地打开。浏览器安装器通过握手识别 FM-1 的更新加载器，即使 Windows 把加载器改名为通用 MIDI 端口也能找到。MIDI 时钟输入更稳定。SONG 段落沿用当前主题的颜色。FX FADE 移到 FX 层的 SELECT 旋钮。浏览器内的“恢复官方固件”选项已移除（请用 M-VAVE 自家的更新工具 M-UPGRADE）。

---

## 2.7 新功能

**2.7.1** 修复了一个崩溃问题。当 FM-1 第二核心未能及时完成分担的音频计算时，SLOOP 会停下它，改用单核继续运行。以前停核操作会误触发芯片警报，FM-1 显示红色 FELUCCA CRASH 画面后重启。现在改用安全的方式暂停第二核心（沿用 Felucca 1.6.1），只会短暂卡顿，音乐继续。崩溃画面也会显示更多信息（栈、第二核心状态），并停留 10 秒，足够拍照。

- **双核**，FM-1 的两个核心现在一起处理声音（andrerezemini，#111），处理余量约为以前的两倍，大量声部和 INSERT 效果不再引起噼啪声。默认开启（HOME 菜单 → SYSTEM → 2ND CORE）。
- 来自 Felucca 1.5.1 的**十五种琶音模式**（REPEAT、DNUP、UP+8、CONV、DIVG、PINKY、THUMB、WALK、CHORD），ORD 按实际按键顺序播放，换音色时琶音继续。
- **KBD HOLD**（#103），关闭琶音器时用 HOLD 保持和弦。停止播放时 **ARP SWG** 也有效（#52）。
- 按住琴键时**采样循环播放**（LOOP、LOOP+TAIL、过零循环点、读取 WAV 自带的循环信息），在编辑器的 Samples 页设置。
- 每套鼓组都能**逐个调整鼓声的音高与衰减**（DRUMS 画面新增 SOUND 页），随各段落保存。
- **各种扬声器都能听见底鼓。** 合成鼓组（808、909、606、TRAP 等）的底鼓原本是 50 Hz 正弦波，FM-1 扬声器、手机或耳塞放不出来，只剩轻微的咔哒声。现在加入驱动和音高扫动，让声音延伸到这些设备能播出的频段，同时提高了电平。
- **收藏音色**排在 PRESETS 列表顶部（PRESETS 页，KNOB 4）。
- REC 画面的 **QUANT off** 把实际演奏时机保存为微移量。可在长音之上**叠录**。
- **GLO → MIDI 3** 可从 MIDI 触发即时效果（FX CH），用任意 16 个音符打鼓（DR MAP 1-16），通过 MIDI 操作 14 个按钮（REMOTE），从 USB 发送 **CLOCK OUT**（#106）。**CC 74** 扫动每种引擎自己的截止频率（借鉴 @renebohne，#71）。
- **旋钮加速**（KNOB ACCEL）和 LEVEL / PAN 平滑过渡，借鉴 JIANT FM。
- **编辑器的 LIVE 页**让你用电脑、平板或手机完成整场演出。包括 PLAY / REC、BPM 和 TAP、在下一小节切换 A–D 段落、混音器（电平、静音、独奏、滤波器、声像、发送、音色）、以打击垫形式呈现的 27 种即时效果、琴键和鼓垫、加花、全屏与电脑快捷键。歌曲可以保存为文件并从**播放列表**播放。还有**场景**（8 个，立即切换或用若干小节渐变，带 A/B 交叉推子）、**PERFORM** 卡片（演奏轨的每个旋钮及其步位）、**串联**、用琴键**滚奏**和**擦除**、乐句工具、各个垫的调音和衰减、**混响与回声的瞬时发送**、总线**音量**、控制器的 **MIDI learn**、**锁定**、将整场演出**录为 WAV**，每张卡片上还有一个 **?** 用于查看说明。
- **双核运行更稳**，开机即将供电电压设为 M-VAVE 的原厂值（沿用 X0X 1.0.9）。
- **自定义屏幕配色**，编辑器 Theme 页（也支持浅色主题），MENU → COLOR。
- 为手机提供 **USB RATE**（44.1 / 48 kHz），松开 EDIT 后**保留鼓声 MUTE 模式**（#126）。
- **SAVE → SECTION A–D**（原 PROJECT 1–4），FM-1 存放一首歌，想保留多首歌可用编辑器做备份。

详见 [SLOOP.md](SLOOP.md#27-新功能)。2.6 的工程、自动存档和备份可直接载入。2.7 保存的工程也能在 2.6 打开，但不含 2.7 新功能。

## 2.6 新功能

- **27 种即时效果**，黑键新增十一种（按住 FX），分别为 KILL LOW / MID / HIGH、REWIND、OCT UP、FLANGER、AUTO-PAN、FREEZE、LOOP 8T、MONO、FADE OUT。
- **来自 Felucca 1.4 / 1.5（Leo Kuroshita）**的功能包括每轨一个 **INSERT** 插入效果（SOFT、HARD、FOLD、FUZZ、CRUSH、PHASR、FLANG、CHOR，带干湿比），**LFO 2**（速度同步 SYNC、TRIG NOTE / FREE、POL BI / UNI），**ENV SYNC**（以音符时值设置起音、衰减、释放），可选 LP、BP 或 HP 的 **ANALOG 滤波器**，按步数设置的音长 **LEN** 和每步的**力度**，**MIDI LEARN**（GLO + F#3），以及锁存琶音修复（#191）。
- **TEXTURE** 在混音下铺一层循环背景声（黑胶、磁带、雨、风、收音机、房间底噪或自己的采样），随速度缓缓起伏，不占音轨（GLO → TEXTURE）。
- **现场静音单个鼓声**，按 EDIT + 黑键，再按对应鼓声的琴键。
- MIDI 键盘的**延音踏板和弯音**（弯音范围在 GLO → MIDI 2 设置）。
- **每轨独立 MIDI 通道**（GLO → MIDI 的 CH1、CH2、CH3、OTHER），用于连接外部音序器的输入输出（鼓 10、贝斯 2、铺底 11、主奏 8 等）。感谢提出需求的观众！
- **用 MIDI 键盘逐步输入**，在 STEP 页，外接键盘演奏的音和 FM-1 琴键一样可写入步位。
- **Program Change、1/4D 延迟、REV / ECHO THROW**（FX + OCT− / OCT+），沿用 Felucca 1.5.1。
- **擦除已存循环**，SAVE → PROJECT → ERASE（KNOB 2）清空一个工程槽位，即歌曲段落 A–D。感谢提出需求的观众！
- **离线网页编辑器**，*Download the editor* 将编辑器存为一个文件，在 Chrome 或 Edge 中可离线运行。也可用 *Install the app*（支持 Android），之后编辑器和安装器都能离线打开。
- **MIDI IN 只用一个通道**（GLO → MIDI 2 → IN = CH 1 … 16），适合用同一根线驱动其他设备的音序器。
- **屏幕字迹更粗**，采用 Terminus Bold，全大写。
- 按住音符时载入音色，或滤波器（单轨、鼓轨、总线 FILT）开始收紧时**不再有咔哒声**。
- **输出更干净**，总线限幅器能提前预判，调高 MASTER 时响亮的底鼓和贝斯不再有噼啪声（耳机里尤其明显）。
- **网页编辑器修复**，在第二条轨上设相同值（先把鼓轨 DIV 设为 1/8，再把 1 轨设为 1/8）时会重新发送。
- **安装器能找到运行 CLIPPER 的 FM-1**（或使用自定义 USB 端口名称的其他固件）。

详见 [SLOOP.md](SLOOP.md#26-新功能)。2.5 的工程、自动存档和备份可直接载入。2.6 保存的工程无法在 2.5 打开（更新前请保留备份）。改过 GLO → MIDI 或学习过 CC 后再回到 2.5，请从备份恢复 SYN 鼓组（2.5 不读取 2.6 设置，会重新初始化它们）。

## 2.5 新功能

- **PHYS 物理建模。** 第十一种引擎，来自 Felucca 1.0（Emilie Gillet 的 DaisySP 和 Mutable Instruments Rings 模型），包括拨弦与击弦、条形振子与钟铃、鼓膜和带共鸣弦的弦乐器。共有 26 个音色，包括吉他（NYLON GTR、STEEL GTR、MUTED GTR）、PLUCK BASS、KOTO、BANJO、SITAR、TANPURA、PHYS HARP、CHIMES、BIG BELL、VIBRA BAR、STEEL PAN、WOOD BLOCK、CELLO BOW、GLASS BOWL、TABLA、CONGA、TIMPANI 等。
- **NOISE。** 第十二种引擎，来自 Felucca 1.0。将从模拟到数字的各种噪声送入共振滤波器。包括 WIND、RAIN、OCEAN、VINYL、HISS、RISER、NZ SNARE、BITCRUSH、RADIO、NZ ARCADE、NZ METAL。
- **153 个出厂音色**（2.4 有 76 个），新增 77 个，全部匹配了电平。除 PHYS 和 NOISE 外，还有低音吉他、单音与锯齿波贝斯、竖琴、钢鼓、钟琴、钢片琴、木琴、管钟、排箫、口琴、手风琴、70 年代弦乐合成器（ENSEMBLE）、80 年代复音合成器、摇滚与教堂风琴、粒子云（STR CLOUD、SHIMMER、DRONE、PNO FREEZE、HORN CLOUD）、芯片音色（NES BASS、CHIP CHORD、WAVE LEAD 等）、CZ 主奏／铺底／共振音色、ROBOT 和 VOX PAD。见[音色库](SLOOP.md#音色库)。
- **增加两种引擎，不额外占内存。** GRAIN、FM6、PHYS 将每轨较大的状态数据放在同一块共享区域（一轨一次只用一种引擎），所以新引擎完全不增加内存开销。音高表从 8 KB 缩小到 768 字节。所有 2.4 音色的渲染结果都与之前逐位一致。
- **网页编辑器新增钢琴卷帘、MIDI 文件和歌曲编辑。** **Sequencer** 页有**长度**控制（1–64 步，步位立即重绘），可用鼠标绘制、删除、拉伸音符和和弦的**钢琴卷帘**，以及针对所选轨的 **Export MIDI / Import MIDI**（鼓轨也支持，使用 GM 鼓音符）。写入前会预览哪些音要移动、哪些放不下。新 **Song** 页可像 FM-1 的 SONG 画面一样编辑 A–D 段的顺序。感谢提出建议的观众！
- **USB 音频也支持 48 kHz，可以录进手机。** 当手机、平板或应用要求 48 kHz 时（许多只接受 48 kHz），FM-1 的 USB 音频输入现在也能以该采样率运行，由 FM-1 内部重采样（沿用 Felucca 1.1.5）。接上手机即可录进采样应用。44.1 kHz 下没有变化。
- **Drum synth，自制鼓组。** 网页编辑器新增页面，可修改合成鼓声的每一项参数，包括音调及音高下滑、起音敲击声、噪声（白噪声、808 金属声、芯片噪声、拍手）、滤波器、驱动和电平。FM-1 会立即播放每次改动。四套自制鼓组 **SYN1–SYN4** 排在鼓轨 KIT 其他鼓组之后，保存在 FM-1、备份和文件中。
- **一次导入 DX7 音色卡带。** 把 .syx 文件拖到编辑器的 FM6 面板，勾选最多 27 个音色（默认勾选前 27 个），点 **Store cartridge in bank** 一次写入 B1、B2……覆盖前会询问。还可选择同时加入用户预设，之后在 FM-1 上用 PRESETS 和 SELECT 按名称找到它们，或用 PTCH 选择。感谢提出需求的观众！
- **鼓轨延迟发送。** GLO → DRUMS → **DLY**（在 REV 旁边）将鼓轨送入同步延迟，可以做出带回声的踩镲和 dub 风格军鼓。也可用鼓通道上的 CC 94 调节。感谢提出需求的观众！
- **MIDI CC**（沿用 Felucca 1.1.5）。现在可以用控制器旋钮调音色。CC 7 电平、10 声像、74 单轨滤波器、71 共振、73 / 75 / 72 起音／衰减／释放、5 滑音、91 / 93 / 94 混响／合唱／延迟发送，作用于通道演奏的轨道（与音符一样）。在此之前 SLOOP 会忽略所有 CC。
- **摇摆度显示为 0 到 100。** 0 为平直，100 最强（一对步位按 75 / 25 的比例播放，相当于 MPC 的 75%）。过去显示为 50–75%。实际摇摆效果和你的工程都没变。
- **SEL 与按钮印字一致。** FX 和 ENV 之间的调性／音阶按钮现在统一叫 SEL（包括 SEL 和 SEL 2 页面、校准和指南），以前写作 SCL。注意与 SELECT 旋钮区分。
- **DRUMS 页的力度表盘**从左边的 ghost 到右边的 hard（之前指针顺序错误，实际力度正确）。
- **修复**（2.4.1，并入 2.5）。导入 **AMS** 大于 0 的 DX7 音色（约占四分之一）时，过去会出现噪声和静电杂音，现在听起来和 DX7 一样。**节拍器**（和 REC 预数）现在有自己的声音，即使用自制鼓组、鼓轨静音或其他轨独奏也能再次听见。和弦模式下在 **STEP** 页按键会写入弹出的整个和弦，以前只写入根音。

2.4 的工程、自动存档和备份可以直接载入。回到 2.4 时，使用 PHYS 或 NOISE 的轨道会以另一种引擎打开。2.4 也不保留 SYN 鼓组（用 SYN1–4 的鼓轨会改用 USR3+4），所以请保留备份。

## 2.4 新功能

| | |
| --- | --- |
| **FM6，六算子 FM、DX7 音色** | 第十种引擎，采用 Felucca 1.0 移植的 Dexed（msfa）经典六算子 FM 合成。有 32 种算法，每轨一个完整音色程序，8 个出厂音色，FM-1 上有 27 个库位。网页编辑器可编辑每个算子，**导入 DX7 SysEx**（单个音色或 32 音色库），并能一次将整张卡带存入音色库。 |
| **参数锁** | 按住步键，转 **PRESETS** 让一个音色参数只在该步采用另一个值，**ALGORITHM** 选择参数。每轨 24 个，一步可以有多个。 |
| **微移** | 按住步键，用 **KNOB 4** 以 1/64 步为单位调整发声时机，从提前半步到推迟半步。 |
| **加花** | 按住步键，用 **OCT+** 设为 *fill only*（仅加花）或 *no fill*（加花时不响）。GLO + 键 **9** 在按住期间加花，键 **10** 在下一整小节加花。 |
| **快速串联** | 按住 SAVE，依次点 A B B C 等段落键，松开后各段按顺序循环播放，每段持续自身乐句的长度。 |
| **仅时钟** | GLO → MIDI 2 → **IN** = **CLOCK**，跟随 DAW 时钟，忽略它的音符。 |
| **音序器送到 MIDI 输出** | GLO → MIDI 2（或 SYSTEM）→ **OUT** = **SEQ**，步进、琶音和滚奏从 USB MIDI 输出，可驱动另一台合成器，或把音符录入 DAW。 |
| **自制鼓组** | 新增第四个采样槽 USR4。鼓轨 KIT 可选 USR1–USR4 或 **USR3+4**（约 15 秒的大鼓组）。16 种自选鼓声，每行一种。在编辑器新增的 **Drum kit** 页制作（把 WAV 拖到打击垫，按名称归类，调音高、增益、长度，选存放位置，用 ZIP 分享）。 |
| **全新网页编辑器** | 按 FM-1 的外观重新设计（黑色、四轨配色、实机像素字体）。每个按钮的页面排成一行行彩色旋钮，每行四个，数值像旋钮一样拖动，步位显示为实机同款方格。 |
| **CHORD+** | 和弦模式下，黑键改变和弦（大和弦 ↔ 小和弦、七度、挂四、九度、转位），按住和弦时也能改。STRUM 模拟扫弦，VLEAD 让各和弦的声部平滑衔接。借鉴 HiChord 和 minichord。 |
| **音乐可视化** | 在 TRACKS 画面轻按 HOME，提供 12 种全屏风格（示波器、频谱、声谱图、李萨如图、VU 电平表、圆环、磁带、LCD、弹跳、轨道、弦线、SLOOP 标志），转 SELECT 切换。 |
| **每轨一个滤波器** | 每条轨包括鼓轨都有一个旋钮，左低通、右高通。用 FX → FILTER 或按住 FX + KNOB 4 调节。可锁定到单步。 |
| **数值显示更大** | 没有图形的页面（EDIT、VOICE、GLOBAL 等）在屏幕中央用大字显示四个值。 |
| **SELECT 翻页** | 在参数页（LFO、FX、EDIT 等）转 SELECT 可切换同一组的下一页／上一页。在 HOME 仍调速度。 |
| **用琴键编鼓** | 在鼓网格页，琴键代表所选鼓声的各步，按一下写入，再按清除。选择鼓声或步位时会试听。 |
| **更长的步与附点延迟** | DIV 增加 **1/2**、**1 小节**和 **2 小节**，延迟增加**附点八分**和**附点十六分音符**。 |
| **修复** | REC 预数期间收到 MIDI START 立即录音。摇摆不影响三连音。按 PLAY 后立即转 DIV 不再跳步。SEQ 层的 DIV 可以选到 1/2、1 小节、2 小节。歌曲播放中编辑器不写闪存。*12 kHz* 现在能完整显示。 |

2.3 的工程、自动存档和备份可以直接载入。完整列表及更早版本的变化见 [SLOOP.md](SLOOP.md#24-新功能)。

## 2.3 新功能

| | |
| --- | --- |
| **USB 音频** | USB 连接时，FM-1 也是音频输入设备（*Felucca*，44.1 或 48 kHz 立体声，免驱动）。用同一根线就能在 DAW、Audacity 或手机采样应用里录音。电平可跟随 MASTER 旋钮，或固定为全电平（HOME 菜单 → **USB AUDIO**）。来自 Felucca 1.0。 |
| **从插孔接 MIDI 键盘** | 3.5 mm TRS MIDI IN 已可使用，通过 TRS 转 DIN 转接头连接键盘或打击垫控制器。通道 1–3 演奏合成器，10 演奏鼓轨，4–16 演奏所选轨。不会卡音。 |
| **MIDI 时钟输入** | GLO → SYSTEM → **SYNC** = USB 或 TRS，SLOOP 逐个脉冲跟随 DAW 或鼓机的速度、START、CONTINUE、STOP，不会漂移。 |
| **按你的方式录音** | REC 画面有三个表盘，分别是 **mode**（*free* 速度跟随演奏，或 *tempo* 使用设定速度）、**length**（1、2 或 4 小节）、**start**（第一个音启动，或按 PLAY 后先**预数**一小节）。 |
| **暗处演奏的灯光** | HOME 菜单有 **LIGHTS**（所有按钮发光，LOW / MID / HIGH）、**KEYS**（C 键或所有白键）、**NOTES**（正在发声的音符点亮对应琴键，由 @renebohne 提供）。 |
| **备份与恢复** | 网页编辑器将 FM-1 的全部内容存成一个文件，包括正在创作的音乐、工程、用户预设、采样、设置，并能全部恢复。 |
| **CHOP 支持任意长度** | 超过一个采样槽容量（约 7 秒）的录音也能用。保留想要的切片，缩短它们，或用 **Fit to slot**。 |
| **恢复官方固件** | 先做备份，再用 M-VAVE 的 M-UPGRADE 和官方 FM-1 V16 固件（如果找不到 FM-1，可用 Clipper 安装页面的 Return to the official firmware，无需安装 Clipper）。 |
| **更稳定** | 旋钮每格都有响应。USB MIDI 不再丢音。过载时一次淡出一个声部，避开贝斯和主奏。琴键发声快一毫秒。改变 VOICE 后不再卡音。从闪存读回内容时检查更严格。 |

完整列表及 2.0、2.1 和 2.2 的变化见 [SLOOP.md](SLOOP.md#23-新功能)。发行说明见[版本发布](https://github.com/isod89/sloop-fm1/releases)。

## 截图

<p align="center"><img src="../assets/screens/sloop-2.6-screens.png" alt="FM-1 上的 SLOOP 2.6 画面" width="760"></p>

<p align="center"><sub>2.6 的 FM-1 屏幕采用粗体字体。图中有正在播放的音轨、27 种即时效果（按住 FREEZE，开启 REV THROW）、单轨 INSERT、与速度同步的 LFO 2、STEP 页的音符 LEN、TEXTURE 背景声、各轨 MIDI 通道（GLO → MIDI、MIDI 2）和 MIDI LEARN。</sub></p>

<p align="center"><img src="../assets/screens/editor-sound.png" alt="SLOOP 网页编辑器的 Sound 页，包含 INSERT、ENV SYNC 和 LFO 2" width="760"></p>

<p align="center"><sub>2.6 网页编辑器的 Sound 页，显示 INSERT 和干湿比、ENV SYNC、LFO 2（SYNC、TRIG、POL）。</sub></p>

<p align="center"><img src="../assets/screens/editor-midi-texture.png" alt="SLOOP 网页编辑器的 MIDI 和 TEXTURE 设置" width="760"></p>

<p align="center"><sub>Settings 页，各轨 MIDI 通道、其他通道和弯音范围，以及 TEXTURE 背景声。</sub></p>

<p align="center"><img src="../assets/screens/sloop-screens.png" alt="FM-1 上的 SLOOP 画面" width="760"></p>

<p align="center"><sub>其他画面也采用 2.6 的外观。图中有鼓网格和鼓组、SEQ 层按住某一步时的画面（音符、力度、连击和一把参数锁）、GLO 混音层、SAVE 层的歌曲段落与串联、PHYS、FM6、琴键上的和弦（SEL）、音乐可视化。</sub></p>

<p align="center"><img src="../assets/screens/editor-drumsynth.png" alt="SLOOP 网页编辑器的 Drum synth 页" width="760"></p>

<p align="center"><sub>网页编辑器的 Drum synth 页，每种鼓声的每项参数改动都能在 FM-1 上立即听见。</sub></p>

<p align="center"><img src="../assets/screens/editor-cartridge.png" alt="SLOOP 网页编辑器 FM6 面板上的 DX7 音色卡带" width="760"></p>

<p align="center"><sub>把 32 音色的 DX7 卡带拖入 FM6 面板，勾选 27 个音色，一次写入音色库。也可同时存为用户预设。</sub></p>

<p align="center"><img src="../assets/screens/editor-pianoroll.png" alt="SLOOP 网页编辑器的钢琴卷帘" width="760"></p>

<p align="center"><sub>钢琴卷帘，用鼠标绘制、删除和拉伸音符及和弦，旁边有 Export MIDI / Import MIDI。</sub></p>


## 功能

### 现场演奏，按住按钮再碰琴键

每个功能按钮都是一个**功能层**。按住它，16 个白键和四个旋钮会改变用途，屏幕会显示具体用法。轻按打开对应页面。按住功能层按钮再轻按 HOME 可**锁定**该层，让双手都能自由操作。

| 按住 | 白键 | KNOB 1 · 2 · 3 · 4 |
| --- | --- | --- |
| **FX** — 即时效果 | 27 种即时效果作用于整个混音。白键有 1/4–1/32 循环、卡顿重复、倒放、磁带停转、半速、滤波扫频、电话音、降位深失真、混叠、门控、回声、磁带抖动。黑键（2.6）有切除低／中／高频、倒带、升八度、镶边、自动声像、冻结、1/8T 循环、单声道、淡出 | FILTER · DUST · DUCK · 单轨滤波器 |
| **EDIT** — 擦除 | 循环播放时擦除鼓声或音符（停止时从整段乐句中擦除）。黑键用于现场静音单个鼓声（2.6） | SHIFT · LENGTH ×2 / ½ · TRANSPOSE |
| **ARP** — 滚奏 | 按网格重复音符，录制为步内连击 | RATE（1/8 … 1/64） |
| **SEQ** — 步进 | 当前页的 16 步。按住步键可调力度、连击、微移、参数锁（PRESETS / ALGORITHM）、加花条件（OCT+） | SOUND / NOTE · DIV · SWING · LENGTH（按住步键时为 SOUND / NOTE · LEVEL 或合成器的 VELOCITY · RATCHET · NUDGE） |
| **SEL** — 调性 | 歌曲主音 | CHORD · SCALE · KEYS · TRANSPOSE |
| **GLO** — 混音 | 1–4 静音，5–8 独奏，9 加花（按住），10 下一小节加花，16 点按测速。F#3 开关 MIDI LEARN（2.6） | 1–4 轨的电平 |
| **SAVE** — 歌曲 | 1–4 播放 A–D 段（保持按住并点多个键快速串联），5–8 把循环存入对应段落，13 循环／歌曲，14 录制歌曲，16 串联顺序 | — |

按住功能层时键 1、5、9、13 微亮，它们是屏幕 4 × 4 网格中每一行的第一个键。**EDIT + OCT− / OCT+** 用于撤销／重做。

### 鼓机

- **白键上有 16 种鼓声**，从底鼓到牛铃。黑键重复左侧白键的声音（方便双指快速滚奏）。
- **幽灵音与重击**，演奏时按住 OCT− / OCT+。每一击保留力度档位（GHOST、SOFT、NORM、HARD）和**步内连击**次数（x1–x4）。
- **37 套鼓组**，全部匹配了电平。采样真鼓有 5 种处理版本（CC0 录音室录音），另有 32 套合成鼓组，分别为 808、909、606、80s、vintage、trap、drill、boom bap、lo-fi、phonk、house、deep house、techno、minimal、electro、disco、UK garage、jungle、dubstep、reggaeton、amapiano、afrobeat、latin、tribal、synthwave、chiptune、arcade、glitch、industrial、hyperpop、ambient、爵士鼓刷。每种合成鼓声都按经典鼓机的方式构造，轻击时声音更轻也更暗。还支持**自制鼓组**（2.4），鼓轨 KIT 选 USR1–USR4（或 USR3+4，约 15 秒）可播放你从编辑器 Drum kit 页写入的采样槽，每行一种自己的鼓声。另有（2.5）**SYN1–SYN4**，即用编辑器 Drum synth 页制作的合成鼓组。
- FM-1 上有**网格和鼓组页面**（在鼓轨按 EDIT 或 SEQ）。在网格上，琴键代表所选鼓声的各步（可以试听）。网页编辑器里有 16 行网格。

### 合成器与音色

- **十二种引擎**，模拟、四算子 FM、**支持 DX7 音色的六算子 FM（FM6，2.4）**、相位失真、三振荡器、音轮风琴、共振峰人声、粒子合成、低保真芯片、采样器、**物理建模（PHYS，2.5）**、**噪声（NOISE，2.5）**。
- **153 个音色，按类别浏览**。贝斯（滑音 808、acid 303、reese、FM、低音吉他），吉他、西塔琴和筝（物理建模），键盘（Rhodes、真正的施坦威三角钢琴、house 和 afro 键盘），风琴和手风琴，铺底（弦乐合成器、粒子云），主奏（超级锯齿波、说话箱、排箫、口琴），拨弦与钟铃（竖琴、钢鼓、钟琴、钢片琴、木琴），短促和弦与 dub 和弦。每个音色都已匹配电平。另有 **32 个槽位**供保存自己的预设。
- 包络（带适合 808 的音高冲击，2.6 起可通过 ENV SYNC 使用音符时值）、LFO（2.6 支持速度同步、自由运行或单极模式）、琶音器、滑音与声部模式（POLY、MONO、LEGATO、UNISON）、单轨驱动、**INSERT 插入效果**（2.6，软／硬削波、波形折叠、法兹失真、降位深失真、移相、镶边、合唱）和切片器。ANALOG 滤波器可设 LP、BP 或 HP（2.6）。可发送到**立体声合唱**、**同步延迟**（含附点八分和附点十六分音符）及**立体声混响**。
- **调性与和弦（SEL）**，为所有合成器设置歌曲主音，16 种音阶，一键和弦（三和弦、七和弦、九和弦、挂四、强力和弦），可让琴键吸附到音阶内，或把音阶排在白键上。

### 录音与音序器

- **随弹随录，无需节拍器。** 播放中按 REC 立即录音，每一遍都叠加在原有内容上（叠录）。系统扣除琴键约 12 ms 的延迟，让音符落在你实际听到的位置。
- **REC 画面（2.3）**的 **mode** 可选 *free*（没有预设速度或网格限制，自由弹奏，最后一小节结束后在下一小节的第“一”拍按 REC，循环长度决定速度）或 *tempo*（按设定速度录制）。**length** 可选 1、2、4 小节，**start** 可由第一个音启动，或先**预数**一小节。
- **按住 REC 约 2 秒**清空一轨，**撤销／重做**可找回它。
- **每轨 64 步**，各轨独立设置长度和细分，步长从 1/32 音符到两小节（不同节拍保持相位同步）。每步和弦最多 4 音，支持延音连线、滑音，**MPC 摇摆度**从 0（平直）到 100。所有功能共用一个采样点级精度的时钟，任何速度下都不漂移。
- **参数锁、微移与加花（2.4）**。按住步键可以为这一步单独设置任意音色参数，让它偏离网格，或让它只在加花时播放（或加花时不播放）。
- PLAY 灯每拍闪一次（视觉节拍器）。有声节拍器在 GLO → GLOBAL → CLICK 设置，不会录进乐句。

### 歌曲

最多保存 **A–D** 四个段落（SAVE + 键 5–8），现场从下一小节起播放所选段落（SAVE + 键 1–4），还能**边演奏边录下歌曲**（SAVE + 键 14）。保持 SAVE 按住，点多个段落键即可**快速串联**（2.4）。歌曲模式下按 PLAY 播放整条段落链，SONG 画面可手动编辑它。

### 效果与总线

- **27 种即时效果**（FX + 白键或黑键），与速度同步，包括 DJ 频段切除、倒带、混响冻结等。
- **总线**包含 **DUST**（老式采样器和唱片的质感，涉及位深、采样率、噼啪声）、**DUCK**（底鼓让合成器产生抽吸感）、**FILT**（DJ 滤波器，低通 ← 关闭 → 高通）和输出限幅器。
- **TEXTURE（2.6）**在混音下铺一层循环背景声，可选黑胶、磁带、雨、风、收音机、房间底噪或自己的采样，可调电平、音色和持续 1–16 小节的缓慢起伏。

### 自制采样

- **四个槽位**（USR1–USR4），每个约 7.4 秒，可由合成器轨演奏或用作鼓组（USR3+4 组成一套约 15 秒的鼓组）。每个槽位最多 16 个 WAV 文件，每个对应一个琴键。
- 网页编辑器中的 **CHOP** 可打开或拖入**任意长度**的录音（WAV、MP3、AIFF 等），播放时跟着打点（每次点按吸附到相应的敲击处），也可以自动找敲击点、按速度网格或等分切片。保留想要的切片，缩短它们或用 **Fit to slot**，然后发送到一个槽位，每键一段，或下载为 WAV 文件。

### MIDI

- **USB MIDI** 输入输出，符合 USB 类规范。
- **TRS MIDI IN**（3.5 mm 插孔，2.3），可接键盘或打击垫控制器。
- **MIDI 时钟输入**（USB 或 TRS），包括速度、START、CONTINUE、STOP。
- **MIDI CC**（2.5）可从控制器旋钮调电平、声像、滤波器、共振、包络、滑音和发送量。**MIDI LEARN**（2.6）可把控制器上的任意旋钮映射到某条轨的任意参数。
- **MIDI 输出**始终发送手弹的音。设 GLO → MIDI 2 → OUT = SEQ 还会发送音序器、琶音器和滚奏（2.4）。
- 详见 [MIDI 与 USB 音频](#midi-与-usb-音频)。

### USB 音频（2.3）

FM-1 也是一个 **USB 音频输入设备**。在电脑上可直接录制它的总输出，无需另装驱动，与 MIDI 和编辑器共用同一根线。详见 [USB 音频](#usb-音频在电脑上录制-fm-1)。

### 暗处演奏的灯光（2.3）

所有按钮都能发光，让黑色 FM-1 上的标签清晰可读。也可点亮 C 键或所有白键，或让正在发声的音符点亮对应琴键。详见[菜单](#菜单与-fm-1-设备设置)。

### 存储与安全

- **自动保存**，停止播放后放置 2.5 秒，作品就会保存。开机时 SLOOP 恢复到你离开时的状态。
- **1 首由 4 个段落（A–D）组成的歌曲**（更多歌曲可存为备份文件）、**32 个用户预设**、**27 个 FM6 音色程序**、**撤销／重做**。
- 通过网页编辑器进行**完整备份与恢复**（2.3）。
- **安全更新**，安装器在写入前检查固件包（SHA-256），更新加载器在启动前再次检查（CRC）。安装中断后再按 Install 即可完成。支持 **USB 救援**（开机时按 OCT−）。

## 安装

### 通过浏览器安装（推荐）

1. 在电脑上用 **Chrome 或 Edge** 打开 **[SLOOP 安装器](https://isod89.github.io/sloop-fm1/)**。
2. 通过 USB 连接 FM-1，用**数据线**直连（不要经过集线器）。
3. 按 **INSTALL**，允许 MIDI 访问，等到显示 *Done*。FM-1 重启后显示 SLOOP 标志。

无需自行下载或编译。工程、用户预设、采样和设置都会保留。安装后，**将 FM-1 拔下再插回一次**，让电脑找到它的 USB 音频输入。

### 其他方式

- **Python**，使用[发布版本](https://github.com/isod89/sloop-fm1/releases)的 `.fwsc` 文件，执行 `python tools/fm1_install.py sloop-2.4.fwsc`（需要 `pip install mido python-rtmidi`）。
- **自行构建**，见[构建与测试](#构建与测试)。在 Windows 下，`INSTALL-SLOOP.bat` 会构建 SLOOP 并在本地打开安装器。

### 回退

- **回到旧版 SLOOP**，安装其[发布版本](https://github.com/isod89/sloop-fm1/releases)的 `.fwsc` 文件（例如 [2.3](https://github.com/isod89/sloop-fm1/releases/tag/v2.3)）。采样、用户预设和设置都会保留。**2.4 保存的工程**（FUN5 格式，含参数锁、微移和加花）**在 2.3 或更早版本无法打开**。2.3 会把它们视为空工程，自动保存还可能覆盖正在创作的音乐。2.4 的备份只能恢复到 2.4。**回退前请先保存备份**，再次使用 2.4 时再恢复。
- **回到官方固件**，先用编辑器做备份。然后使用 M-VAVE 自家的更新工具 **M-UPGRADE**（m-vave.com → Downloads → PC Software），配合官方 **FM-1** 固件（PC Firmware → FM-1，**V16**，`FM-1.fwsc`）。请先关闭所有其他使用 MIDI 的应用。如果 M-UPGRADE 找不到 FM-1（SLOOP 在电脑上以自己的名字出现，部分系统上的 M-UPGRADE 因此不会列出它），打开 **Clipper** 的[安装页面](https://isod89.github.io/clipper-fm1/webapp/installer/)，用其中的 **Return to the official firmware** 功能加载这个 `FM-1.fwsc`（V16 或 V15，写入任何内容前会检查文件）。FM-1 上运行 SLOOP 时也能用这项功能，无需安装 Clipper。要回到 SLOOP，重新安装并恢复备份即可。

### 救援

- **FM-1 无法再启动 SLOOP**，只按住 **OCT−** 开机（*SLOOP USB RESCUE*），然后重新安装。
- **安装中断**，FM-1 会停留在更新模式，再按一次 INSTALL 即可完成。
- 如果 FM-1 完全无法启动，恢复需要使用 [FM-1-transporter](https://github.com/kurogedelic/FM-1-transporter)。

> 安装自定义固件的风险由你自行承担。不提供担保。

## 60 秒做出第一段节奏

1. **ALGORITHM** 转到 **4** 轨（橙色，鼓轨）。白键对应 16 种鼓声，**PRESETS** 选鼓组（试试 *808* 或 *BOOMBAP*）。
2. 按 **REC**，按自己的速度自由敲一段节奏。敲击时按住 **OCT−** 打出幽灵音，按住 **OCT+** 打出重击。
3. **最后一小节结束后，在下一小节的第“一”拍按 REC。** 循环闭合，系统按录制长度定速，敲击对齐网格，立即开始播放。（想用固定速度或预数？在开始前转 REC 画面的 KNOB 1 和 KNOB 3。）
4. 播放中再按 **REC** 就能叠录。按住 **ARP**，再按住踩镲键，打出踩镲滚奏。
5. **ALGORITHM** 转到 **1** 轨，按 **REC**，弹一条贝斯线。按住 **SEL** 再按歌曲主音所在的琴键。选 2 轨，按住 SEL 将 **KNOB 1** 转到 *7TH*，现在每个白键都能弹出一个和弦。
6. 按住 **FX** 再按白键或黑键插入即时效果。继续按住 FX，转 **KNOB 2** 调 DUST，转 **KNOB 3** 调 DUCK。
7. 弹错了？按住 **EDIT** 再按 **OCT−** 撤销。

## 操作方法

| 控件 | 作用 |
| --- | --- |
| **MASTER** | 音量（USB AUDIO 为 MASTER 时还控制 USB 音频电平） |
| **SELECT** | HOME 或功能层内调速度 · 参数页切换同一组的上一页／下一页 · DRUMS 切换网格／鼓组 |
| **ALGORITHM** | 选择音轨，1 · 2 · 3（合成器） · 4（鼓轨） |
| **PRESETS** | 所选轨的音色或鼓组 |
| **KNOB 1–4** | 对应屏幕底部四个表盘显示的参数，各有自己的颜色 |
| **OCT− / OCT+** | 调八度（同时按回到 0） · 鼓轨按住时为幽灵音／重击 |
| **FX · SEL · ENV · LFO · EDIT · GLO**（上排） | 轻按打开各自的页面 · 按住 FX、SEL、EDIT、GLO 进入功能层。**SEL** 是上排第二个按钮，在 FX 与 ENV 之间，与 SELECT 旋钮区分 |
| **HOME** | 进入 TRACKS 画面 · 在该画面上打开全屏音乐可视化（SELECT 切换 12 种风格，再按 HOME 关闭） · 按住打开菜单 · 按住功能层时轻按可锁定该层 |
| **SAVE** | TRACKS 上进入 SONG 画面 · 其他位置进入 SAVE 页面 · 按住进入歌曲层 |
| **ARP · SEQ** | 轻按打开各自页面 · 按住分别为音符重复和步进 |
| **PLAY** | 启动／停止四条轨，灯每拍闪一次 |
| **REC** | 播放中立即录音／停止录音 · 停止时进入待录（REC 画面） · 按住清空音轨 |
| **EDIT + OCT− / OCT+** | 撤销／重做 |

颜色对应关系为**蓝色**代表 1 轨和 KNOB 1，**绿色**代表 2，**黄色**代表 3，**橙色**代表 4（鼓轨）。白色表示正在操作的项目，红色表示录音。

## 菜单与 FM-1 设备设置

按住 **HOME**。菜单和页面一样分成四组，分别为 **SCREEN**（COLOR、ZOOM、KNOB ACCEL）、**LIGHTS**（LIGHTS、KEYS、NOTES）、**AUDIO**（LOWCUT、USB AUDIO、USB RATE，2.6 有 USB SERIAL）、**SYSTEM**（HARDWARE CALIBRATION、ABOUT）。**SELECT** 切换类别，**KNOB 1、2、3** 设置各行（每行标有对应旋钮的颜色），**PRESETS** 移动光标，**OCT+** 循环切换光标所在项的值或打开该项（CALIBRATION、ABOUT），**OCT−** 关闭。这些属于 FM-1 设备设置，独立于工程。载入工程或执行 NEW PROJECT 都不会改变它们，备份也会保留它们。

| 项目 | 选项 | 作用 |
| --- | --- | --- |
| **COLOR**（SCREEN） | 5 种配色，随后是你的主题（2.7） | 屏幕颜色，可在编辑器 Theme 页自制（并以一行文本分享） |
| **ZOOM**（SCREEN） | OFF / ON | 放大显示正在调节的数值 |
| **KNOB ACCEL**（SCREEN，2.7） | ON / OFF | ON 时旋转越快，每格跨度越大（借鉴 JIANT FM）。OFF 时每格一个值 |
| **LIGHTS**（LIGHTS） | OFF / LOW / MID / HIGH | 所有按钮按该亮度发光，当前启用的按钮保持全亮 |
| **KEYS** | OFF / C KEYS / WHITE KEYS / ALL KEYS | 让 C 键、所有白键或全部琴键也亮起 |
| **NOTES** | OFF / ON | 所选合成器轨正在发声的音会点亮对应琴键（也包括音序器的音符，每音至少亮十分之一秒），所有页面和功能层均有效 |
| **SPEAKER LOWCUT**（AUDIO） | OFF / ON | 为内置小扬声器切除低频 |
| **USB AUDIO** | MASTER / FULL | USB 音频输入的电平，跟随 MASTER 旋钮或固定为全电平 |
| **USB SERIAL**（仅 2.6） | OFF / ON | 供开发者使用的串口控制台，默认 OFF，以便 macOS 13–15 显示 USB 音频输入。下次启动时生效。从 2.7 起 FM-1 构建版本不再包含此项（闪存已满） |
| **USB RATE**（2.7） | AUTO / 44.1 KHZ / 48 KHZ | USB 音频输入提供的采样率。手机录音失真时选 44.1 KHZ。下次启动时生效 |
| **HARDWARE CALIBRATION**（SYSTEM） | | 琴键或旋钮响应错误时，校准面板映射表 |
| **ABOUT** | | 版本（*SLOOP 2.4*）、构建日期和致谢 |

另有两组 FM-1 设备设置在其他地方，即 **SYNC**（GLO → SYSTEM，可选 INT、USB 或 TRS）和 REC 画面的 **mode** 与 **start**。

## MIDI 与 USB 音频

### MIDI 输入

SLOOP 可以同时从两处接收 MIDI。

- **MIDI IN 插孔**（3.5 mm TRS）。用 **TRS 转 DIN MIDI 转接头**接入带 MIDI 输出的键盘或打击垫控制器。要是不响，换另一种转接头试试（A / B 型）。
- **USB**。可接电脑或手机（运行 DAW 或 MIDI 路由应用），也可接 USB MIDI 主机盒。

| MIDI 通道 | 演奏对象 |
| --- | --- |
| 1、2、3 | 合成器轨 1、2、3（2.6 可在 GLO → MIDI → CH1、CH2、CH3 为各轨任选通道） |
| 10 | 鼓轨（取 16 种鼓声中音高位置最近的一种，可在 GLO → MIDI → CH4 改通道） |
| 其他 | 当前选中轨。把键盘设到通道 4，它就会跟随 ALGORITHM 选轨（2.6 设 GLO → MIDI → OTHER = OFF 可忽略这些通道） |

**自定通道（2.6）。** 如果外部音序器已有通道分配（鼓 10、贝斯 2、铺底 11、主奏 8……），用 GLO → **MIDI** 设各轨通道（CH1、CH2、CH3、鼓轨 CH4，可选 OFF 或 1–16，收发共用，两轨不能共用一个通道）。其余选项在 GLO → **MIDI 2**，包括 **IN**、**OTHER**（SEL 让未分配给任何轨的通道演奏选中轨，OFF 忽略这些通道）、**OUT**、**BEND**。音符、CC 和 MIDI 输出都遵循这些设置。它们属于 FM-1 本机设置，关机后仍保留。

音序器还要用其他通道控制别的设备？设 GLO → MIDI 2 → **IN = CH 1 … CH 16**（2.6），SLOOP 就只在选中轨上响应指定的那一个通道，忽略其余通道。

USB 键盘**直接插到 FM-1 上**无法工作。两者都是 USB 外设，USB 连接需要一台主机（电脑、手机或 USB MIDI 主机盒）。不支持蓝牙 MIDI，SLOOP 和 Felucca 一样，从不开启无线模块。

### MIDI 输出

在琴键上弹的音始终通过 USB MIDI 输出，各轨走各自的通道（合成器 1–3，鼓 10）。设 GLO → MIDI 2（或 SYSTEM）→ **OUT** = **SEQ**，还能发送音序器、琶音器和滚奏弹出的音。每个音都有对应的结束消息，按 STOP 会结束所有仍在发声的音，从电脑或插孔收到的音符绝不会回传。在 DAW 中录下 FM-1 的 MIDI，就能得到由音符组成的乐句。

### MIDI 时钟输入

设 GLO → SYSTEM → **SYNC** = **USB** 或 **TRS**（INT 使用 SLOOP 自身的速度）。START 从头播放，CONTINUE 接着播放，STOP 停止。速度跟随主时钟，步位跟随每拍 24 个脉冲，SLOOP 因而不会逐渐跑拍。时钟停发半秒后，按 FM-1 的 PLAY 又能按本机速度播放。

**只收时钟（2.4）。** 设 GLO → MIDI 2 → **IN** = **CLOCK**，SLOOP 就会跟随时钟，忽略传入的音符（以及 CC）。当 DAW 或音序器还要给其他设备发送音符时，这很方便。

### MIDI CC（2.5）

MIDI 控制器的旋钮能调音色，作用于该通道演奏的轨道（和音符一样，1–3 为合成器，10 为鼓，4–16 为选中轨）。CC 和旋钮一样调节参数，0–127 覆盖整个参数范围。下表是 Felucca 1.1.5 的标准映射。

| CC | 调节内容 |
| --- | --- |
| 5 | GLIDE（滑音） |
| 7 | LEVEL（电平，鼓通道上为 GLO → DRUMS → LVL） |
| 10 | PAN（声像） |
| 71 | 引擎的共振（RES 或 Q，适用于 ANALOG、TRIO、VOICE、NOISE，其他引擎忽略） |
| 72 · 73 · 75 | 释放 · 起音 · 衰减 |
| 74 | 该轨的 FILTER，64 关闭，往下是低通，往上是高通（所有引擎及鼓轨都适用） |
| 91 · 93 · 94 | 混响、合唱和延迟发送量（鼓通道上的 91 和 94 对应 GLO → DRUMS → REV 和 DLY） |

其他 CC（如调制轮）会被忽略。从 2.6 起也支持**延音踏板**（CC 64）和**弯音**（范围在 GLO → MIDI 2 → BEND 设置，1–12 个半音）。

**MIDI LEARN**（2.6，沿用 Felucca 1.5 的做法）。按 **GLO + F#3**，转动 SLOOP 上想控制的旋钮，再转动控制器上的旋钮，最后再按一次 GLO + F#3。学到的 CC 无论从哪个通道传来，都会调节那条轨上的那个参数，取代上表的映射（最多 16 条，关机保留）。用 HOME 菜单 → SYSTEM → **MIDI LEARN CLEAR** 清除。详见 [GUIDE.md](GUIDE.md#midi-learn26)。

### USB 音频：在电脑上录制 FM-1

通过 USB 连接时，FM-1 还是一个**名为“Felucca”的音频输入设备**。支持 44.1 或 48 kHz（2.5 兼容只接受 48 kHz 的手机和应用）、16 位立体声，符合 USB 音频类规范，在 Windows、macOS 或 Linux 上无需另装驱动。在 DAW 或 Audacity 里选中它并录音，录到的就是主输出，和耳机里听到的完全一样（已过 DUST、DUCK 和 FILT）。同一根线上仍可使用 MIDI、网页编辑器和安装器。

- **电平。** HOME 菜单 → **USB AUDIO**。**MASTER**（默认）让录音和耳机一样跟随 MASTER 旋钮，录音时请把 MASTER 开得足够大。**FULL** 使用固定电平，相当于开满 MASTER，由限幅器防止削波，此时 MASTER 只管耳机（适合没有电平控制的接口）。
- **首次连接时**（以及安装后），电脑会重新将 FM-1 配置为 MIDI + 音频设备。若看不到输入，请拔下再插上。MIDI 端口名称不变。
- 音频输入功能来自 Felucca 1.0。

## 网页编辑器

在 Chrome 或 Edge 中从[安装页](https://isod89.github.io/sloop-fm1/)打开（或用[编辑器直达链接](https://isod89.github.io/sloop-fm1/webapp/editor/)），用 USB 接好 FM-1，按 **Connect**。编辑器实时跟随设备，转动 FM-1 上的旋钮，画面就跟着变。

**本地音频预听。** 用 `python3 tools/build_preview.py` 构建浏览器音频引擎
（需要 Emscripten，见 [BUILDING.md](BUILDING.md#浏览器音频预听)），生成本地网站并启动服务，
然后打开 `http://localhost:8766/webapp/editor/?mock=1`。按 **Connect**，再按 **Play loop**，
就能听到当前的四轨循环。预设、音色参数、速度、混音、步位、参数锁、FM6 音色程序以及
上传的采样都交给固件本身的 DSP 处理。它被编译为 WebAssembly，在 AudioWorklet 中以 44.1 kHz 运行。
预听区初始收起，便于查看音色编辑器。精简栏里保留 **Play loop** 和
**Stop**，还显示选中的音色及实时步位和音符。点 **Show preview** 可展开钢琴键盘或打击垫、音量
和音序。点 **Hide preview** 可再次收起，循环继续播放。两种视图中播放时
都能编辑音色参数。
点击音符或敲 **A W S E D F T G Y H U J K** 演奏。**空格**切换音序器启停，**Stop** 释放所有音符，
**Volume** 调节浏览器输出音量。**Current sequence** 显示四条乐句，高亮音频引擎
实际播放的步位，各轨按自己的长度和时值独立推进。超过
16 步的乐句会自动跟随翻页。单击合成器步位可启用或停用该步，重新启用时保留原来的
音符、力度、电平和步内连击。双击合成器步位可打开钢琴选音器，点一个琴键，
用 **− / +** 切换八度，再按 **Apply** 更改音高（或按 **Cancel** 保持原样）。
**Listen on click** 用该轨的乐器试听暂选音符，不会写入音序。
要改和弦，在钢琴上方选中一个和弦音，再改它的音高。空白
步位使用在轨道旁选定或在该轨琴键上弹出的新音。鼓轨每行是一种打击乐声，点格子可开关
这一下敲击，同一步其他鼓声不变。鼓轨起初以紧凑视图概览每
步的敲击。按 **Show drum grid**（或点概览中的一步）展开可编辑的鼓声行，按 **Hide drum
grid** 收起，不改变乐句，也不中断播放。常用和已编入乐句的鼓声始终可见，
按 **Show all 16 sounds** 显示其余鼓声。修改通过编辑器协议传到正在播放的循环。
**Follow playback** 和翻页箭头控制显示哪 16 步。当鼠标指针停在此处
或键盘焦点在此处时，自动翻页暂停，方便准确点击。**Full editor** 打开详细音序器（包括
和弦和延音线）。**Hide keys/pads** 隐藏琴键或打击垫，节省空间。
模拟设备在你编辑前保持原样，所做的修改
只在本次页面会话中保留。此模式不请求 MIDI 权限，也不会连接或更新 FM-1。
它预听当前工程循环，不模拟已存的 Song 段落顺序或硬件录音。
音频预听需要由服务器提供的网站，下载的单文件编辑器无法使用此功能。

**离线使用（2.6）。** 点 *Download the editor*（在 Connect 下方或安装页上），可把整个编辑器保存为电脑上的单个文件 `sloop-editor-2.6.html`，每个[发行版](https://github.com/isod89/sloop-fm1/releases)也都附带此文件。双击即可在 Chrome 或 Edge 中离线打开（Chrome 会询问一次是否允许使用 MIDI），用法与在线版相同。它在浏览器中有独立的音色库，与在线编辑器分开。用 Export / Import 或备份可在两者间转移音色。

**装成应用，Android 也能用（2.6）。** 联网打开一次[在线编辑器](https://isod89.github.io/sloop-fm1/webapp/editor/)或安装器，点 *Install the app*（在 Connect 下方或安装页上，也可用 Chrome 菜单 → *Install app* / *Add to Home screen*）。之后 SLOOP 应用就能离线打开编辑器，里面通往安装器的链接也能离线使用（包括要安装的固件）。应用仍是浏览器保存的在线网站，因此和在线编辑器共用音色库，每次 SLOOP 出新版，下次联网打开时会自动更新。Android 上请用应用，Android 版 Chrome 不允许下载的文件使用 MIDI。

- **Sound** — 选中轨的全部参数、引擎和预设。FM6 轨还有 **FM6** 面板，包含各算子、音色库和 **Import / Export SysEx**（DX7 单音色和整库）。
- **Sequencer** — 以方块或**钢琴卷帘**显示步位，以及轨长（1–64 步）。鼓轨显示 16 种鼓声 × 步位的网格，可调电平和步内连击，还能选鼓组。点击一步可调微移、参数锁和加花条件。**Export MIDI / Import MIDI** 可将选中轨导出为 MIDI 文件，也能再导入。
- **Tracks** — 四条混音通道条。
- **Song** — A–D 的段落顺序（SONG 屏幕），可选段落、设小节数和重复次数，以及歌曲结束后是否从头再来。
- **Library** — 用户预设和预设文件。
- **Samples** — 三个用户槽、文件和 **CHOP** 切片。
- **Drum synth**（2.5）— 自制合成鼓组 SYN1–SYN4，每种鼓声的每个参数都能随调随听。
- **Song & sections** — 段落 A–D 和 **Backup**（每首歌一个文件）。*Save a backup* 将 FM-1 上的全部内容写入一个文件（包括 FM6 音色库）。*Restore from a file* 全部还原（请先停止播放）。
- **Settings** — 全局、主输出（DUST、DUCK、FILT、ROLL）、鼓。

<p align="center"><img src="../assets/screens/editor-backup.png" alt="SLOOP 网页编辑器中的工程与备份" width="560"></p>

协议详见 [web/EDITOR_PROTOCOL.md](web/EDITOR_PROTOCOL.md)。

## 兼容性

| | |
| --- | --- |
| 设备 | M-VAVE FM-1（随时可以刷回官方固件） |
| 安装器和编辑器 | Windows、macOS 或 Linux 上的 **Chrome 或 Edge**（使用支持 SysEx 的 Web MIDI） |
| 线缆 | USB **数据线**，直接连接（不经过集线器） |
| USB 音频 | 任何支持标准 USB 音频类输入的电脑（无需另装驱动） |
| MIDI IN 插孔 | 3.5 mm TRS，使用 TRS 转 DIN MIDI 转接头（A 或 B 型） |
| 不支持 | 蓝牙 MIDI、直接插在 FM-1 上的 USB 键盘 |

## 故障排查

**安装器或编辑器找不到 FM-1。** 用 Chrome 或 Edge 和数据线直连，不用集线器，允许访问 MIDI。关掉所有其他使用 MIDI 的应用或标签页（DAW、M-UPGRADE、其他编辑器标签页），再刷新页面。

**安装中途停止。** FM-1 会在更新模式下等待，再按 INSTALL 即可。若 SLOOP 无法启动，开机时只按住 **OCT−**（*SLOOP USB RESCUE*），重新安装。

**合成器轨的黑键不响。** 该轨正用白键弹和弦或音阶（和弦模式下黑键用来改变和弦，即 CHORD+）。按住 **SEL**（在 FX 和 ENV 之间），将 **KNOB 1 CHORD** 和 **KNOB 3 KEYS** 都调到 OFF。鼓轨始终用得到黑键。

**从 MIDI IN 插孔接入后不响。** 换另一种转接头（A / B 型）试试，检查键盘通道（1–3 合成器，10 鼓，其余为选中轨。2.6 可用 GLO → MIDI 设置）。

**看不到 USB 音频输入。** 拔下 FM-1 再插上（安装后电脑要重新识别）。在 macOS 15 或更早版本的 Mac 上，SLOOP 2.7.1 及之前的版本只显示 MIDI，没有音频输入（这些系统的 Apple 驱动未能正确读取 SLOOP 的 USB 描述符）。更新到 2.7.2，再重新插上 FM-1。使用 2.6 时，还要检查 HOME 菜单 → **USB SERIAL** 是否为 OFF（默认值），然后重启 FM-1。Audacity 中选 Transport → Rescan Audio Devices。Windows 中进声音设置 → 录制 → 显示已禁用的设备。

**USB 录音太轻，或音量跟着旋钮变。** 将 HOME 菜单 → **USB AUDIO** 设为 **FULL**，或调大 MASTER。

**录下的音符会移到网格上。** SLOOP 会把录音量化到该轨步位上（由 **DIV** 决定，1/4 … 1/32、三连音）。在 2.7 中，可在 REC 屏幕用 KNOB 4 设 **QUANT off**，实际弹奏的时机就会以每步微移的形式保留。也可以设 DIV 为 1/32，或按住步键用 KNOB 4 微移。想调律动就用 SWING。

**织体密集时有些音会淡出。** 处理器已到极限，SLOOP 会逐个淡出声部（绝不动贝斯和主奏），以免出现杂音。减少持续按住的音，或换个负担较轻的引擎会有帮助。

**载入工程后 FM6 音色变了。** 工程记住的是该轨的音色程序槽号（PTCH），不保存程序本身。把编辑好的程序存进音色库（编辑器 → FM6 → Store in bank），再将 PTCH 指向它。

**灯光或 SYNC 又变回 OFF / INT。** 你退回了不会保存这些设置的旧版 SLOOP，请在 2.4 中重新设置。

还有别的问题？请[提交问题](https://github.com/isod89/sloop-fm1/issues)，写明你的操作、预期结果、实际情况和 HOME 菜单 → ABOUT 显示的版本。

## 规格

| | |
| --- | --- |
| 音轨 | 3 个合成器声部（共享 8 复音）+ 鼓（16 种鼓声，6 复音） |
| 音色 | 12 种引擎共 153 个预设（分类浏览，已匹配电平），六算子 FM 支持 DX7 SysEx 导入，音色库有 27 个程序，8 套采样（CC0），4 个自用采样槽（USR1–USR4），32 个用户预设 |
| 复音数 | 合成器轨共享 8 个声部。单独演奏各引擎时为 **8**（ANALOG、DIGITAL、PHASE、LOFI、SAMPLE、TRIO、WHEEL、NOISE）、**6**（FM6）、**4**（VOICE）、**3**（GRAIN、PHYS 的 SYMP 模型 2）。MONO / LEGATO 一次弹一个音，鼓为 6 复音 |
| 鼓组 | 37 套（5 套采样、32 套合成，每套 16 种鼓声），已匹配电平，另有自制鼓组 USR1–USR4 和 USR3+4（约 15 秒） |
| 音序器 | 每轨 64 步，长度与步进时值各自独立（1/32 至两小节）。和弦各音、鼓轨各鼓声可独立设电平和步内连击。支持延音线、滑音、逐步参数锁（每轨 24 个）、时机微调（±½ 步，精度 1/64 步）和加花条件。摇摆度 0（平直）至 100（MPC 75%）。共用一个采样级精度的时钟（无漂移） |
| 录音 | 实时录音，按听到的时机量化（有延迟补偿），可叠录。可自由录制（速度跟着你走）或按设定速度录制。可从第一个音开始或先预数一小节。长度 1、2 或 4 小节 |
| 演奏 | 功能层包括即时效果、擦除、音符重复、步进输入、调性 / 和弦、静音 / 独奏 / 加花 / 拍速、歌曲段落及最多 8 项的快速串联 |
| 效果 | 27 种即时效果。主输出有 DUST、DUCK、DJ 滤波器、限幅器。每轨有过载、切片器，可发送至立体声合唱、速度同步延迟（也有附点八分和附点十六分音符）及立体声混响 |
| 存储 | 自动保存、撤销 / 重做、一首含 4 个段落的歌（更多可存为备份文件）、32 个用户预设、27 个 FM6 音色程序、歌曲容量为 4 个段落 × 16 步 × 1–64 小节、完整备份 / 还原（编辑器） |
| 音频 | 44.1 kHz，定点 DSP。USB 音频输入（主输出，44.1 或 48 kHz，16 位立体声，符合 USB 音频类规范） |
| MIDI | 标准 USB MIDI 输入 / 输出（琴键，或连同音序器一起）。TRS MIDI IN（3.5 mm）。MIDI 时钟输入（USB 或 TRS），也可只接收时钟（IN = CLOCK） |
| 灯光 | 按钮背光（3 档）、C 键 / 白键、弹奏的音符 |
| 更新 | 在浏览器中通过 USB 更新（验证 SHA-256 和 CRC）、USB 救援、恢复官方固件（M-UPGRADE，V16） |

## 文档

- [GUIDE.md](GUIDE.md) — **完整指南**，详解每个按钮、组合操作、功能层、页面、引擎和编辑器页面，附单页速查表
- [SLOOP.md](SLOOP.md) — 使用手册（所有页面、功能层、音色和鼓组）及各版本历史
- [DEMARRAGE-RAPIDE-FR.md](DEMARRAGE-RAPIDE-FR.md) — 法语快速入门指南的中文译本
- [BUILDING.md](BUILDING.md) — 构建、构建选项和测试
- [web/EDITOR_PROTOCOL.md](web/EDITOR_PROTOCOL.md) — 编辑器的 SysEx 协议
- [LICENSING.md](LICENSING.md) — 代码和素材的许可

## 构建与测试

见 [BUILDING.md](BUILDING.md)。简而言之，需要杰理工具链和 AC79 SDK 的三个文件，再运行 `./build.sh`（Linux / macOS）或 `INSTALL-SLOOP.bat`（装有 WSL 的 Windows），即可构建固件，并在 `http://localhost:8766` 提供安装器和编辑器。

`tests/run_tests.sh` 无需硬件即可运行主机测试套件，涵盖音频渲染与基准哈希的比对、CPU 预算、音序器时序（无漂移、摇摆、步内连击、滚奏、REC 模式和预数、MIDI 时钟）、界面页面与功能层、旋钮、闪存存储、更新加载器、MIDI 与 USB 音频，以及网页（编辑器、备份、CHOP、安装器）。

## 参与贡献

- **缺陷和想法**请[提交问题](https://github.com/isod89/sloop-fm1/issues)，写明你的操作、预期结果、实际情况和 HOME 菜单 → ABOUT 中的版本。
- 欢迎提交 **Pull Request**。请沿用改动处周围代码的风格，尽可能增加主机测试，并确保 `tests/run_tests.sh` 通过。发行说明和手册会为贡献者署名。
- 提交贡献即表示你同意自己的代码与 SLOOP 其余代码一样按 GPL-3.0 发布。

## 贡献者与致谢

- **Leo Kuroshita**（@kurogedelic）/ **Hügelton Instruments** 的 **[Felucca](https://github.com/hugelton/Felucca)** 提供了引擎、音序器、编辑器和安装器。2.3 引入 USB 音频输入、MIDI 时钟、旋钮读取和多项修复。2.4 引入 FM6 引擎和 DX7 音色程序编辑器（Felucca 1.0 / 1.0.1）。2.6 引入 INSERT 效果、LFO 2（SYNC / TRIG / POL）、ENV SYNC、ANALOG 滤波器类型、音符 LEN 和逐步力度、MIDI LEARN、现场鼓声静音、琶音器锁定修复（#191）、1/4D 延迟及 REV / ECHO THROW（Felucca 1.4 / 1.4.1 / 1.5 / 1.5.1）。2.7 引入琶音模式 REPEAT、DNUP、UP+8、CONV、DIVG、PINKY、THUMB、WALK 和 CHORD，以及按实际按键顺序演奏的 ORD（Felucca 1.4 / 1.5.1）。谢谢！
- **最早提出这些功能需求的 Felucca 社区成员**（见 Felucca 讨论区及问题区）包括 **Wulgaren**（可调干湿比的插入效果 #78、琶音器问题报告 #191）、**etyrnal**（低保真位深效果 #177、以音符时值表示包络 #175）、**benjaminguerrer**（LFO 同步 #154）、**gospodindilly-ops**（ANALOG 滤波器类型 #104）、**Armstrong1980**（#178）和 **oMauNaProducer**（#173）（音符长度、逐步力度）、**lostfictions** 和 **planist79**（MIDI LEARN #170）。
- **@renebohne** — 演奏时亮起对应琴键的功能（Pull Request #11），以及 2.6 中的 MIDI 程序切换（Felucca Pull Request #179）。
- **ChanceTheMaker** 和 **keremimo** — 修复 TRS MIDI 输入（Felucca Salt），并参与 MIDI 时钟开发。
- **andrerezemini**（[sloop-lab](https://github.com/andrerezemini/sloop-lab)）— 2.7 中把声音处理移到 FM-1 第二个核心，腾出 38 KB RAM（Pull Request #111）。基础来自 **Charles Vestal**（[X0X](https://github.com/charlesvestal/fm1-x0x)）和 **keremimo**（[Melodee](https://github.com/keremimo/melodee)）的双核启动工作。
- **juanjiant-bit**（[JIANT FM](https://github.com/juanjiant-bit/JIANT)）— 2.7 的渐进式旋钮加速（KNOB ACCEL）和 LEVEL / PAN 平滑过渡源自 JIANT。
- **renebohne** — 2.7 参考他的 Pull Request #71（Felucca 1.1.5 的标准 CC 映射），让 MIDI CC 74 扫动各引擎自己的截止频率或亮度。
- **@ordenador**（Mario Faúndez Vidal）— 网页编辑器本地音频预听。在浏览器中运行固件自带的引擎和音序器（WebAssembly），配有可演奏的钢琴键盘 / 打击垫及内嵌音序编辑功能（Pull Request #120）。
- **每一位安装 SLOOP、用它创作音乐、留言、报告缺陷或提出功能需求的人** — 每次更新的大部分内容都来自你们的留言。2.4 的参数锁、DX7 音色程序、附点延迟和更长的步进时值，2.6 的逐轨 MIDI 通道、延音和弯音、用 MIDI 键盘步进输入、TEXTURE、爆音修复、网页编辑器两轨同值时的缺陷修复，以及 MIDI 学习备份，都有你们的提议、测试和反馈。
- 采样来自 Versilian Studios VSCO-2 CE 与 VCSL、Sonic Pi（均为 CC0）。字体为 Terminus 和 Terminus Bold（SIL OFL 1.1）。图标为 Fukiai（MIT，Hügelton Instruments）。PHASE 引擎参考 CrispyZebra（GPL），VOICE 参考 klattsch（MIT），FM6 使用 Dexed 中由 Google Inc. 和 Pascal Gauthier 开发的 msfa（Apache-2.0）。
- 界面设计参考了 teenage engineering 的 pocket operators 与 EP-133、Elektron 的步进输入和 Akai 的 MPC（摇摆、音符重复、擦除）。

## 许可协议

代码采用 GPL-3.0-only（见 [LICENSE](../LICENSE)，素材许可见 [LICENSING.md](LICENSING.md)）。不提供任何担保。M-VAVE 和 FM-1 是各自所有者的商标。SLOOP 与 M-VAVE、teenage engineering、Elektron 或 Akai 均无隶属关系。鼓组名称描述的是风格，不指代产品。
