# Platform Deep Dive: 即夢 AI / Seedance（ByteDance / 字節跳動）

> 截至 2026-07  
> 官網：https://jimeng.jianying.com（國際版 dreamina.capcut.com）
> ⚠️ 注意：seedance.ai 是社群平台，非字節官方。正式產品名稱為「即夢 AI」

---

## 基本資訊

```yaml
platform:
  name: 即夢 AI (Seedance)
  provider: ByteDance（字節跳動）
  latest_model: Seedance 1.0 / PixelDance
  release_date: 2025-Q3 (公開版)
  status: active
  origin: 中國
  integration: 與剪映（CapCut）深度整合
```

## 功能能力

```yaml
capabilities:
  text_to_video: true
  image_to_video: true
  video_to_video: false
  native_audio: false          # 無原生音訊（依賴剪映後製）
  lip_sync: false
  multi_shot: false
  character_consistency: true   # 角色參考功能
  max_resolution: "1080p"
  max_fps: 24
  max_duration_seconds: 10
  vertical_video: true         # 9:16 原生支援
  text_rendering: "中等"
  aspect_ratios: ["16:9", "9:16", "1:1"]
  
  unique_features:
    capcut_integration: true     # 與剪映無縫銜接
    dance_generation: true       # 舞蹈動作生成特別出色
    character_reference: true    # 上傳角色圖維持一致
    chinese_prompt: true         # 中文 prompt 支援佳
```

## 核心優勢

1. **人體動態最佳化** — 尤其舞蹈、運動、人體動作的物理表現業界頂尖（「Seedance」之名由來）
2. **剪映/CapCut 整合** — 生成後直接在剪映內編輯、加特效、加字幕，工作流程最短
3. **中文 prompt 友善** — 對中文描述的理解力優於多數競品
4. **免費額度相對大方** — ByteDance 燒錢策略，免費額度在中國市場頗具競爭力
5. **角色一致性** — 上傳角色參考圖後跨場景一致性不錯

## 主要限制

1. **平台聚焦中國市場** — 國際版功能可能有延遲推出
2. **最長 10 秒** — 單次生成時長中等
3. **無原生音訊** — 需透過剪映後製
4. **API 尚未完全公開** — 主要透過火山引擎（Volcengine）提供

## 最適場景

- **舞蹈/運動影片** — 人體動態特別優秀
- **抖音/TikTok 短影音** — 與剪映整合的天然優勢
- **中文內容創作** — 中文 prompt 理解力佳
- **快速社群素材** — 免費額度 + 快速生成

## API 細節

```yaml
api:
  available: true  # 透過火山引擎
  endpoint: "火山引擎（Volcengine）API"
  international: "dreamina.capcut.com（功能有限）"
  sdk_languages: ["Python", "REST"]
  auth_method: "API Key (Volcengine)"
  async_generation: true
  note: "API 主要面向國內開發者，國際版 API 尚不完全"
```

### API 範例（火山引擎）

```python
# 透過火山引擎 SDK（中國地區）
import volcengine

# 初始化
client = volcengine.Client(
    access_key="YOUR_ACCESS_KEY",
    secret_key="YOUR_SECRET_KEY",
    region="cn-north-1"
)

# 文字轉影片
response = client.video_generation.create(
    model="seedance-1.0",
    prompt="一位女舞者在城市天台上跳現代舞，夕陽餘暉照射",
    duration=5,
    aspect_ratio="9:16"
)

task_id = response["task_id"]
# 輪詢取回影片...
```

**CapCut/剪映整合（無需程式碼）:**
1. 開啟剪映 → AI 功能 → 即夢 AI 影片生成
2. 輸入文字描述或上傳圖片
3. 選擇風格、時長、比例
4. 生成後直接在剪映時間軸上編輯

## 定價（截至 2026-07）

| 方案 | 價格 | 額度 |
|------|------|------|
| 免費 | ¥0 | 每日有限免費生成 |
| VIP | ~¥30/月 | 更大額度 + 優先排隊 |
| 企業 API | 依量計價 | 透過火山引擎定價 |

> 定價以人民幣計，國際版(CapCut)定價可能不同  
> 截至 2026-07

## Prompt 撰寫技巧

### 中文 prompt 技巧

即夢 AI 對中文的理解力特別好，可以直接用中文：

```
"一位年輕女子穿著飄逸的白色長裙，在大片向日葵花田中旋轉。
 金色陽光從側面照射，裙擺隨風飛揚。
 鏡頭環繞她緩慢旋轉。電影感，唯美。"
```

### 舞蹈/動態場景最佳化

```
# 善用具體舞蹈描述
"Hip-hop dancer performs a complex footwork sequence on a reflective 
 floor. Sharp, precise movements. Urban studio with neon lights. 
 8-count choreography visible."

# 中文版
"一位嘻哈舞者在反光地板上表演複雜的腳步動作。
 動作乾脆利落。城市風格的霓虹燈練舞室。"
```

### 剪映工作流程建議

1. **即夢生成底片** → 在剪映中加入
2. **音樂同步** → 使用剪映的音樂節拍同步功能
3. **字幕和貼紙** → 剪映模板豐富
4. **多段拼接** → 生成多段不同鏡頭，在剪映中組合
5. **特效疊加** → 剪映的濾鏡和特效進一步提升
