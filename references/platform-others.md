# Platform Profiles: 次要平台合輯

> Pika 2.5 · Hailuo AI 2.3 · Luma Ray3.14 · Wan 2.1 · Grok Imagine  
> 截至 2026-07

---

## 1. Pika 2.5

### 基本資訊

```yaml
platform:
  name: Pika
  provider: Pika Labs
  latest_model: "Pika 2.5"
  release_date: 2025-Q4
  status: active

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true           # Pikaudio 音效同步
  lip_sync: true               # Pikasay 嘴型同步
  multi_shot: false
  character_consistency: false
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 10
  vertical_video: true
  text_rendering: "中等"

api:
  available: true
  endpoint: "https://api.pika.art/v1"
  sdk_languages: ["REST"]
  auth_method: "API Key"
  async_generation: true

pricing:
  free_tier: "每日 5 次生成"
  plans:
    - name: Basic
      price: "$8/月"
      credits: "150 credits"
    - name: Standard
      price: "$28/月"
      credits: "700 credits"
    - name: Pro
      price: "$58/月"
      credits: "2000 credits"
    - name: Unlimited
      price: "$108/月"
      credits: "無限生成"
```

### 獨特功能

- **Pikaformance** — 嘴型同步 + 語音驅動角色說話
- **Pikaudio** — 原生音效自動生成（非音樂，是場景音效）
- **Pika Scenes** — 場景合成，將主體置入新場景
- **Pika Ingredients** — 物件參考（類似 Veo 的 Ingredients）

### 核心優勢

1. 創意特效工具豐富（Inflate 膨脹、Melt 融化、Crush 碎裂等）
2. 低門檻：UI 簡潔，適合初學者
3. Pikaformance 在說話頭像領域表現突出
4. 快速迭代：生成速度快，適合探索創意

### 主要限制

1. 最長 10 秒，畫質上限 1080p
2. 缺乏 multi-shot 分鏡功能
3. 在複雜長動態場景中穩定性不如 Kling/Veo

### 最適場景

- 社群短影音快速測試
- 特效風格化影片（膨脹、融化等）
- 說話頭像（Pikaformance）
- 創意實驗和 meme 製作

---

## 2. Hailuo AI 2.3（MiniMax）

### 基本資訊

```yaml
platform:
  name: Hailuo AI
  provider: MiniMax（海螺 AI / 稀宇科技）
  latest_model: "Hailuo AI 2.3"
  release_date: 2025-H2
  status: active

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: false
  native_audio: false
  lip_sync: false
  multi_shot: false
  character_consistency: true    # Director mode 角色一致
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 8
  vertical_video: true
  text_rendering: "中等"

api:
  available: true
  endpoint: "https://api.minimaxi.chat/v1/video_generation"
  sdk_languages: ["REST", "Python"]
  auth_method: "API Key"
  async_generation: true

pricing:
  free_tier: "每日免費額度"
  api_rate: "~$0.10/秒（估計）"
```

### 獨特功能

- **Director Mode** — 鏡頭語言控制（pan, zoom, dolly 等）
- **角色一致性** — 跨鏡頭維持同一角色外觀
- **高動態品質** — 以自然真實的運動聞名
- **免費額度** — 提供較大方的免費生成量

### 核心優勢

1. 免費版就有不錯的畫質和額度
2. Director Mode 的鏡頭控制直觀
3. 角色一致性在同級對手中表現佳
4. 對亞洲面孔的生成品質較好

### 主要限制

1. 最長 8 秒偏短
2. 無原生音訊
3. 國際版可能功能有限
4. API 文件不如大廠完善

### API 範例

```python
import requests

url = "https://api.minimaxi.chat/v1/video_generation"
headers = {
    "Authorization": "Bearer YOUR_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "model": "video-01",
    "prompt": "A golden retriever running on a beach at sunset, "
              "camera tracking shot, warm lighting",
}

response = requests.post(url, headers=headers, json=payload)
task_id = response.json()["task_id"]
```

### 最適場景

- 免費快速預覽概念
- 亞洲面孔/情境內容
- 鏡頭運動控制需求（Director Mode）
- 輕量社群素材

---

## 3. Luma Dream Machine / Ray3.14

### 基本資訊

