# Platform Deep Dive: Runway Gen-4 / Gen-4.5 Turbo

> 截至 2026-07  
> 官網：https://runwayml.com

---

## 基本資訊

```yaml
platform:
  name: Runway Gen-4 / Gen-4.5 Turbo
  provider: Runway
  latest_model: Gen-4.5 Turbo (2026 年推出)
  previous_models: Gen-4, Gen-3 Alpha, Gen-2
  release_date: 2025-Q3 (Gen-4), 2026-Q1 (Gen-4.5 Turbo)
  status: active
  origin: 美國
```

## 功能能力

```yaml
capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true         # Video-to-Video 風格轉換
  native_audio: false          # 無原生音訊
  lip_sync: true               # Act-One 表情/口型驅動
  multi_shot: false            # 無原生多鏡頭系統
  character_consistency: true   # 透過 Character Reference + Act-One
  max_resolution: "4K"         # Gen-4.5 Turbo 支援 4K 輸出
  max_fps: 24
  max_duration_seconds: 40     # Gen-4.5 最長 40 秒
  vertical_video: true
  text_rendering: "中等"
  aspect_ratios: ["16:9", "9:16", "1:1", "4:5", "3:2", "2:3"]
  
  unique_features:
    act_one: true              # 表演驅動：上傳真人影片遷移表情到角色
    motion_brush: true         # 局部動態控制
    style_reference: true      # 風格參考圖控制整體美學
    extend_video: true         # 延長已生成影片
    video_to_video: true       # 將現有影片風格轉換
    gen_4_5_turbo: true        # 加速版本，畫質接近但速度快 5x
```

## 核心優勢

1. **Act-One 表情驅動** — 上傳真人表演影片，AI 將表情和口型遷移到虛擬角色，業界最佳的表演控制
2. **風格化能力最強** — 從超寫實到抽象藝術，風格覆蓋面最廣
3. **Video-to-Video** — 可將現有影片轉換為不同藝術風格
4. **最成熟的 API 生態** — REST API 文件完整，第三方整合最多
5. **最長 40 秒** — Gen-4.5 支援業界較長的單次生成時長
6. **多樣比例支援** — 6 種以上 aspect ratio 選擇

## 主要限制

1. **無原生音訊** — 所有音效需後製添加
2. **物理模擬較弱** — 不如 Sora 2 / Kling 3.0 的物理行為自然
3. **定價偏高** — Pro 方案 $76/月，API 按秒計費成本不低

## 最適場景

- **VFX / 風格化影片** — 需要特殊視覺效果的創作
- **表情驅動動畫** — Act-One 適合虛擬角色表演
- **Video-to-Video 風格轉換** — 將真實影片轉為動畫/藝術風格
- **商業廣告製作** — 高品質 + 多風格選擇

## API 細節

```yaml
api:
  available: true
  endpoint: "https://api.runwayml.com/v1"
  sdk_languages: ["Python", "Node.js", "REST"]
  auth_method: "API Key (Bearer Token)"
  async_generation: true
  webhook_support: true
  rate_limit: "依方案"
```

### API 範例

**Python:**
```python
import requests
import time

API_KEY = "your_runway_api_key"
BASE_URL = "https://api.runwayml.com/v1"

# 1. 提交文字轉影片任務
response = requests.post(
    f"{BASE_URL}/image_to_video",  # 或 text_to_video
    headers={
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
        "X-Runway-Version": "2024-11-06"
    },
    json={
        "model": "gen4_turbo",
        "promptText": (
            "A surreal underwater scene where a dancer performs ballet "
            "among bioluminescent jellyfish. Ethereal blue and purple "
            "lighting. Slow, graceful movements. Fantasy, dreamlike."
        ),
        "ratio": "16:9",
        "duration": 10
    }
)
task_id = response.json()["id"]

# 2. 輪詢狀態
while True:
    status = requests.get(
        f"{BASE_URL}/tasks/{task_id}",
        headers={"Authorization": f"Bearer {API_KEY}"}
    ).json()
    if status["status"] == "SUCCEEDED":
        video_url = status["output"][0]
        break
    elif status["status"] == "FAILED":
        print(f"Error: {status.get('failure')}")
        break
    time.sleep(5)

print(f"Video ready: {video_url}")
```

**Node.js:**
```javascript
const RunwayML = require("@runwayml/sdk").default;

const client = new RunwayML({ apiKey: process.env.RUNWAY_API_KEY });

async function generateVideo() {
  const task = await client.imageToVideo.create({
    model: "gen4_turbo",
    promptText: "A dancer performs among bioluminescent jellyfish underwater",
    ratio: "16:9",
    duration: 10,
  });

  // Poll for completion
  let result;
  do {
    await new Promise((r) => setTimeout(r, 5000));
    result = await client.tasks.retrieve(task.id);
  } while (result.status !== "SUCCEEDED" && result.status !== "FAILED");

  console.log("Video URL:", result.output?.[0]);
}

generateVideo();
```

**cURL:**
```bash
curl -X POST "https://api.runwayml.com/v1/image_to_video" \
  -H "Authorization: Bearer $RUNWAY_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Runway-Version: 2024-11-06" \
  -d '{
    "model": "gen4_turbo",
    "promptText": "A dancer among bioluminescent jellyfish underwater",
    "ratio": "16:9",
    "duration": 10
  }'
```

## 定價（截至 2026-07）

| 方案 | 價格 | 額度 |
|------|------|------|
| Free | $0 | 125 credits（約 25 秒影片） |
| Standard | $15/月 | 750 credits/月 |
| Pro | $76/月 | 2,250 credits/月 |
| Unlimited | $188/月 | 無限 Gen-4.5 Turbo |
| Enterprise | 洽詢 | 自訂 |
| API | 按使用量 | ~$0.05/credit |

> 約 5 credits/秒 (Gen-4)，API 等效約 $0.25/秒  
> 定價截至 2026-07

## Prompt 撰寫技巧

### 風格化是 Runway 最大優勢

Runway 對「視覺風格描述」的反應最靈敏：

```
# 超現實風格
"Surreal, dreamlike atmosphere with impossible architecture. 
MC Escher-inspired gravity. Soft pastel color palette."

# 復古膠片
"Shot on expired Kodak Portra 400 film. Warm color cast, visible grain.
1970s color science. Slight light leaks on the edges."

# 科技未來
"Cyberpunk aesthetic with holographic displays. Neon-lit rain-slicked 
streets. Volumetric fog pierced by laser light."
```

### Act-One 最佳實踐

1. **拍攝表演影片** — 正臉、表情豐富、光線均勻
2. **搭配角色描述** — 在 prompt 中描述目標角色的外觀
3. **控制情緒弧** — 表演影片的情緒變化會映射到生成影片
4. **避免過大動作** — 頭部大幅轉動可能導致追蹤失敗

### Video-to-Video 技巧

1. 輸入影片建議 1080p、穩定（避免手持晃動）
2. 在 prompt 中描述目標風格而非原始內容
3. strength 參數控制風格轉換強度（0.3=輕微，0.8=激烈）
4. 對於保持動態一致性，建議 strength 0.4-0.6
