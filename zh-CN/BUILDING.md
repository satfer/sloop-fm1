# 构建 SLOOP

构建会在 `build/` 中生成三个文件。

| 文件 | 用途 |
| --- | --- |
| `felucca.bin` | 固件应用程序 |
| `loader/ota.bin` | 更新加载器 |
| `felucca.fwsc` | 可安装的软件包（应用程序 + 加载器） |

## Windows（WSL）

`INSTALL-SLOOP.bat` 在 WSL 发行版中构建，然后打开安装器，
地址为 `http://localhost:8766/webapp/installer/`。需要在 Windows 上安装带 Pillow 的 Python 3，在 WSL
发行版中装好杰理工具链，并将三个 SDK 文件（见下文）放在 `build/deps/ac79` 中。
如果你的配置不同，请设置 `SLOOP_WSL_DISTRO`（默认 `Ubuntu`）和 `SLOOP_TOOLCHAIN`（Linux 路径，默认
`/root/.jieli/toolchain`）。

## 准备工作（macOS）

- 安装 Python 3 和 Pillow，使用 `pip3 install Pillow`。
- Docker Desktop。杰理工具链只支持 Linux x86-64，构建时各工具都在
  `linux/amd64` 的 `debian:bookworm-slim` 容器里运行（Apple 芯片上使用 Rosetta）。请把源码
  树放在 Docker 可以共享的文件夹里，例如 `/Users` 下。
- 杰理 Linux 工具链（适用于 pi32v2 的 clang 4.0.1，来自杰理的软件包服务器）。

  ```
  tools/get_toolchain.sh            # 安装到 ~/.jieli/toolchain
  ```

- 杰理 AC79 SDK（Apache-2.0）。打包用到其中三个文件
  （`cpu/wl82/tools/uboot.boot`、`cfg_tool.bin`、`cfg/eq_cfg_hw.bin`），本源码树不含这些文件。

  ```
  git clone --depth 1 --branch AC79NN_SDK_V1.2.1_2023-12-13 \
      https://gitee.com/Jieli-Tech/fw-AC79_AIoT_SDK.git ~/fw-AC79_AIoT_SDK
  ```

- Node.js（可选，用于网页测试）。

在 Linux x86-64 上可以原生运行工具链，无需 Docker。

## 构建

```
./build.sh
```

可用 `JIELI_TOOLCHAIN` 和 `AC79_SDK` 覆盖默认位置
（`~/.jieli/toolchain`、`~/fw-AC79_AIoT_SDK`）。

`./build.sh --release 0.9-beta` 构建发行版，软件包标识变为
`FM-1_909`，版本字符串变为 `0.9-BETA`，生成的软件包是 `build/felucca-0.9-beta.fwsc`。

构建选项（环境变量，取 `0` 或 `1`，默认值见 `firmware/src/felucca.c`）。

| 标志 | 默认值 | |
| --- | --- | --- |
| `FELUCCA_FLASH` | 1 | 将设置、预设和工程保存在闪存中 |
| `FELUCCA_OTA` | 1 | 更新入口（需要 `FELUCCA_FLASH`） |
| `FELUCCA_CDC` | 1 | USB 串口控制台 |
| `FELUCCA_UAC` | 1 | USB 音频输入，提供 44.1 kHz 立体声主输出（沿用 Felucca 1.0 的做法） |
| `FELUCCA_UART` | 1 | TRS MIDI IN（3.5 mm 插孔） |

## 采样

SAMPLE 引擎使用的 CC0 乐器采样在 `assets/samples-cc0/` 中
（来自 Versilian Studios，见该目录中的 `ATTRIBUTION.txt`）。运行 `tools/fetch_cc0.py` 可以从源仓库
重新下载。没有该文件夹时仍可构建，
但 SAMPLE 引擎中只有程序生成的鼓组。

## 测试

```
tests/run_tests.sh
```

运行主机测试（闪存存储、用户预设、MIDI 解析器、更新入口、更新
加载器、DSP 渲染、四轨混音、工程格式、SLICER、回归套件、
命令行安装器）。装有 Node.js 时还会运行网页测试。请在 `./build.sh` 之后运行
（测试会用到 `build/`，且需要按构建时的方式设置 `AC79_SDK`）。

回归套件（`tests/regress.c`）逐一渲染所有引擎和预设，把每次渲染的
哈希与 `tests/golden.txt` 对比，还会检查电平、声部和 CPU
开销（`tests/cpu_baseline.txt`、`tests/target_budget.txt`）。主机 CPU 开销以
空闲状态加鼓轨的混音为基准，macOS 上由内核计数，Linux 上若装有 valgrind 则用 callgrind
计数（精确，多花约 45 秒）。两者都不可用时改为计时，只能粗略检查。
有意改变声音后，用 `GOLDEN_UPDATE=1 sh tests/run_tests.sh` 重写
哈希。用 `BUDGET_UPDATE=1` 同样可以更新开销文件。

## 浏览器音频预听

浏览器预听使用固件的 DSP 和音序器，用户采样存放在 RAM 中。
需要 Python 3、主机 C 编译器、用于测试的 Node.js，以及 Emscripten（macOS 上用 `brew install emscripten`）。
无需杰理工具链、AC79 SDK、Docker 或 FM-1。

```sh
python3 tools/build_preview.py
tests/run_preview_tests.sh
```

构建生成 `build/preview/sloop-preview.wasm`。测试将全部十二种引擎的输出逐采样点
与同一适配器编译成的主机版本比对，并验证音序播放、实时混音调整、停止和用户采样。
存在 WASM 构建产物时，`web/make_site.py` 会把预听功能纳入网站，并为网站应用缓存它。

```sh
# 使用从 isod89/sloop-fm1 下载的发行包，或自己构建的固件。
python3 web/make_site.py build/releases/sloop-2.6.fwsc 2.6 build/site
python3 -m http.server 8766 --bind 127.0.0.1 --directory build/site
```

打开 `http://localhost:8766/webapp/editor/?mock=1`，按 **Connect** 再按 **Play loop** 就能听到四条轨。
**Show preview** 展开钢琴键盘 / 打击垫、音量和可编辑的音序。**Hide preview** 将其收起，
播放继续。用钢琴键或标出的电脑按键可试听选中轨。
音频控件仅在模拟模式下可用。连接实体设备的编辑器继续使用 Web MIDI。
下载的独立 HTML 编辑器不含 WASM 资源。

## 安装

在 Windows 上，`INSTALL-SLOOP.bat` 会构建并打开网页安装器（Chrome 或 Edge）。各发行版的
`.fwsc` 文件可在 GitHub 发行页找到。

从命令行安装（需先运行 `pip3 install mido python-rtmidi`）。

```
python3 tools/fm1_install.py build/felucca.fwsc
python3 tools/fm1_install.py --info          # 所连接 FM-1 的标识
```

也可以用网页安装器安装自己构建的固件。先在本地生成网站副本，再通过 `localhost` 打开
（Web MIDI 需要安全上下文）。

```
python3 web/make_site.py build/felucca.fwsc dev /tmp/felucca-site
cd /tmp/felucca-site && python3 -m http.server 8000
# 打开 http://localhost:8000/webapp/installer/
```

安装固件的风险由你自行承担。如果安装失败，FM-1 无法
启动，需要用 [FM-1-transporter](https://github.com/kurogedelic/FM-1-transporter) 恢复。