```yaml
platform:
  name: Luma Dream Machine
  provider: Luma AI
  latest_model: "Ray3.14"
  release_date: 2025-H2
  status: active

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true          # Video extend/remix
  native_audio: false
  lip_sync: false
  multi_shot: true              # Multi-shot scenes
  character_consistency: true   # Character reference
  max_resolution: "1080p (4K upscale)"
  max_fps: 30
  max_duration_seconds: 20      # 可延伸至 20 秒
  vertical_video: true
  text_rendering: "低"

api:
  available: true
  endpoint: "https://api.lumalabs.ai/dream-machine/v1/generations"
  sdk_languages: ["REST", "Python", "Node.js"]
  auth_method: "Bearer Token"
  async_generation: true

pricing:
  free_tier: "有限免費額度"
  plans:
    - name: Basic
      price: "$9.99/月"
    - name: Plus
      price: "$29.99/月"
    - name: Pro
      price: "$99.99/月"
```

### 獨特功能

- **Camera Motion Control** — 精細鏡頭路徑控制
- **Video Extend** — 延伸現有影片
- **Multi-shot Scenes** — 多鏡頭串接
- **Character Reference** — 上傳角色參考保持一致

### 核心優勢

1. 鏡頭運動品質極佳，流暢自然
2. 支援影片延伸至 20 秒
3. API 文件清晰完善，開發者友善
4. 多鏡頭場景構建能力
5. 3D/NeRF 技術背景帶來優秀的空間理解

### 主要限制

1. 基礎解析度 1080p（4K 需 upscale）
2. 無原生音訊
3. 複雜人物互動場景有時不穩定

### API 範例

```python
import requests

url = "https://api.lumalabs.ai/dream-machine/v1/generations"
headers = {
    "Authorization": "Bearer YOUR_LUMA_API_KEY",
    "Content-Type": "application/json"
}
payload = {
    "prompt": "A cozy cat cafe in Tokyo, warm afternoon light "
              "streaming through windows. Cats lounging on cushions. "
              "Dolly in slowly.",
    "aspect_ratio": "16:9",
    "loop": False
}

response = requests.post(url, headers=headers, json=payload)
generation_id = response.json()["id"]
```

### 最適場景

- 需要精細鏡頭運動的影片
- 影片延伸/補幀需求
- 3D 場景理解要求高的場景
- API 整合導向的工作流程

---

## 4. Wan 2.1（阿里巴巴 / 通義萬相）

### 基本資訊

```yaml
platform:
  name: Wan 2.1 (通義萬相)
  provider: 阿里巴巴（Alibaba / 通義實驗室）
  latest_model: "Wan 2.1"
  release_date: 2025-H1
  status: active
  license: "Apache 2.0（完全開源）"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: false
  native_audio: false
  lip_sync: false
  multi_shot: false
  character_consistency: false
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 5       # 開源版單次
  vertical_video: true
  text_rendering: "中等偏低"

api:
  available: true  # 自架 + 雲端
  self_hosted: true
  cloud_endpoint: "阿里雲 DashScope API"
  sdk_languages: ["Python (Diffusers)", "REST"]
  auth_method: "API Key (DashScope) / 自架無需"
  async_generation: true
  huggingface: "Wan-AI/Wan2.1-T2V-14B"

pricing:
  open_source: "免費（Apache 2.0, 自架需 GPU）"
  cloud_api: "阿里雲按量計費"
  gpu_requirements:
    14B_model: "~40GB VRAM (A100)"
    1.3B_model: "~8GB VRAM (RTX 4090)"
```

### 模型家族

| 模型 | 參數量 | VRAM 需求 | 用途 |
|------|--------|-----------|------|
| Wan2.1-T2V-14B | 140 億 | ~40GB | 最高品質 T2V |
| Wan2.1-T2V-1.3B | 13 億 | ~8GB | 輕量快速 |
| Wan2.1-I2V-14B | 140 億 | ~40GB | I2V |
| Wan2.1-I2V-1.3B | 13 億 | ~8GB | 輕量 I2V |

### 核心優勢

1. **完全開源 Apache 2.0** — 可商用、可修改，無授權限制
2. **自駕部署** — 完全控制數據和隱私
3. **模型架構靈活** — 可以微調、訓練 LoRA
4. **14B 模型品質** — 開源模型中頂尖
5. **ComfyUI 整合** — 社區已建立完整工作流程

