# Platform Deep Dive: Veo 3.1（Google DeepMind）

> 截至 2026-07  
> 透過 Google AI Studio / Vertex AI 使用

---

## 基本資訊

```yaml
platform:
  name: Veo 3.1
  provider: Google DeepMind
  latest_model: Veo 3.1
  release_date: 2025-12 (Veo 3), 2026-Q1 (3.1 升級)
  status: active
  access: Google AI Studio (消費者), Vertex AI (企業)
```

## 功能能力

```yaml
capabilities:
  text_to_video: true
  image_to_video: true          # Ingredients 系統
  video_to_video: false         # 無直接 V2V
  native_audio: true            # 業界最佳原生音訊同步
  lip_sync: true                # 含對話場景自動口型
  multi_shot: false             # 無原生多鏡頭分鏡
  character_consistency: true    # 透過 Ingredients 參考圖實現
  max_resolution: "4K"          # 業界最高
  max_fps: 24
  max_duration_seconds: 8       # 單次最長 8 秒
  vertical_video: true
  text_rendering: "良好"         # 影片內文字較準確
  aspect_ratios: ["16:9", "9:16", "1:1"]
  
  unique_features:
    native_audio_sync: true      # 業界最佳的同步音效/對話/環境音
    ingredients: true            # 上傳角色/物體/場景參考圖混合生成
    4k_native: true              # 原生 4K 輸出
    dialogue_generation: true    # 可在 prompt 中寫對白，自動生成語音
```

## 核心優勢

1. **原生 4K 解析度** — 業界唯一原生 4K 輸出，細節層次遠超 1080p 競品
2. **最佳原生音訊** — 環境音、對白、音效與畫面完美同步，不需後製
3. **Ingredients 系統** — 上傳參考圖片（角色、物體、場景）作為生成素材，實現角色一致性和精確物體控制
4. **Dialogue 自動生成** — 在 prompt 中寫台詞，AI 自動生成對應語音和口型
5. **Google 生態整合** — Vertex AI 企業方案、Google Cloud 基礎設施

## 主要限制

1. **最長 8 秒** — 業界最短的單次生成時長
2. **無多鏡頭系統** — 需手動串接多段影片
3. **定價較高** — 4K 高品質的計算成本反映在價格上

## 最適場景

- **4K 高品質產品廣告** — 需要極致細節的商業作品
- **有聲敘事內容** — 原生音訊讓對白場景一步到位
- **角色一致的品牌內容** — Ingredients 參考系統確保品牌元素精確
- **需要台詞的場景** — 自動生成對白語音

## API 細節

```yaml
api:
  available: true
  endpoint_consumer: "Google AI Studio (aistudio.google.com)"
  endpoint_enterprise: "Vertex AI (us-central1-aiplatform.googleapis.com)"
  sdk_languages: ["Python (google-genai)", "Node.js", "REST"]
  auth_method: "Google API Key / OAuth 2.0 (Vertex AI)"
  async_generation: true
  webhook_support: false  # Polling 模式
```

### API 範例

**Python（Google AI Studio — 消費者版）:**
```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_GOOGLE_AI_API_KEY")

# 文字轉影片
operation = client.models.generate_videos(
    model="veo-3.0-generate-preview",  # 或最新版本名稱
    prompt=(
        "A serene Japanese garden with a koi pond. Cherry blossoms fall "
        "gently into the water, creating small ripples. A stone lantern "
        "sits beside the pond. Soft afternoon light. "
        "Audio: water trickling, birds singing, wind in bamboo."
    ),
    config=types.GenerateVideosConfig(
        person_generation="allow_all",
        aspect_ratio="16:9",
        number_of_videos=1,
    ),
)

# 等待完成
import time
while not operation.done:
    time.sleep(10)
    operation = client.operations.get(operation)

# 取得結果
for video in operation.result.generated_videos:
    video_data = video.video
    with open("output.mp4", "wb") as f:
        f.write(client.files.download(file=video_data))
    print("Video saved!")
```

**Python（帶 Ingredients 參考圖）:**
```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_API_KEY")

# 上傳參考圖（角色、物體等）
character_ref = client.files.upload(file="character_photo.jpg")
scene_ref = client.files.upload(file="scene_reference.jpg")

# 使用 Ingredients 生成
operation = client.models.generate_videos(
    model="veo-3.0-generate-preview",
    prompt=(
        "The woman from the reference image walks through the garden "
        "setting from the scene reference. She picks a flower and smiles. "
        "Audio: birds, gentle wind, her soft laughter."
    ),
    config=types.GenerateVideosConfig(
        person_generation="allow_all",
        aspect_ratio="16:9",
    ),
    # 附加參考圖作為 ingredients
    # (具體 API 格式依版本可能調整)
)
```

**Vertex AI（企業版）:**
```python
import vertexai
from vertexai.vision_models import VideoGenerationModel

vertexai.init(project="your-gcp-project", location="us-central1")

model = VideoGenerationModel.from_pretrained("veo-3.0-generate-preview")

operation = model.generate_content(
    prompt="A barista creating latte art, overhead shot, 4K quality",
    generation_config={
        "aspect_ratio": "1:1",
        "output_resolution": "4k",
    }
)
response = operation.result()
```

**cURL（REST API）:**
```bash
curl -X POST \
  "https://generativelanguage.googleapis.com/v1beta/models/veo-3.0-generate-preview:predictVideo" \
  -H "x-goog-api-key: $GOOGLE_AI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "instances": [{
      "prompt": "A cat playing with a ball of yarn on a wooden floor"
    }],
    "parameters": {
      "aspect_ratio": "16:9",
      "person_generation": "allow_all"
    }
  }'
```

## 定價（截至 2026-07）

### Google AI Studio（消費者）

| 方案 | 價格 | 額度 |
|------|------|------|
| 免費版 | $0 | 有限（~5 支/日？依 quota 變動） |
| AI Pro | $19.99/月 | 較大額度 |
| AI Ultra | $249.99/月（含 Gemini Ultra 全功能） | 大量額度 + 優先排隊 |

### Vertex AI（企業）

| 項目 | 估算價格 |
|------|---------|
| 每秒 1080p | ~$0.35 |
| 每秒 4K | ~$0.55-0.70 |
| Ingredients 附加 | 按參考圖數量加計 |

> 定價截至 2026-07，Google 定價頻繁調整請以官方為準

## Prompt 撰寫技巧

### 音訊描述分離法

Veo 3.1 的最佳音訊描述方式是在 prompt 末尾加上獨立的 `Audio:` 段：

```
主體 prompt 描述畫面...

Audio: [環境音1], [動作音效2], [音樂描述3], [對白4]
```

範例：
```
A chef flambés a dish in a restaurant kitchen. Blue flames leap from the 
pan. Camera at counter level.

Audio: Sizzling pan, whoosh of flames, kitchen clatter in background, chef 
says "Perfect!" with satisfaction.
```

### Ingredients 最佳實踐

1. **角色參考** — 上傳清晰正面照，光線均勻，背景乾淨
2. **物體參考** — 產品照 + 不同角度（如有）
3. **場景參考** — 提供目標場景的參考圖片
4. **在 prompt 中引用** — 使用「the woman from the reference」等語句明確指向

### 4K 最佳化提示

1. 在 prompt 中加入「4K resolution」或「ultra-detailed」
2. 指定微觀細節（如「individual raindrops visible on the surface」）
3. 利用淺景深突出主體細節
4. 對於自然場景，4K 的優勢最明顯（葉脈、毛髮、水珠）
