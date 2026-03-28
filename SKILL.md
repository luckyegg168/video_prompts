---
name: ai-video-gen
description: >
  AI 影片生成工具的完整參考技能。涵蓋 Sora 2, Kling 3.0, Veo 3.1,
  Runway Gen-4, 即夢 AI / Seedance, Pika, Hailuo AI, Luma, Wan, Grok Aurora
  等平台的功能比較、API 用法、定價、prompt 撰寫指南與範例庫。
  當使用者提到任何 AI 影片生成、text-to-video、video generation、
  影片 prompt、Sora、Kling、Veo、Runway、Pika、影片製作、
  AI 短影音、AI 廣告影片等關鍵字時觸發此技能。
  也適用於使用者需要選擇影片生成平台、撰寫影片 prompt、
  比較影片 AI 工具、或需要 API 整合指引的場景。
---

# AI Video Generation Skill

> 版本：2026-Q3 ｜ 涵蓋 10 個平台 ｜ 繁體中文

---

## 如何使用此技能

| 你想做什麼 | 讀哪個檔案 |
|-----------|-----------|
| 快速比較所有平台 | `references/comparison-matrix.md` |
| 查看雷達圖評分數據 | `references/radar-scores.json` |
| 學習通用 prompt 寫法 | `references/prompt-templates.md` |
| 找電影風格 prompt | `references/prompt-examples-cinematic.md` |
| 找商業廣告 prompt | `references/prompt-examples-commercial.md` |
| 找社群短影音 prompt | `references/prompt-examples-social.md` |
| 同場景跨平台 prompt 對照 | `references/cross-platform-prompts.md` |
| 深入了解 Sora 2 | `references/platform-sora2.md` |
| 深入了解 Kling 3.0 | `references/platform-kling3.md` |
| 深入了解 Veo 3.1 | `references/platform-veo31.md` |
| 深入了解 Runway Gen-4 | `references/platform-runway-gen4.md` |
| 深入了解即夢 AI / Seedance | `references/platform-seedance.md` |
| 深入了解 Pika / Hailuo / Luma / Wan / Grok | `references/platform-others.md` |
| API 程式碼範例快查 | `references/api-quick-reference.md` |

---

## 快速選擇指南

根據需求選平台：

| 需求 | 推薦平台 | 原因 |
|------|---------|------|
| **最高畫質（4K）** | Veo 3.1 | 原生 4K，業界最高解析度 |
| **原生音訊 / 對白** | Veo 3.1 | 最佳原生音頻同步 + 對白生成 |
| **多鏡頭敘事分鏡** | Kling 3.0 | AI Director 最多 6 個鏡頭 |
| **風格化 / VFX** | Runway Gen-4.5 | Act-One 表情驅動 + 風格遷移 |
| **開源自部署** | Wan 2.1 | Apache 2.0，可商用、可微調 |
| **舞蹈 / 人體動態** | 即夢 AI | Seedance 人體動態最佳化 |
| **快速迭代探索** | Pika 2.5 / Luma | 介面簡單、生成快速 |
| **說話頭像** | Pika 2.5 | Pikaformance 嘴型同步 |
| **免費大量使用** | Hailuo AI | 免費額度最大方 |
| **精細鏡頭控制** | Luma Ray3.14 | 攝影機路徑控制精確 |
| **最長影片** | Runway Gen-4 | 最長 40 秒 |
| **中文 prompt** | 即夢 AI / Kling | 對中文理解力最佳 |
| **抖音/TikTok 整合** | 即夢 AI | 與剪映無縫銜接 |
| **API 企業整合** | Veo 3.1 (Vertex) / Kling | API 最成熟穩定 |

---

## 通用 Prompt 黃金公式

```
[Subject 主體] + [Action 動作] + [Camera 鏡頭] + [Lighting 光線] + [Style 風格] + [Audio 音訊]
```

### 範例

```
"A young woman in a flowing white dress walks through a field of
sunflowers. Slow tracking shot following her. Golden hour side lighting
with lens flare. Cinematic film grain, shallow depth of field.
Gentle breeze rustling leaves, distant birdsong."
```

### 核心技巧

1. **具體 > 抽象** — 「紅色 Nike 跑鞋」比「一雙鞋」好
2. **分離描述層** — 主體、動作、鏡頭、光線、風格分開寫
3. **標明鏡頭運動** — tracking, dolly, crane, pan, tilt, zoom
4. **指定光線條件** — golden hour, blue hour, neon, overcast
5. **加入音訊線索**（支援的平台）— ambient rain, footsteps, dialogue
6. **避免否定語句** — 「no blur」效果差，用「sharp focus」替代

> 完整詞彙表與 7 大類模板 → `references/prompt-templates.md`

---

## 平台狀態速查（截至 2026-07）

