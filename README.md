# AICoverGen

# 🎧 Teletubbies Voice Conversion Project

本项目用于将输入语音转换为 **天线宝宝角色音色**（Tinky Winky / Dipsy / Laa-Laa / Po），基于已训练好的 RVC 语音模型，支持从视频中提取音频并进行语音转换。

## 📦 环境配置
```bash
git clone https://github.com/SociallyIneptWeeb/AICoverGen.git
cd AICoverGen
```
### 1️⃣ 创建 Conda 环境（Python 3.9）
```bash
conda create -n audio python=3.9
conda activate audio
```

### 2️⃣ 固定 pip 版本（避免 OmegaConf 兼容问题）
```bash
pip install "pip<24.1"
```

### 3️⃣ 安装 Python 依赖
```bash
pip install omegaconf==2.0.5
pip install -r requirements.txt
```

### 4️⃣安装 FFmpeg（用于音频 / 视频处理）
```bash
apt install ffmpeg
```

验证安装：
```bash
ffmpeg -version
```

## 推理配置

### 1️⃣ ⬇️下载基础模型
```bash
python src/download_models.py
```

### 2️⃣ 🔊 从 MP4 提取音频（推荐参数）
将视频转换为语音模型可用的 WAV 音频（16kHz / 单声道）：
```bash
ffmpeg -i xxxxx.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 xxxx.wav
```

### 3️⃣ 🧸 天线宝宝语音模型


| 角色                                       | 配音演员 |   模型下载链接| 
|--------------------------------------------|-------------| -------------|
| `Tinky Winky`                             | Simon Shelton |  https://huggingface.co/DATPret/TinkyWinky/resolve/main/TinkyWinky.zip |
| `Dipsy`                                  | John Simmit | https://huggingface.co/DATPret/DipsyRVC/resolve/main/Dipsy.zip |
| `LaaLaa`                                 | Nikky Smedley | https://huggingface.co/DATPret/LaaLaa/resolve/main/Laalaa.zip |
| `Po`                | Pui Fan Lee | https://huggingface.co/DATPret/Po/resolve/main/Po.zip| 

### 4️⃣ 📁 项目结构
The directory structure should look something like this:
```
├── rvc_models
│   ├── TinkyWinky
│   │   ├── TinkyWinky.pth
│   │   └── added_IVF162_Flat_nprobe_1_TinkyWinky_v2.index
│   ├── Dipsy
│   │   ├── Dipsy.pth
│   │   └── added_IVF271_Flat_nprobe_1_Dipsy_v2.index
│   ├── Laalaa
│   │   ├── Laalaa.pth
│   │   └── added_IVF253_Flat_nprobe_1_Laalaa_v2.index
│   ├── Po
│   │   ├── Po.pth
│   │   └── added_IVF187_Flat_nprobe_1_Po_v2.index
│   ├── MODELS.txt
│   └── hubert_base.pt
│   └── rmvpe.pt
├── mdxnet_models
│   └── Reverb_HQ_By_FoxJoy.pt
│   └── UVR_MDXNET_KARA_2.pt
│   └── UVR-MDX-NET-Voc_FT.pt
├── song_output
└── src
 ```

## 🚀 语音转换推理
基本使用方式
```
python src/main.py -i input/xxxx.wav -dir Po -p 0
```

|必要参数	|说明|
|--------|-------------|
| `-i`	|输入 WAV 音频|
| `-dir`	|目标角色模型目录（Po / Dipsy / LaaLaa / TinkyWinky）,直接写rvc_models下的模型目录名称即可|
| `-p`	|以八度为单位更改AI人声的音调。设置为0表示不更改。通常，男声转女声使用1，女声转男声使用-1。|

|可选参数	|说明|
|--------|-------------|
| `-k, --keep-files`	|保留所有生成的中间音频文件，例如：单独的 AI 人声/乐器声。省略此选项可节省空间。|
| `-ir, --index-rate`	|默认值为 0.5。控制 AI 人声中保留的口音比例。 0 <= INDEX_RATE <= 1。|
| `-fr, --filter-radius`	|默认值为 3。如果 >= 3：对采集到的音高结果应用中值滤波。0 <= FILTER_RADIUS <= 7。|
|`-rms, --rms-mix-rate ` | 默认值为 0.25。控制使用原始人声响度 (0) 或固定响度 (1) 的比例。0 <= RMS_MIX_RATE <= 1。|
|`-palgo, --pitch-detection-algo ` |默认值为 rmvpe。最佳选项是 rmvpe（人声清晰度），其次是 mangio-crepe（人声更柔和）。 |
|`-hop, --crepe-hop-length ` | 默认值为 128。控制在使用 mangio-crepe 算法时，检查音高变化的频率（以毫秒为单位）。较低的值会导致转换时间更长，声音破音的风险更高，但音准会更好。|
|`-pro, --protect ` |默认值为 0.33。控制 AI 人声中保留多少原始人声的气息声和清辅音。设置为 0.5 可禁用此功能。0 <= PROTECT <= 0.5。 |
|`-mv, --main-vol ` |默认值为 0。控制主 AI 人声的音量。使用 -3 将音量降低 3 分贝，或使用 3 将音量提高 3 分贝。 |
|`-bv, --backup-vol ` | 默认值为 0。控制伴唱 AI 人声的音量。|
|`-iv, --inst-vol ` |默认值为 0。控制背景音乐/乐器的音量。 |
|`-pall, --pitch-change-all ` |默认值 0。以半音为单位更改背景音乐、伴唱和 AI 人声的音调/调性。会略微降低音质。 |
|`-rsize, --reverb-size ` |混响大小。默认值 0.15。房间越大，混响时间越长。0 <= 混响大小 <= 1。 |
|`-rwet, --reverb-wetness ` |混响湿润度。默认值 0.2。AI 人声的混响程度。0 <= 混响湿润度 <= 1。 |
|`-rdry, --reverb-dryness ` |混响干度。默认值 0.8。AI 人声的无混响程度。0 <= 混响干度 <= 1。 |
|`-rdamp, --reverb-damping ` |混响阻尼。默认值 0.7。混响中高频的吸收。0 <= 混响阻尼 <= 1。 |
|`-oformat, --output-format ` |输出格式。默认格式为mp3。wav格式音质最佳但文件较大，mp3格式音质尚可但文件较小。|




