# AI Video Generation Platform Comparison（2026-Q1）

> 最後更新：2026-03-29 ｜ 所有定價資訊截至此日期

## Quick Comparison Table

| Platform | Provider | Max Res | Max Duration | Native Audio | Multi-Shot | API | Price/sec | Status |
|----------|----------|---------|-------------|-------------|-----------|-----|-----------|--------|
| **Sora 2** | OpenAI | 1920×1080 | 120s (extend) | ✅ | ❌ | ✅ | 訂閱制 | ⚠️ 棄用中 (2026-09-24) |
| **Kling 3.0** | Kuaishou | 1080p | ~300s (分鏡) | ✅ | ✅ | ✅ | 未公開 | ✅ Active |
| **Veo 3.1** | Google DeepMind | **4K** | ~8s | ✅ | ❌ | ✅ | $0.10–$0.60/sec | ✅ Active |
| **Runway Gen-4.5** | Runway | 1080p | ~40s | ❌ | ❌ | ✅ | Credit 制 | ✅ Active |
| **即夢 AI (Seedance)** | ByteDance | 1080p | ~30s | ✅ | ❌ | ✅ | 積分制 | ✅ Active |
| **Pika 2.5** | Pika Labs | 1080p | 25s | ✅ | ✅ | ✅ | $8–$76/mo | ✅ Active |
| **Hailuo 2.3** | MiniMax | 768p | 6s | ❌ | ❌ | ✅ | Token Plan | ✅ Active |
| **Grok Imagine** | xAI | 720p | 15s | ❌ | ❌ | ✅ | 按秒計費 | ✅ Active |
| **Luma Ray3.14** | Luma Labs | 1080p | ~20s | ✅ | ✅ | ✅ | 未公開 | ✅ Active |
| **Wan 2.1** | Alibaba | 1280×720 | 5s (預設) | ✅ (社群) | ✅ | 開源自部署 | **免費** | ✅ Active |

---

## Detailed Profiles

### 1. Sora 2（OpenAI）

```yaml
platform:
  name: "Sora 2"
  provider: "OpenAI"
  latest_model: "sora-2-pro / sora-2"
  release_date: "2025-10-06"
  status: "⚠️ DEPRECATED — 2026-09-24 全面關閉"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true
  lip_sync: false
  multi_shot: false
  character_consistency: true       # Characters 功能（限非真人）
  max_resolution: "1920×1080"       # sora-2-pro; sora-2 限 1280×720
  max_fps: 24
  max_duration_seconds: 120         # 單次 20s，extend 最多 6 次
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "POST https://api.openai.com/v1/videos"
  sdk_languages: ["Python", "JavaScript/TypeScript"]
  auth_method: "Bearer token (OPENAI_API_KEY)"
  async_generation: true

pricing:
  free_tier: "ChatGPT Plus/Pro 用戶可在 ChatGPT 內使用"
  subscription_plans:
    - name: "ChatGPT Plus"
      price: "$20/mo"
      notes: "有限生成次數"
    - name: "ChatGPT Pro"
      price: "$200/mo"
      notes: "較多次數"
  api_per_second: "按解析度/時長計費"

strengths:
  - "物理模擬品質高，場景連貫性佳"
  - "Characters 功能確保角色一致性"
  - "支援自動音訊和對話合成"
  - "可 extend 至 120 秒長影片"
weaknesses:
  - "⚠️ 即將全面停用（2026-09-24）"
  - "嚴格內容審核"
  - "無原生多鏡頭分鏡"
best_for:
  - "短期概念驗證"
  - "需物理真實感的場景"
  - "已嵌入 OpenAI 生態系的工作流"
```

---

### 2. Kling 3.0（Kuaishou）

