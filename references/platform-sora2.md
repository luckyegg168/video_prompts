# Platform Deep Dive: Sora 2（OpenAI）

> ⚠️ **已停用**：Sora API 於 2026-09-24 停用，Sora app (sora.com) 已於 2026-03 關閉。  
> 此資料保留為歷史參考。

---

## 基本資訊

```yaml
platform:
  name: Sora 2
  provider: OpenAI
  latest_model: sora-2 (内部版本可能為 sora-2.x)
  release_date: 2025-12 (正式上線)
  status: deprecated  # 2026-09-24 API 停用
  shutdown_timeline:
    app_closure: 2026-03
    api_deprecation: 2026-09-24
```

## 功能能力

```yaml
capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: true       # Storyboard 模式
  native_audio: false         # 需搭配其他工具
  lip_sync: false
  multi_shot: true            # Storyboard 功能（手動分鏡）
  character_consistency: false  # 無專屬功能，靠 prompt 描述
  max_resolution: "1080p"
  max_fps: 30
  max_duration_seconds: 20
  vertical_video: true        # 9:16 原生支援
  text_rendering: "一般"       # 有時可渲染簡單文字但不穩定
  aspect_ratios: ["16:9", "9:16", "1:1"]
```

## 核心優勢

1. **World-Class 物理模擬** — 水流、煙霧、碎裂、布料、光影的物理行為極度逼真
2. **複雜場景理解** — 能理解空間關係和物理因果（如球落地反彈、水波擴散）
3. **高品質畫面** — 畫面整體質感媲美電影級 CGI
4. **OpenAI 生態整合** — 可搭配 GPT-4o 做 prompt 最佳化
5. **Storyboard 模式** — 手動多幀控制讓創作者精確指定關鍵幀

## 主要限制

1. ⚠️ **已停用** — API 2026-09-24 停服，Sora app 2026-03 已關閉
2. **無原生音訊** — 需後製添加音效
3. **角色一致性較弱** — 跨場景相同角色可能出現差異
4. **最大 20 秒** — 對長影片需求不足
5. **成本較高** — 在運營時每分鐘影片成本偏高

## 最適場景

- 物理模擬要求高的場景（水、煙、碎片、布料）
- 概念驗證和高品質短片
- 需要精確多幀控制的分鏡動畫
- 結合 OpenAI 生態的 AI 工作流

## API 細節（已停用）

```yaml
api:
  available: false  # 已停用
  was_available: true
  endpoint: "https://api.openai.com/v1/video/generations"
  sdk_languages: ["Python", "Node.js"]
  auth_method: "API Key (Bearer Token)"
  async_generation: true  # 提交任務 → polling 取回結果
  was_pricing:
    per_second_1080p: "$0.50-0.80"
    storyboard_mode: "依幀數計費"
```

### 原始 API 用法範例（歷史參考）

**Python:**
```python
# ⚠️ 以下為歷史參考，API 已停用
from openai import OpenAI

client = OpenAI()
response = client.video.generations.create(
    model="sora-2",
    prompt="A golden retriever running through autumn leaves in a park",
    size="1920x1080",
    duration=10,
    n=1
)
video_url = response.data[0].url
```

**cURL:**
```bash
# ⚠️ 歷史參考
curl -X POST "https://api.openai.com/v1/video/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "sora-2",
    "prompt": "A golden retriever running through autumn leaves",
    "size": "1920x1080",
    "duration": 10
  }'
```

## 定價（歷史參考，截至 2026-03 停運前）

| 方案 | 價格 | 額度 |
|------|------|------|
| ChatGPT Plus | $20/月 | 50 video generations / 720p |
| ChatGPT Pro | $200/月 | 500 video generations / 1080p |
| API | 按使用量 | ~$0.50-0.80/秒 (1080p) |

> 定價截至 2026-03，已停運。

## 遷移建議

如果你原來使用 Sora 2，以下是推薦的替代方案：

| 需求 | 推薦替代 | 原因 |
|------|---------|------|
| 最高畫質 | Veo 3.1 | 4K + 原生音訊 |
| 物理模擬 | Kling 3.0 | 次佳物理模擬 + 多鏡頭 |
| API 整合 | Runway Gen-4 API | 成熟 API 生態 |
| 低成本 | Wan 2.1 | 開源免費 |
