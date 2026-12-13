# 让 SLOOP 双核运行：sloop-lab 的 `dualcore` 分支

这是在 isod89 的 [SLOOP](https://github.com/isod89/sloop-fm1) 上做了少量改动的分支，让 M-VAVE FM-1 的第二个
处理器核心也能参与音频渲染。SLOOP 的其他部分完全不变。这项工作由一小组
补丁组成，便于每次 SLOOP 发布后重新应用，也供上游采纳。

第二个核心的启动流程来自 Charles Vestal 的 [X0X](https://github.com/charlesvestal/fm1-x0x)，
以 Kerem Kilic 的 [Melodee](https://github.com/keremimo/melodee) 的发现为基础。X0X 从 1.0（2026 年 10 月 10 日）起就让鼓机
在核心 1 上运行。本分支将其硬件抽象层（HAL）引入 SLOOP，并在后续
补丁中把 SLOOP 的 `mix_block` 拆成分布在两个核心上渲染的单元，结果逐位一致。

## 进展

**2026 年 10 月 11 日 13:30，基于 2.6 的构建已在 FM-1 上运行，确认 RAM 区下方确有 SRAM。** 通过本地安装器直接覆盖官方 2.6，
首次启动 `ram` 分支的构建（本分支的补丁 1–5b 加四项内存优化）。
ABOUT 显示 2 CORES。启动 87 秒后，空闲时控制台显示 `lowram 1`（RAM 区下方
29 KB 中的每个字都能写入并读回测试模式，核心 1 的栈也放在这里，
自检和任务均运行成功）、`cpu1 3`、`cpu1_trace 0xC1000002`、`cpu1_timeouts 0`、`cpu1_stack_free 2404`（共 2,816）、
`stack_free 22956`（共 24,320）、`sstack_free 7080`（共 7,936）、`sp 0x01C79E38`、`audio_max_us 1273`、`cpu_pct 9`、
`flash 1`。由此可知主循环使用 24 KB 主栈（提示符处深度为 456 B，迄今最深 1,364 B），
中断使用 8 KB 监控栈（迄今最深 856 B），Felucca 栈保护代码注释里的疑问有了答案。还需采集
高负载使用后（编辑器、SPECTROGRAM、载入工程、三条 PHYS SYMP 轨）的数据，
据此决定栈的大小。

**2026 年 10 月 11 日下午，分核渲染不再占用额外的 RAM 区空间（补丁 5）。** 合并 2.6 后，
96 KiB RAM 区（`.data` + `.bss`）只剩 1,780 B。由于内存池已满，SLOOP 已把混响延迟线（17.4 KB）和 2.6 的 INSERT
状态挪到了这里，而这组补丁又增加了 3.8 KB。分析 ELF 后发现 RAM 区下方有 29.5 KB SRAM
（0x01C00BD0..0x01C07F00），Felucca 的内存布局将它留给了从 RAM 运行的调试版本，SLOOP 没有这种版本。补丁 5
将它设为 `.lowram` 段，和 `.pool` 一样在启动时验证并清零，用来存放混响延迟线、核心 1 的两个
栈和分核渲染的临时工作区（第二组累加器、鼓缓冲区、分轨缓冲区、预设淡变
工作区）。RAM 区占用量从 96,524 降至 **73,756 B**（剩 24.5 KB），其余不变。由于只改变存放位置，
音频必然一致。启动时如果该区每个字都能写入并读回测试模式，
控制台就显示 `lowram = 1`。补丁 5b 在核心 0 的两个栈（24 KB 和 8 KB，以前从未测量）中填入标记，并报告使用
深度（`stack_free`、`sstack_free`）。将根据真机数据决定能否进一步扩大内存池。**尚未在
FM-1 上运行**。此构建首次启动时必须看到 `lowram = 1`、2 CORES，并且听得到混响。

**2026 年 10 月 11 日，这组补丁已移植到 SLOOP 2.6。** 上游 2.6（27 种即时效果、各轨 INSERT、LFO 2、ENV
SYNC、TEXTURE、逐轨 MIDI 通道、MIDI LEARN、前瞻限幅器、Terminus Bold）发布次日就合并到了 `dualcore`。
四个文件出现冲突（`fx.c`、`panel.c`、`ui_menu.c`、界面测试）。重新检查渲染过程中
各轨共用的状态，发现 2.6 新增了两项（只为“当前渲染的轨道”保存一份的 ENV SYNC
步长，以及 `mix_part` 中的预设淡变工作区），已分别改成每轨一份和每核一份。2ND CORE 在设置中的
位号从 21 移到 26（2.6 把 21..25 用于 MIDI IN = CH n），菜单中的 SYSTEM 现在有四行
（2ND CORE、HARDWARE CALIBRATION、MIDI LEARN CLEAR、ABOUT）。2.6 的 184 个基准渲染和分核测试（加入
针对 2.6 功能的新场景）在核心的主机模拟实现的所有模式下都给出相同哈希，ThreadSanitizer 也未发现
数据竞争。基于 2.6 的构建**尚未在 FM-1 上运行**。下列数字来自基于 2.5 的
构建。

**2026 年 10 月 10 日晚，已在 FM-1 上运行。** 首台安装此构建（补丁 1 至 4，提交 `1d31ce3`）的设备
启动后 ABOUT 显示 **2 CORES**。核心 1 上电即启动，通过自检，从第一个音频块开始
就已分核渲染（最后一条合成器轨和鼓轨交给核心 1）。当晚首次测量，
使用机主的一段乐句（未记录引擎），结果为 **2ND CORE 关闭时 CPU 31%，开启时 23%**（GLO > SYSTEM
的 INFO 栏，表示核心 0 占用半个缓冲周期的比例），声音不变。下一步要采集控制台数据（核心 1 负载、核心 0 等待时间、
超时次数、核心 1 的栈）并测试最坏情况下的乐句（见下文“真机能提供哪些信息”）。

| 乐句 | 2ND CORE 关闭 | 开启 | 核心 0 释放的负载 |
|---|---|---|---|
| 机主的第一段乐句，2026 年 10 月 10 日（未记录引擎） | 31 % | 23 % | 原负载的 26 % |

| 补丁 | 内容 | 状态 |
|---|---|---|
| 1 | 从 X0X 引入 `hal/fm1_cpu1.{h,S}`，加入 `fm1_guard_pc_open`、`fm1_guard_top_locked`，重启前和进入加载器前让第二个核心停机（`fm1_sys.h`） | 已完成，构建通过 |
| 2 | 在链接脚本和 `tools/build.py` 中加入 `.c1_text`。启动时将循环复制到 RAM，启动核心（`main.c`、`cpu1.c`）并执行自检任务。ABOUT 显示“2 CORES”或“1 CORE”。控制台增加 `cpu1`、`cpu1_trace`。设置 `FELUCCA_CPU1=0` 可按旧方式构建 | 已完成，构建通过，**可在 FM-1 上运行**（2026 年 10 月 10 日首次启动，ABOUT 显示 2 CORES，待测量） |
| 2b | **核心 1 的主机模拟实现**（`firmware/src/cpu1.h` 接口为 `cpu1_run` / `cpu1_wait` / `cpu1_on`，实现见 `tests/cpu1_host.c`）。`CORES=1` 在等待处就地执行任务，`CORES=2` 在 POSIX 线程执行，`CHAOS=N` 引入随机延迟，`CPU1_TIMEOUT_AT=K` 丢弃一个任务并让该核停机。由 `tests/run_tests.sh` 在所有模式下及 ThreadSanitizer 下运行 `tests/cpu1_test.c` | 已完成 |
| 3 | **分核渲染**（`fx.c`）。三个合成器轨和鼓轨作为渲染单元（`mix_part`、`mix_drums`、`mix_units`），分别累加到所属核心的累加器组（干声混音和三路发送）。本核开始渲染前用 `cpu1_run` 交出核心 1 的任务，在 `cpu1_wait` 后相加。超时 8 ms 则回退（停用核心 1，在本核将分配给它的单元渲染一次）。FM6 的算子总线改为每轨独立（引擎共用内存区内的 `fm6_part_t`，涉及 `fm6_core.c`、`eng_fm6.c`、`engines.c`）。`units_split` 会把以下情况留在核心 0 上处理：同时使用的两条 FORMANT 轨（共用一个呼吸噪声 xorshift 发生器），以及 LFO 在本块内回绕或在音符发声中换了 PHYS 模型的轨（调用 `rng()`，需保持随机数取用顺序）。用 `cpu1_units`（`cpu1.h`）指定分配方式，0 不拆分，掩码指定单元，-1 交给固件决定 | 已完成。主机模拟的所有模式及不拆分时，182 个基准哈希均不变（`tests/cpu1_modes.sh`）。`tests/mix_split_test.c`（三条 FORMANT、FM6 或 PHYS 轨，采样保持型 LFO，静音，鼓轨经 SLICER 和 FILTER，节拍器）在每种分配方式下输出都相同，ThreadSanitizer 未发现数据竞争。构建通过，**可在 FM-1 上运行**（2026 年 10 月 10 日首次启动，ABOUT 显示 2 CORES，待测量） |
| 4 | **开关与测量数据**。MENU > SYSTEM > **2ND CORE** ON / OFF（`ui_menu.c`，占 `panel.c` 设置字中的一位，重启保留，旧设置按 ON 读取。实时生效，从下一块起采用新设置，开关两种状态下声音相同）。在 `fx.c` 中用 TIMER4 测量核心 1 执行任务的时间和核心 0 等待它的时间，与 CPU 数字一样按每半个缓冲周期平滑（从音频中断调用 `cpu1_load_half`）。控制台显示 `cpu1_busy_pct`、`cpu1_wait_pct`，关闭时 ABOUT 显示 `C1 OFF`。INFO 页面保留原来的一列 CPU（核心 0 负载），没有多余的列，因此新数据放在控制台 | 已完成，构建通过，**可在 FM-1 上运行**（2026 年 10 月 10 日首次启动，ABOUT 显示 2 CORES，待测量） |
| 2.6 | 将整组补丁移植到 SLOOP 2.6（2026 年 10 月 11 日将上游 `main` 合并到 `dualcore`）。`mix_part` 封装 2.6 的预设淡变，工作区每核一份。鼓轨 INSERT 放在 `mix_drums` 内。两组累加器相加后才向 TEXTURE 和 FREEZE 送入信号，THROW 的平滑过渡在分派前处理。`units_split` 跟随 LFO 2 同步速度的增量以及淡变中的轨道实际渲染所用的值。ENV SYNC 步长每轨独立（`voice.c`）。2ND CORE 占设置的第 26 位，SYSTEM 菜单改为四行，`tests/mix_split_test.c` 增加 2.6 场景 | 已完成，构建通过（RAM 98,304 B 中占 96,524 B），所有模式哈希一致，无数据竞争。**尚未在 FM-1 上运行** |
| 5 | **RAM 区下方的 SRAM**。在 `app.ld` 中加入 `.lowram`（RAMTEXT 扩展至 0x01C07F00，紧上方为 `crt0.S` 的启动状态字）。启动时验证并清零（`main.c lowram_test`，控制台 `lowram`）。存放 `rev_line`、`acc`、`drum_buf`、`part_buf`、`mix_part` 的 `pnew`（在 `fx.c` 中分别标记段）及核心 1 的栈（`fm1_cpu1.S` 的 `.bss.c1stack`，按名称放置，未改动 X0X 文件）。`tools/build.py` 报告使用量 | 已完成，构建通过（RAM 98,304 B 中占 73,756 B，`.lowram` 29,488 B 中占 22,772 B，内存池不变，镜像 576,564 B），`FELUCCA_CPU1=0` 也能构建。主机测试套件不变。**尚未在 FM-1 上运行** |
| 5b | **测量栈使用量**。启动时在核心 0 主栈和监控栈当前指针以下填入标记（`main.c stack_paint`）。控制台的 `stack_free` / `sstack_free` / `sp` 显示两个栈各自的使用深度，以及主循环和中断各用哪个栈（Felucca 的栈保护代码此前未能确定） | 已完成，构建通过，数据由真机提供 |
| 6 | 真机运行 2.6 构建（见下方清单），然后在 2ND CORE 开启和关闭时分别测试性能乐句（轻负载、典型、最坏情况，三条 PHYS SYMP / FM6 / GRAIN 轨弹四音和弦，鼓全开，加延迟和混响），将结果记在本文件中 | 下一步 |
| 7 | 根据实测开销用贪心算法逐块分配任务 | |

以后另做一组独立于双核系列的补丁，让混响和延迟设置随歌曲段落变化（参考 shifl 的
歌曲片段）。

## SLOOP 2.8.3：一台第二核心读错数据的设备

一份关于 SLOOP 2.8.1 的报告（2 CORES，通过 USB 备份，这是 FM-1 的 USB 负载最高的情形）指出，核心 1 读错了任务的
函数地址（本应是 `cpu1_units_job`，却读成 03380D04），调用后发生故障。随后崩溃画面在核心 1 上运行，
而 `fm1_reboot` 的第一步就是让核心 1 停机，结果它停掉了自己，红屏一直持续到断电重开。有些 FM-1 在
两核都忙时，核心 1 读取数据字会出错（fm1-x0x 议题 10 和 21）。

2.8.3 引入了 X0X 对 `hal/fm1_cpu1.h` 的可靠性改进（提交 20353c9、33ed62b、ed35a45）。

- **每个任务附校验字**（`fn ^ arg ^ job * 0x9E3779B1`，先于任务写入）。核心 1 只在校验字
  匹配时执行任务，并在寄存器中记录已完成的任务。错误任务会被计数（`mb.bad`）并拒绝执行。
  第一次出错时核心 0 就让核心 1 停机，该块改由核心 0 渲染，SLOOP 继续单核运行。
- **邮箱独占缓存行**。每个核心只写自己那条 64 字节的缓存行。
- **核心 1 发生故障**时写入崩溃记录（以 EMU = 000000C1 标记）后就停下。核心 0 的
  `fm1_cpu1_wait` 在 8 ms 后超时，让核心 1 停机，继续单核运行。
- **保持单核直到断电**（标志位在 `.noinit.c1bar`，排在其他 `.noinit` 对象后，见 `app.ld`）。当系统
  放弃核心 1，或核心 1 运行期间核心 0 崩溃时置位。此时 ABOUT 显示 1 CORE。
- **启动时先让核心 1 停机**（`fm1_cstart`），然后才清除它可能还在读取的 RAM。
- **核心 1 独立的栈界限**设在它自己的 EMU 寄存器组里，做法与 Melodee 相同。
- **控制台**新增 `cpu1_gave_up`（1 任务错误，2 超时，3 禁用）、`cpu1_bad`、`cpu1_bad_fn`。崩溃画面的 C1
  行增加 BAD n。

如果某台设备反复出现这种情况，请设 HOME 菜单 > SYSTEM > 2ND CORE = OFF，然后关机再开机。

## 先在 Mac 上测试

渲染代码只通过 `cpu1.h` 的三个调用与核心 1 交互，主机测试为它们提供了自己的
实现（`tests/cpu1_host.c`），因此同一份代码在 Mac 上就能模拟设备可能出现的各种
行为。`CORES=1`（就地执行，任务推迟到等待处）、`CORES=2`（真实线程）、`CORES=2 CHAOS=7`（运行
缓慢且不稳定的线程）、`CPU1_TIMEOUT_AT=K`（丢失一个任务，触发回退和停核）、`CPU1_UNITS=mask`（强制
分配，0 不拆分，15 分派所有可交出的单元），以及在 ThreadSanitizer 下运行的 `CORES=2`。`tests/cpu1_modes.sh`
（由 `tests/run_tests.sh` 调用）在上述所有模式下运行基准渲染和 `tests/mix_split_test.c`。如果一次渲染
在所有模式下的哈希都相同，那么就主机能检测到的范围而言，结果逐位一致且没有数据竞争。此后真机
只需回答时序方面的问题。

现在每个音频块的处理流程如下（`fx.c mix_block`）。在核心 0 上处理音序器事件和 DUCK，然后为
本块分配任务（`units_split`），将核心 1 的单元交给它（`acc[1]`，独立的 `part_buf`），同时把核心 0 的单元渲染到
`acc[0]`。随后等待（若超时则让核心 1 停机，在本核渲染其单元），执行 `acc[0] += acc[1]`，最后
像以前一样串行处理总线、DUST、PUNCH、DJ 滤波器和主输出。核心 1 工作时只有渲染在运行，
因为音频中断抢占了主循环，TIMER5 只负责扫描面板并向
USB 音频供数。

## 真机能提供哪些信息

此构建首次启动时，若核心 1 启动并通过自检，ABOUT（按住 HOME，选 SYSTEM、ABOUT）显示 **2 CORES**，
否则显示 **1 CORE**。串口控制台（在 MENU > AUDIO 中设 USB SERIAL ON，重启，再用任意
串口终端连接 USB 端口，例如 `screen /dev/tty.usbmodem* 115200`，输入 `status`）会打印 `lowram`（1 表示 RAM 区
下方的 SRAM 启动时能逐字写入并读回测试模式，2 表示未通过，此构建绝对不可
使用）、`stack_free` 和 `sstack_free`（核心 0 的主栈和监控栈自启动以来从未用到的字节数。
`app.ld` 中的 24 KB 和 8 KB 以前从未测量过，`sp` 表明主循环使用哪个栈）、`cpu1`（0 未编入，
1 未在 20 ms 内报到，2 回应错误或过晚，3 运行中）、`cpu1_trace`（0xC1000001 表示已到达
入口，0xC1000002 表示已进入循环）、`cpu1_timeouts`（核心 1 未在 8 ms 内完成的块数，第一次
超时后就让它停机，SLOOP 改为单核运行）、`cpu1_units`（用 `cpu1 units MASK|auto` 实时设置）、`cpu1_busy_pct`
和 `cpu1_wait_pct`（半个缓冲周期内，核心 1 用于渲染的时间占比、核心 0 用于等待它的时间占比），以及
`cpu1_stack_free`（核心 1 的 2,816 B 栈中渲染从未用到的字节数，即使播放负载最重的乐句，
也必须远大于 0）。在 2 CORES 下，最后一条合成器轨和鼓轨在核心 1 上渲染，音频与
SLOOP 2.6 逐位一致。播放时可用 MENU > SYSTEM > 2ND CORE 关闭或开启分核渲染。开启后，`cpu_pct`（见控制台或
SYSTEM 页的 INFO）应有所下降，降幅大致相当于鼓轨和一条合成器轨的占用量。

## 在 FM-1 上安装本分支的构建

软件包保留 SLOOP 的开发版标识（FM-1_900）。Felucca 的更新流程允许安装
标识与当前版本相同的软件包，所以可以覆盖官方 2.6 安装，也可以用官方 2.6
覆盖装回去。工程、预设、采样和设置均会保留（2.6 本身有一条说明，使用
2.6 保存的工程无法在 2.5 中打开）。若设备之前运行本分支基于 2.5 的构建，且 2ND CORE 设为 OFF，该位现在
会被读作 GLO > MIDI 2 > IN = CH 1，请把 IN 改回 NOTES 一次。从浏览器安装可用以下命令。

```sh
python3 web/make_site.py build/felucca.fwsc dev ../sloop-site
cd ../sloop-site && python3 -m http.server 8000
# Chrome 或 Edge 打开 http://localhost:8000/webapp/installer/  （Web MIDI 需要 localhost 或 https）
```

也可以运行 `python3 tools/fm1_install.py build/felucca.fwsc`（需要 mido 和 python-rtmidi）。救援方法与 SLOOP 相同，
按住 OCT- 开机，然后重新安装。

## 构建

按照 SLOOP 的 `BUILDING.md` 操作。在 macOS 上启动 Docker 后运行 `sh build.sh`。此构建与 2.6 的内存占用对比
（上游 2.6 的 RAM 占用 92,696 B，镜像 573,052 B）如下。RAM `.data+.bss` 在 98,304 B 中占 **73,756 B**（余 24,548 B，混响
延迟线、核心 1 的两个栈和分核渲染工作区移入 `.lowram`，占 RAM 区下方 29,488 B 中的 22,772 B，
`tools/build.py` 会打印两区的用量），内存池不变（FM6 总线能放入引擎共用内存区），镜像 576,564 B（增加 3,512 B，
来自分核渲染、启动自检和栈统计），`.c1_text` 为 60 B。（补丁 5 之前 RAM 区占用 96,524 B，
2.5 上则为 88,472 B，镜像 567,296 B。）补丁 5 的依据及后续 RAM 优化方案（临时工作区联合体、存储
缓冲区、原位读取用户库）由项目所有者分析得出，数据见提交说明。

## 许可与致谢

与 SLOOP、Felucca 和 X0X 一样，采用 GPL-3.0-only。`hal/fm1_cpu1.h` 和 `hal/fm1_cpu1.S` 出自 Charles Vestal
（X0X），引入时只增加了一则声明。保护机制和系统方面的新增内容沿用 X0X 的做法。本分支
其余部分 Copyright (C) 2026 Andre Rezemini。SLOOP 的作者是 isod89，Felucca 的作者是 Leo Kuroshita（Hügelton
Instruments）。见 `LICENSING.md`。