### 主要限制

1. 開源版單次最長 5 秒
2. 需要高端 GPU（14B 需 A100/H100）
3. 無原生音訊
4. 角色一致性需自行訓練

### 自架部署範例

```python
# 使用 Diffusers 運行 Wan 2.1 (需 GPU)
import torch
from diffusers import WanPipeline

pipe = WanPipeline.from_pretrained(
    "Wan-AI/Wan2.1-T2V-14B",
    torch_dtype=torch.float16
)
pipe.to("cuda")

prompt = ("Aerial drone shot of rice terraces in morning mist, "
          "golden sunrise, cinematic color grading, 4K quality")
video = pipe(
    prompt=prompt,
    num_frames=81,
    guidance_scale=5.0
).frames[0]

# 輸出為影片檔
from diffusers.utils import export_to_video
export_to_video(video, "rice_terraces.mp4", fps=16)
```

### 阿里雲 DashScope API

```python
from dashscope import VideoGeneration
import dashscope

dashscope.api_key = "YOUR_DASHSCOPE_KEY"

response = VideoGeneration.call(
    model="wanx-v2",
    prompt="一隻白色柴犬在櫻花樹下奔跑，花瓣飛揚",
    size="1280x720"
)
```

### ComfyUI 工作流程

Wan 2.1 在 ComfyUI 社區有完整節點支援：

1. 安裝 `ComfyUI-WanVideoWrapper` 節點
2. 下載模型至 `models/diffusion_models/`
3. 使用 Text2Video 或 Image2Video 節點
4. 搭配 ControlNet、LoRA 進階控制

### 最適場景

- 需要完全數據隱私控制
- 自訂模型微調需求
- 預算受限想省 API 費用
- 已有 GPU 基礎設施的團隊
- ComfyUI 工作流程整合

---

## 5. Grok Imagine（xAI）

### 基本資訊

```yaml
platform:
  name: Grok Imagine
  provider: xAI
  latest_model: "Aurora"
  release_date: 2025
  status: active（功能持續擴展）

capabilities:
  text_to_video: false         # 主要是圖片生成
  text_to_image: true
  image_to_video: false
  native_audio: false
  max_resolution: "1024x1024 (圖片)"
  video_generation: "有限 / 實驗性"

api:
  available: true
  endpoint: "https://api.x.ai/v1"
  note: "圖片生成為主，影片功能實驗階段"
```

### 現況說明

Grok 的 Aurora 模型**主要定位為圖片生成**，影片生成功能目前仍處於實驗/預覽階段：

- **圖片生成**：Aurora 模型在 Grok 聊天及 X 平台中可用
- **影片生成**：有限功能，尚未正式推出完整 T2V
- **整合 X 平台**：與 X (Twitter) 深度整合，可在對話中直接生成

### 核心優勢

1. 與 X 平台深度整合
2. Aurora 圖片品質在同級中表現不錯
3. Grok 對話式界面操作門檻低
4. xAI 強大算力支援，後續發展潛力大

### 主要限制

1. **影片生成功能極有限** — 仍在發展中
2. 主要強項在圖片，非影片
3. API 影片端點尚不穩定
4. 缺乏影片相關的進階控制

### 最適場景

- 在 X 平台上產生圖片內容
- 搭配其他平台：用 Grok 生成高品質參考圖 → 送入 Kling/Veo 做 I2V
- 等待影片功能成熟

---

## 平台快速比較

| 維度 | Pika 2.5 | Hailuo AI | Luma Ray3.14 | Wan 2.1 | Grok |
|------|----------|-----------|-------------|---------|------|
| 最長時長 | 10s | 8s | 20s | 5s | N/A |
| 原生音訊 | ✅ Pikaudio | ❌ | ❌ | ❌ | ❌ |
| API | ✅ | ✅ | ✅ | ✅ 自架 | 🔸 有限 |
| 開源 | ❌ | ❌ | ❌ | ✅ Apache 2.0 | ❌ |
| 免費額度 | 少 | 較多 | 少 | ∞(自架) | 依 X 方案 |
| 特色 | 特效/說話 | Director Mode | 鏡頭運動 | 自駕/微調 | X 整合 |
| 最佳用途 | 創意特效 | 免費快速 | 長鏡頭 | 隱私/自訂 | 圖片+I2V |
