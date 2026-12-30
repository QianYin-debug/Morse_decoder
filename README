# deepcw-engine · 摩斯电码音频批量解码

基于 [DeepCW](https://github.com/e04/web-deep-cw-decoder) ONNX 模型的本地摩斯电码解码工具包：一个 CTC 声学模型、两份可运行的解码示例（Python / Node.js），以及一个 Windows 下的批量解码批处理脚本。

**推理阶段无需联网、无需任何在线服务，全部在本机 CPU 完成。** 把一段摩斯电码音频放进目录，双击批处理，即可得到与音频同名的 `.txt` 转写结果。

---

## 目录结构

```
deepcw-engine-main/
├─ model.onnx                  # 主模型（全频带，日常使用推荐）
├─ model.onnx.json             # 主模型元数据
├─ model_narrow.onnx           # 窄带模型（787.5–812.5 Hz，多通道解码用，更快）
├─ model_narrow.onnx.json
├─ 批量解码摩斯电码.bat        # Windows 批量解码脚本
├─ examples/
│  ├─ python/
│  │  ├─ decode_morse.py       # Python 解码器（bat 实际调用的就是它）
│  │  └─ requirements.txt
│  └─ nodejs/
│     ├─ decode_morse.mjs      # Node.js 解码器，输出与 Python 版一致
│     ├─ package.json
│     └─ package-lock.json
├─ README.md                   # 上游英文说明
├─ LICENSE                     # MIT
└─ .gitignore
```

---

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 操作系统 | Windows（.bat 脚本）；Python / Node 示例跨平台 |
| Python | 3.9+，需 `numpy>=1.24`、`onnxruntime>=1.17` |
| Node.js（可选） | 18+，需 `onnxruntime-node`（`npm install`） |
| ffmpeg（可选） | 用于把非 WAV 音频转成所需格式 |
| 音频 | **3200 Hz、单声道、16-bit PCM WAV** |

安装 Python 依赖：

```sh
pip install -r examples/python/requirements.txt
```

脚本会先检查 `python` 是否在 PATH 中；若没有，自动回退到 Windows Python Launcher `py -3`。两者都找不到时给出明确报错并暂停窗口。

---

## 开箱前必做的两步

> 解压后**直接双击 bat 会报错**，这不是程序坏了，而是包内布局与脚本的预期不一致。

**第 1 步：把解码器放到 bat 旁边**

bat 会检查同目录下是否存在 `decode_morse.py`、`model.onnx`、`model.onnx.json`，缺一个就打印 `[ERROR] Missing file: ...` 并退出。而包里 `decode_morse.py` 位于 `examples/python/`，所以要复制一份到根目录：

```bat
copy examples\python\decode_morse.py .
```

**第 2 步：把扫描范围收敛到 WAV**

bat 顶部的配置区默认列了 10 种扩展名：

```bat
set "AUDIO_EXTS=wav mp3 m4a flac aac ogg wma aif aiff opus amr"
```

但 `decode_morse.py` 用的是 Python 标准库 `wave`，**只能读 PCM WAV**。实测把 mp3 / m4a / flac 放进去会报 `wave.Error: file does not start with RIFF id`，走 `[FAIL]` 分支，txt 里留下 traceback。建议改成：

```bat
set "AUDIO_EXTS=wav"
```

其他格式请先用 ffmpeg 转换（见下一节）。

---

## 快速开始

### 方式一：批量解码（Windows）

1. 完成上面两步；
2. 把待解码的 `.wav` 放到 bat 同目录；
3. 双击 `批量解码摩斯电码.bat`。

控制台会逐个打印：

```
[RUN ] sos.wav
[OK  ] sos.wav -> "sos.txt"
...
Done. 3 audio file(s) processed. TXT files are in this folder.
```

生成的 `文件名.txt` 结构：

- **第 1 行**：音频文件名（特意交给 Python 写入，保证与解码输出编码一致，中文文件名不会乱码）；
- **第 2 行起**：解码器的全部 stdout 与 stderr（`2>&1`），成功时最后一行即转写文本；失败时包含完整 traceback，便于排查。

单个文件失败**不会中断**后续处理；每个文件都有独立的 `[OK]` / `[FAIL]` 状态。

### 方式二：命令行单文件解码

```sh
python decode_morse.py --model model.onnx --metadata model.onnx.json --wav test.wav
```

参数：

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--model` | `../../model.onnx` | ONNX 模型路径 |
| `--metadata` | `../../model.onnx.json` | 模型元数据（必须与模型配套） |
| `--wav` | 必填 | PCM WAV 音频，长度不限 |

Node.js 版：

```sh
cd examples/nodejs
npm install
npm run decode -- --model ../../model.onnx --metadata ../../model.onnx.json --wav ../../test.wav
```

> 若安装时 `onnxruntime-node` 的下载脚本因网络不通失败，可用 `npm install --ignore-scripts`：包内自带的 CPU backend 仍可正常推理。

### 音频准备

推荐的显式、可复现预处理命令：

```sh
ffmpeg -i input.wav -ac 1 -ar 3200 -sample_fmt s16 target.wav
```

`3200` 来自 `model.onnx.json` 的 `sample_rate`，元数据变动时以该文件为准。其他采样率（实测 8 kHz、44.1 kHz）解码器会用线性插值自动重采样到 3200 Hz，无需手动转换。

批量转换可在音频目录执行（Windows 命令行示例）：

```bat
for %f in (*.mp3 *.m4a *.flac) do ffmpeg -loglevel error -i "%f" -ac 1 -ar 3200 -sample_fmt s16 "%~nf.wav"
```

---

## 两个模型怎么选

| | `model.onnx` | `model_narrow.onnx` |
| --- | --- | --- |
| 频带 | 400–1200 Hz（65 个频点） | 787.5–812.5 Hz（3 个频点） |
| 体积 | 约 15 MB | 约 1.2 MB |
| 定位 | 常规单通道报文 | 更快的窄带模型，多通道解码 |
| 单通道实测 | 全部测试样本正确 | 有一例 `HELLO WORLD` → `SELLO WORLD`（H 误判为 S） |

**单路音频、追求准确就用 `model.onnx`**；换用窄带模型时，`--model` 与 `--metadata` 必须同时替换成 `model_narrow.*`，元数据里的频点数与主模型不同，混用会在构造频谱时抛出 `Metadata expects ... bins` 错误。

字符表共 42 类：`A–Z`、`0–9`、`,` `.` `/` `?`、空格，以及 CTC blank。

---

## 实现要点

- `read_wav_mono` 支持 8/16/32-bit PCM，多声道自动降为单声道均值；
- `audio_to_spectrogram` 按元数据做汉宁窗 + rFFT，切片到指定频带，再用 `noise_q90_log1p` 归一化（以 90% 分位数估计噪底）；
- `PosteriorStitcher` 把长音频切成最长 12 秒的重叠窗口（左上下文 4 秒、渐变加权融合），逐段提交文本，因此**任意长度的音频都能处理**，不会一次性吃进内存；
- CTC greedy 解码，空白段达到阈值时插入词间空格；
- 全程 `CPUExecutionProvider`，无需 GPU。

---

## 已知限制与规避

| 现象 | 原因 | 建议 |
| --- | --- | --- |
| 单个 `E`、`T`、`EE` 等极短报文输出空行 | 流式提交机制要求至少 2 秒待处理区间 + freeze guard，孤立短字符不会被提交；前后补静音也无效 | 把若干字符连成一条报文再解码 |
| `sos.mp3`、`sos.m4a` 生成同一个 `sos.txt`，内容互相覆盖 | 输出名用 `%~dpn1.txt` 去掉扩展名 | 先转 WAV 并保证主名不重复；或改 bat 的输出名规则 |
| txt 里出现 `device_discovery.cc` 警告 | onnxruntime 探测 GPU 失败的无害 warning，被 `2>&1` 一并收进文件 | 忽略，不影响结果 |
| bat 报 `[ERROR] Missing file: decode_morse.py` | 见"开箱前必做的两步" | 复制文件到根目录 |
| 中文/带空格文件名 | 已用 `for /f "delims="` + `call :RUN` + 全路径加引号处理 | 可直接使用，无需改名 |

---

## 验证情况

在 Linux 沙盒（Python 3.12 / numpy 2.5.5 / onnxruntime 1.23.2；Node.js 24）用合成的 800 Hz 摩斯音频做了跑通测试，Windows `.bat` 本身未直接执行，其批处理逻辑用等价命令链复现：

- `SOS`、`HELLO WORLD`、`CQ CQ DE TEST` 逐字正确；
- 码速 10 / 15 / 20 / 25 / 30 WPM、载频 500 / 600 / 800 / 1000 / 1150 Hz、噪声 0.01 / 0.05 均正确；
- 8 kHz 与 44.1 kHz 输入重采样后正确；ffmpeg 预处理链正确；
- Python 与 Node.js 两份示例在全部样本上**输出逐例一致**；
- CPU 上 `SOS`（约 4 秒音频）解码约 0.4 秒；
- 批处理流程：中文带空格文件名正常，成功/失败分流准确，单文件出错不中断，均生成对应 txt。

---

## 许可

MIT，见 [LICENSE](LICENSE)。模型来自 [DeepCW](https://github.com/e04/web-deep-cw-decoder)，推理依赖 [ONNX Runtime](https://onnxruntime.ai/)。
