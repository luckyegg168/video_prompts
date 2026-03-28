# Platform Deep Dive: Kling 3.0（Kuaishou / 快手）

> 截至 2026-07  
> 官網：https://klingai.com

---

## 基本資訊

```yaml
platform:
  name: Kling 3.0
  provider: Kuaishou（快手）
  latest_model: Kling 3.0
  release_date: 2025-Q4 (3.0 版本)
  status: active
  origin: 中國
```

## 功能能力

```yaml
capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true
  native_audio: true           # 原生音訊同步
  lip_sync: true               # AI Lip Sync 技術
  multi_shot: true             # AI Director 多鏡頭（最多 6 鏡）
  character_consistency: true   # 角色跨鏡頭一致性
  max_resolution: "1080p"
  max_fps: 30
  max_duration_seconds: 180     # 最長 3 分鐘（加速模式下）
  vertical_video: true          # 9:16 原生支援
  text_rendering: "中等"
  aspect_ratios: ["16:9", "9:16", "1:1", "4:3", "3:4"]
  
  unique_features:
    ai_director: true           # 多鏡頭自動分鏡（最多 6 shot）
    motion_brush: true          # 筆刷制定運動軌跡
    camera_control: true        # 精確相機路徑控制
    virtual_try_on: true        # 虛擬試穿
```

## 核心優勢

1. **AI Director 多鏡頭分鏡** — 業界唯一原生支援最多 6 鏡頭的自動分鏡系統，可指定每鏡頭的景別、時長和運鏡
2. **角色一致性** — 跨多鏡頭維持相同角色外觀（面孔、服裝、體型）
3. **原生 Lip Sync** — 上傳音頻自動同步角色口型和表情
4. **最長 3 分鐘** — 支援業界較長的單次生成時長
5. **Motion Brush** — 用筆刷手動指定物體運動軌跡，精確控制

## 主要限制

1. **最大 1080p** — 無 4K 支援（不如 Veo 3.1）
2. **中國伺服器依賴** — 海外用戶可能有延遲
3. **風格化選項有限** — 偏向寫實渲染，藝術化風格選擇較 Runway 少

## 最適場景

- **多鏡頭短片 / 廣告分鏡** — AI Director 天然優勢
- **對口型 MV / 有聲內容** — Lip Sync 業界領先
- **電商虛擬試穿** — Virtual Try-On 功能
- **角色敘事** — 需要相同角色跨場景的劇情

## API 細節

```yaml
api:
  available: true
  endpoint: "https://api.klingai.com/v1"
  sdk_languages: ["Python", "Node.js", "REST"]
  auth_method: "API Key"
  async_generation: true   # 提交任務 → 異步回調取回
  rate_limit: "依方案不同"
  webhook_support: true
```

### API 範例

**Python:**
```python
import requests
import time

API_KEY = "your_kling_api_key"
BASE_URL = "https://api.klingai.com/v1"

# 1. 提交文字轉影片任務
response = requests.post(
    f"{BASE_URL}/videos/text2video",
    headers={
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json"
    },
    json={
        "prompt": "A woman walks through a flower market at golden hour",
        "negative_prompt": "blurry, distorted, low quality",
        "duration": 5,
        "aspect_ratio": "16:9",
        "model": "kling-3.0"
    }
)
task_id = response.json()["data"]["task_id"]

# 2. 輪詢狀態
while True:
    status = requests.get(
        f"{BASE_URL}/videos/text2video/{task_id}",
        headers={"Authorization": f"Bearer {API_KEY}"}
    ).json()
    if status["data"]["status"] == "completed":
        video_url = status["data"]["video_url"]
        break
    time.sleep(5)

print(f"Video ready: {video_url}")
```

**AI Director 多鏡頭 API:**
```python
response = requests.post(
    f"{BASE_URL}/videos/multi-shot",
    headers={
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json"
    },
    json={
        "model": "kling-3.0",
        "shots": [
            {
                "prompt": "Wide establishing shot of a coffee shop exterior",
                "duration": 3,
                "shot_type": "wide"
            },
            {
                "prompt": "Medium shot of barista making latte art",
                "duration": 4,
                "shot_type": "medium"
            },
            {
                "prompt": "Close-up of completed latte art, steam rising",
                "duration": 3,
                "shot_type": "close-up"
            }
        ],
        "aspect_ratio": "16:9",
        "character_consistency": True
    }
)
```

**cURL:**
```bash
curl -X POST "https://api.klingai.com/v1/videos/text2video" \
  -H "Authorization: Bearer $KLING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "A woman walks through a flower market at golden hour",
    "duration": 5,
    "aspect_ratio": "16:9",
    "model": "kling-3.0"
  }'
```

## 定價（截至 2026-07）

| 方案 | 價格 | 額度 |
|------|------|------|
| Free | $0 | 66 credits/日（約 6 支 720p 影片） |
| Standard | $8/月 | 660 credits/月 |
| Pro | $28/月 | 3,000 credits/月 |
| Premium | $68/月 | 8,000 credits/月 |
| API | 按使用量 | ~$0.014/秒（標準）至 $0.042/秒（專業） |

> 定價截至 2026-07，Kling 調價頻繁請以官網為準

## Prompt 撰寫技巧

### AI Director 分鏡最佳實踐

1. **每鏡頭獨立描述** — 使用獨立的 `Shot N (Xs, 景別):` 格式
2. **景別遞進** — 建議從 wide → medium → close-up 的敘事節奏
3. **角色描述一致** — 在每個鏡頭中重複角色核心特徵（衣物顏色、髮型）
4. **動作連續性** — 確保 Shot N 的結束動作可銜接 Shot N+1

### Lip Sync 技巧

1. 上傳清晰、單一說話者的音頻（建議 WAV/MP3，16kHz+）
2. 在 prompt 中描述說話者的情緒和環境
3. 避免背景音樂過強的音頻（會干擾口型同步）

### Motion Brush 使用

1. 使用生成的第一幀作為參考
2. 用筆刷標記需要移動的物體區域
3. 繪製運動箭頭指示移動方向和幅度