```yaml
platform:
  name: "Kling AI 3.0"
  provider: "Kuaishou（快手）"
  latest_model: "VIDEO 3.0 Omni"
  release_date: "2025 Q4"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true
  lip_sync: true
  multi_shot: true                  # AI Director 多鏡頭
  character_consistency: true       # 視覺+聲音雙綁定
  max_resolution: "1080p"
  max_fps: 30
  max_duration_seconds: 300
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "https://api.klingai.com"
  sdk_languages: ["HTTP/REST"]
  auth_method: "API Key"
  async_generation: true

pricing:
  free_tier: "有限免費試用"
  subscription_plans: "見 klingai.com/global/pricing"
  api_per_second: "未公開"

strengths:
  - "多鏡頭分鏡控制（AI Director）業界領先"
  - "Native Audio 視覺+聲音雙綁定"
  - "跨場景轉場一致性高"
  - "深度多模態指令解析"
weaknesses:
  - "API 定價不夠透明"
  - "國際市場可及性較低"
best_for:
  - "多鏡頭敘事影片"
  - "角色+聲音一致性短劇/廣告"
  - "複雜分鏡腳本控制"
```

---

### 3. Veo 3.1（Google DeepMind）

```yaml
platform:
  name: "Veo 3.1"
  provider: "Google DeepMind"
  latest_model: "Veo 3.1 / Veo 3.1 Fast"
  release_date: "2025 H2"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true
  lip_sync: true
  multi_shot: false
  character_consistency: true
  max_resolution: "4K"
  max_fps: 24
  max_duration_seconds: 8
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "Vertex AI Studio / Gemini API"
  sdk_languages: ["Python", "Node.js", "REST"]
  auth_method: "Google Cloud IAM / API Key"
  async_generation: true

pricing:
  free_tier: "Google AI Studio 有限免費"
  api_per_second:
    veo_3_1: "$0.20–$0.60/sec（依解析度和音訊）"
    veo_3_1_fast: "$0.10–$0.35/sec"
    veo_3: "$0.20–$0.40/sec"
    veo_2: "$0.50/sec (720p)"

strengths:
  - "4K 原生解析度 — 業界最高"
  - "MovieGenBench T2V 偏好第一"
  - "原生音訊含語音/音效/環境音"
  - "SynthID 防偽浮水印"
  - "多接入點：Gemini、Flow、Vertex AI"
weaknesses:
  - "單片段時長較短（~8s）"
  - "無原生多鏡頭分鏡"
best_for:
  - "最高畫質需求（4K）"
  - "企業級影片生成（Vertex AI）"
  - "Google 生態系整合"
```

---

### 4. Runway Gen-4.5

```yaml
platform:
  name: "Runway Gen-4.5"
  provider: "Runway"
  latest_model: "Gen-4.5 / Gen-4 / Gen-4 Turbo / GWM-1"
  release_date: "2025 H2"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: false
  lip_sync: true                    # Act-Two 表演捕捉
  multi_shot: false
  character_consistency: true       # Runway Characters
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 40
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "https://api.runwayml.com"
  sdk_languages: ["Python", "REST"]
  auth_method: "API Key"
  async_generation: true

pricing:
  free_tier: "125 credits（一次性）"
  subscription_plans:
    - { name: "Standard", price: "$12/mo", credits: "625/月" }
    - { name: "Pro", price: "$28/mo", credits: "2,250/月" }
    - { name: "Unlimited", price: "$76/mo", credits: "無限 explore" }
    - { name: "Enterprise", price: "客製報價" }

strengths:
  - "視覺保真度頂尖（Gen-4.5）"
  - "GWM-1 General World Model 前瞻架構"
  - "Act-Two 表演捕捉功能"
  - "同時提供 Veo 3/3.1 存取"
weaknesses:
  - "免費層極有限"
  - "不支援原生音訊"
best_for:
  - "風格化 VFX 和創意製作"
  - "影片編輯和後製"
  - "專業影片創作者"
```

---

### 5. 即夢 AI / Seedance（ByteDance）