| 平台 | 狀態 | 最新模型 | 亮點功能 | Max |
|------|------|---------|---------|-----|
| Sora 2 | ⚠️ 已停用 | Sora 2 | 物理模擬 | — |
| Kling 3.0 | ✅ 活躍 | Kling 3.0 | AI Director 6-shot | 2min |
| Veo 3.1 | ✅ 活躍 | Veo 3.1 | 4K + 原生音訊 | 8s |
| Runway Gen-4 | ✅ 活躍 | Gen-4.5 Turbo | Act-One + 風格遷移 | 40s |
| 即夢 AI | ✅ 活躍 | Seedance 1.0 | 舞蹈動態 + 剪映整合 | 10s |
| Pika | ✅ 活躍 | Pika 2.5 | Pikaformance + Pikaudio | 10s |
| Hailuo AI | ✅ 活躍 | Hailuo 2.3 | Director Mode + 免費 | 8s |
| Luma | ✅ 活躍 | Ray3.14 | 精細鏡頭控制 | 20s |
| Wan 2.1 | ✅ 活躍 | Wan 2.1 | 開源 Apache 2.0 | 5s |
| Grok | 🔸 發展中 | Aurora | X 整合（主要圖片） | — |

---

## API 整合入門

所有平台都遵循類似的非同步模式：

```
POST /generate → task_id → GET /task/{id} → (poll) → video_url
```

### Kling 3.0（最小範例）

```python
import requests
resp = requests.post("https://api.klingai.com/v1/videos/text2video",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={"model": "kling-v3", "prompt": "your prompt", "duration": 5})
task_id = resp.json()["data"]["task_id"]
```

### Veo 3.1（最小範例）

```python
from google import genai
client = genai.Client(api_key="YOUR_KEY")
op = client.models.generate_videos(
    model="veo-3.1-generate-preview",
    prompt="your prompt")
```

### Runway Gen-4（最小範例）

```python
import requests
resp = requests.post("https://api.dev.runwayml.com/v1/text_to_video",
    headers={"Authorization": f"Bearer {API_SECRET}",
             "X-Runway-Version": "2024-11-06"},
    json={"model": "gen4_turbo", "promptText": "your prompt", "duration": 10})
```

> 完整程式碼（含輪詢、錯誤處理、Node.js/cURL）→ `references/api-quick-reference.md`

---

## ⚠️ 已停用 / 即將停用

### Sora 2（OpenAI）

- **2026-03**：Sora 網頁應用程式關閉
- **2026-09-24**：Sora API 完全停用
- **遷移建議**：
  - 物理模擬需求 → Kling 3.0 或 Veo 3.1
  - 一般 T2V 需求 → 任何活躍平台
  - OpenAI 生態系 → 等待 OpenAI 新影片方案

> 完整遷移表 → `references/platform-sora2.md`

---

## 定價概覽

| 平台 | 免費額度 | 入門方案 | API 計費 |
|------|---------|---------|---------|
| Kling 3.0 | 66 credits/日 | $8/月 | ~$0.084/s |
| Veo 3.1 | 有限 | — | ~$0.35/s (Vertex) |
| Runway | 125 credits | $12/月 | ~$0.05/s |
| 即夢 AI | 每日免費 | ~¥30/月 | 火山引擎計費 |
| Pika | 5 次/日 | $8/月 | 依 credits |
| Hailuo AI | 較大方 | — | ~$0.10/s |
| Luma | 有限 | $9.99/月 | 依 tier |
| Wan 2.1 | ∞（自架） | 免費開源 | 阿里雲按量 |

> 所有定價截至 2026-07，實際價格以各平台官網為準

---

## 深度資料索引

### 主要平台（個別檔案）

- **Sora 2** → `references/platform-sora2.md` — ⚠️ 已停用，含遷移指南
- **Kling 3.0** → `references/platform-kling3.md` — AI Director、Lip Sync、API
- **Veo 3.1** → `references/platform-veo31.md` — 4K、Ingredients、音訊、Vertex AI
- **Runway Gen-4** → `references/platform-runway-gen4.md` — Act-One、V2V、風格遷移
- **即夢 AI** → `references/platform-seedance.md` — 舞蹈、剪映整合、火山引擎

### 次要平台（合輯）

- **Pika / Hailuo / Luma / Wan / Grok** → `references/platform-others.md`

### Prompt 範例庫

- **通用模板與詞彙表** → `references/prompt-templates.md`
- **電影風格** → `references/prompt-examples-cinematic.md`（每平台 5+ 範例）
- **商業廣告** → `references/prompt-examples-commercial.md`（每平台 5+ 範例）
- **社群短影音** → `references/prompt-examples-social.md`（每平台 5+ 範例）
- **跨平台同場景對照** → `references/cross-platform-prompts.md`（4 組場景）

### 技術參考

- **API 快速參考** → `references/api-quick-reference.md`（8 個平台 code snippets）
- **能力雷達圖數據** → `references/radar-scores.json`（7 維度 × 10 平台）
- **比較矩陣** → `references/comparison-matrix.md`（完整 YAML profiles）