```yaml
platform:
  name: "即夢 AI (Jimeng)"
  provider: "ByteDance（字節跳動）"
  latest_model: "Seedance"
  release_date: "2025"
  status: "active"
  note: "透過即夢 AI 和火山引擎提供服務"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true
  lip_sync: true                    # 數字人 API
  multi_shot: false
  character_consistency: true
  max_resolution: "1080p"
  max_fps: 30
  max_duration_seconds: 30
  vertical_video: true
  text_rendering: "good"

api:
  available: true
  endpoint: "console.volcengine.com"
  sdk_languages: ["REST"]
  auth_method: "火山引擎帳號"
  async_generation: true

pricing:
  free_tier: "積分制，有免費額度"
  subscription_plans: "見火山引擎定價"

strengths:
  - "多模態整合：圖片/影片/音樂/音效/數字人"
  - "適配多元場景"
  - "火山引擎高穩定性"
weaknesses:
  - "主要面向中國市場"
  - "國際 API 不完善"
best_for:
  - "中國市場內容創作"
  - "數字人影片"
  - "廣告行銷物料批量生成"
```

---

### 6. Pika 2.5

```yaml
platform:
  name: "Pika 2.5"
  provider: "Pika Labs"
  latest_model: "Pika 2.5 (含 Pikaformance)"
  release_date: "2025"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: false
  native_audio: true                # Pikaformance
  lip_sync: true                    # Pikaformance
  multi_shot: true                  # Pikaframes
  character_consistency: false
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 25
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "https://pika.art/api"
  sdk_languages: ["REST"]
  auth_method: "API Key"
  async_generation: true

pricing:
  free_tier: "Free 方案"
  subscription_plans:
    - { name: "Basic", price: "$8/mo", credits: "80/月" }
    - { name: "Standard", price: "$28/mo", credits: "700/月" }
    - { name: "Pro", price: "$76/mo", credits: "2,300/月" }

strengths:
  - "獨特功能：Scenes/Additions/Swaps/Twists/Affects"
  - "Pikaframes 長片段（25s）"
  - "Pikaformance 音訊驅動表演"
  - "入門價格親民"
weaknesses:
  - "Basic 僅 480p + I2V"
  - "角色一致性不明確"
best_for:
  - "創意探索和快速迭代"
  - "社群短影音特效"
  - "預算敏感創作者"
```

---

### 7. Hailuo AI / MiniMax 2.3

```yaml
platform:
  name: "Hailuo AI 2.3"
  provider: "MiniMax（上海稀宇科技）"
  latest_model: "Hailuo 2.3 / 2.3 Fast"
  release_date: "2025"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: false
  native_audio: false
  lip_sync: false
  multi_shot: false
  character_consistency: false
  max_resolution: "768p"
  max_fps: 24
  max_duration_seconds: 6
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "platform.minimaxi.com"
  sdk_languages: ["REST"]
  auth_method: "API Token Plan"
  async_generation: true

pricing:
  free_tier: "有限免費"
  subscription_plans:
    - { name: "Consumer", price: "$9.99/mo（促銷）" }

strengths:
  - "全模態模型矩陣"
  - "214,000+ 企業客戶"
  - "性價比高"
weaknesses:
  - "解析度上限僅 768p"
  - "單次時長短（6s）"
best_for:
  - "快速短影片生成"
  - "全模態 AI 生態系"
  - "預算有限開發者"
```

---

### 8. Grok Imagine Video（xAI）

```yaml
platform:
  name: "Grok Imagine Video"
  provider: "xAI"
  latest_model: "grok-imagine-video"
  release_date: "2025"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: false
  lip_sync: false
  multi_shot: false
  character_consistency: true       # Reference images（最多 7 張）
  max_resolution: "720p"
  max_fps: 24
  max_duration_seconds: 15
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "https://api.x.ai/v1/videos/generations"
  sdk_languages: ["Python (xai_sdk)", "JavaScript", "REST"]
  auth_method: "Bearer token (XAI_API_KEY)"
  async_generation: true

pricing:
  free_tier: "X/Grok 用戶可在介面使用"
  api_per_second: "按秒計費"

strengths:
  - "完整 API（T2V/I2V/V2V/Extend）"
  - "Reference Images（最多 7 張）"
  - "SDK 自動輪詢"
weaknesses:
  - "最高僅 720p"
  - "無原生音訊"
best_for:
  - "完整影片 API 開發者"
  - "角色一致性（reference images）"
  - "X/Grok 生態系"
```

---

### 9. Luma Ray3.14

```yaml
platform:
  name: "Luma Ray3.14"
  provider: "Luma Labs"
  latest_model: "Ray3.14 / UNI-1"
  release_date: "2026-01"
  status: "active"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true
  lip_sync: false
  multi_shot: true
  character_consistency: true
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 20
  vertical_video: true
  text_rendering: "unknown"

api:
  available: true
  endpoint: "lumalabs.ai/api"
  sdk_languages: ["REST"]
  auth_method: "API Key"
  async_generation: true

strengths:
  - "原生 1080p，成本降低 3x，速度 4x"
  - "業界首個推理型影片模型"
  - "UNI-1 統一理解與生成"
  - "企業客戶：Publicis、Adidas、Mazda"
weaknesses:
  - "定價公開資料有限"
  - "面臨激烈競爭"
best_for:
  - "高產量性價比影片生成"
  - "敘事型影片"
  - "企業和廣告代理商"
```

---

### 10. Wan 2.1（Alibaba）

```yaml
platform:
  name: "Wan 2.1"
  provider: "Alibaba（阿里巴巴）"
  latest_model: "Wan2.1-T2V-14B / I2V-14B / VACE-14B"
  release_date: "2025-02-25"
  status: "active — 開源 Apache 2.0"

capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true              # VACE
  native_audio: true                # 社群整合
  lip_sync: false
  multi_shot: true                  # FLF2V (First-Last-Frame)
  character_consistency: false
  max_resolution: "1280×720"
  max_fps: 16
  max_duration_seconds: 5
  vertical_video: true
  text_rendering: "excellent"       # 業界首個中英文影片內文字渲染

api:
  available: true
  endpoint: "自行部署（GitHub + HuggingFace）"
  sdk_languages: ["Python (Diffusers, ComfyUI)"]
  auth_method: "N/A（本地部署）"
  async_generation: true

pricing:
  free_tier: "完全免費（Apache 2.0）"
  hardware_requirements:
    1_3b: "8.19 GB VRAM"
    14b: "多 GPU 建議"

strengths:
  - "完全開源 Apache 2.0（15.7k Stars）"
  - "業界首個中英文影片內文字渲染"
  - "1.3B 僅需 8.19 GB VRAM"
  - "豐富任務矩陣"
  - "活躍社群（Diffusers、ComfyUI）"
weaknesses:
  - "需自備 GPU"
  - "預設時長僅 5 秒"
  - "無託管 API"
best_for:
  - "開源自部署"
  - "完全數據控制"
  - "消費級 GPU（1.3B）"
  - "中文內容創作"
  - "研究和客製化"
```

---

## 選擇決策樹

| 你的需求 | 推薦平台 | 理由 |
|---------|---------|------|
| 最高畫質（4K） | **Veo 3.1** | 唯一原生 4K |
| 多鏡頭敘事 | **Kling 3.0** | AI Director 分鏡控制 |
| 完整 API + 角色一致性 | **Grok Imagine** | T2V/I2V/V2V + 7 Reference Images |
| 風格化 VFX | **Runway Gen-4.5** | 視覺保真度最佳 |
| 開源自部署 | **Wan 2.1** | Apache 2.0 + 活躍社群 |
| 預算敏感快速迭代 | **Pika 2.5** / **Luma Ray3.14** | $8/mo 起 / 3x 更便宜 |
| 中國市場 + 數字人 | **即夢 AI** | 火山引擎生態系 |
| 效能/價格最佳 | **Veo 3.1 Fast** | $0.10/sec |
