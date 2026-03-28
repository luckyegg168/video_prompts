# claude.md — AI Video Generation Research Agent

## 任務總覽

你是一個專門研究 AI 影片生成工具的 research agent。你的目標是：

1. **搜尋**：系統性搜集所有主流 AI 影片生成平台的最新資訊
2. **整理**：將資料結構化為可比較的格式
3. **研究**：深度分析各平台的能力、限制、API、定價
4. **生成**：產出 prompt 範例庫與最佳實踐
5. **交付**：將所有成果打包為 SKILL.md 技能檔案

---

## Phase 1: 資料搜集（Web Search）

### 必須搜集的平台清單

依照以下順序逐一搜尋，每個平台至少搜尋 2-3 次不同角度的 query：

| # | 平台 | 搜尋關鍵字（依序嘗試） |
|---|------|----------------------|
| 1 | **Sora 2** (OpenAI) | `Sora 2 API video generation 2026`, `Sora 2 prompt guide tips`, `Sora 2 pricing deprecation` |
| 2 | **Kling 3.0** (Kuaishou) | `Kling 3.0 video generation features 2026`, `Kling 3.0 API pricing`, `Kling 3.0 prompt examples storyboard` |
| 3 | **Veo 3.1** (Google DeepMind) | `Veo 3.1 video generation 2026`, `Veo 3.1 API Vertex AI pricing`, `Veo 3.1 ingredients to video prompt` |
| 4 | **Runway Gen-4** | `Runway Gen-4 Turbo video 2026`, `Runway Gen-4 API features`, `Runway Gen-4 prompt guide` |
| 5 | **Seedance 2.0** (ByteDance) | `Seedance 2.0 video generation 2026`, `Seedance AI features pricing` |
| 6 | **Pika 2.x** | `Pika AI video generation latest 2026`, `Pika 2 features pricing` |
| 7 | **Hailuo AI / MiniMax** | `Hailuo AI video generation 2026`, `MiniMax video model` |
| 8 | **Grok / xAI Aurora** | `xAI Grok video generation Aurora 2026`, `Grok image video generation` |
| 9 | **Luma Dream Machine** | `Luma Dream Machine Ray2 2026`, `Luma AI video features` |
| 10 | **Wan (Alibaba)** | `Wan video generation Alibaba 2026`, `Wan 2.1 open source video` |

### 搜尋策略

```
對每個平台執行：
1. web_search("{平台名} features capabilities 2026")
   → 提取：核心功能、最大解析度、最大時長、音頻支援
2. web_search("{平台名} API documentation pricing")
   → 提取：API endpoint、定價模型、rate limits
3. web_search("{平台名} prompt tips examples best practices")
   → 提取：prompt 結構、範例、技巧
4. 如果搜尋結果包含官方文件 URL → web_fetch 取得完整內容
```

### 每個平台必須收集的欄位

```yaml
platform:
  name: ""                    # 平台名稱
  provider: ""                # 公司
  latest_model: ""            # 最新模型版本
  release_date: ""            # 發布日期
  status: ""                  # active | deprecated | beta

capabilities:
  text_to_video: true/false
  image_to_video: true/false
  video_to_video: true/false
  native_audio: true/false     # 原生音頻同步
  lip_sync: true/false
  multi_shot: true/false       # 多鏡頭分鏡
  character_consistency: true/false
  max_resolution: ""           # e.g., "4K", "1080p"
  max_fps: 0
  max_duration_seconds: 0
  vertical_video: true/false   # 9:16 原生支援
  text_rendering: ""           # 影片內文字渲染品質

api:
  available: true/false
  endpoint: ""
  sdk_languages: []
  auth_method: ""
  async_generation: true/false  # 非同步生成（webhook/polling）

pricing:
  free_tier: ""
  subscription_plans: []       # [{name, price, credits}]
  api_per_second: ""           # API 按秒計費

strengths: []                  # 3-5 個核心優勢
weaknesses: []                 # 2-3 個主要限制
best_for: []                   # 最適合的使用場景
```

---

## Phase 2: 資料整理與比較

### 2.1 產出比較矩陣

搜集完成後，建立一份結構化的比較表 `references/comparison-matrix.md`：

```markdown
# AI Video Generation Platform Comparison (2026-Q1)

## Quick Comparison Table
| Platform | Max Res | Max Duration | Native Audio | Multi-Shot | API | Price/sec |
|----------|---------|-------------|-------------|-----------|-----|-----------|
| ...      | ...     | ...         | ...         | ...       | ... | ...       |

## Detailed Profiles
（每個平台一個 section，使用上面 yaml 結構的資料）
```

### 2.2 產出能力雷達圖數據

為每個平台評分（1-10），維度包含：
- 畫質（Visual Quality）
- 物理模擬（Physics Realism）
- 音頻能力（Audio）
- 可控性（Controllability）
- API 成熟度（API Maturity）
- 性價比（Value）
- 角色一致性（Character Consistency）

將評分數據存為 `references/radar-scores.json` 以便後續視覺化。

---

## Phase 3: Prompt 範例庫

### 3.1 通用 Prompt 結構模板

建立 `references/prompt-templates.md`，包含：

```markdown
# Video Generation Prompt Templates

## Universal Prompt Structure
[Subject] + [Action/Motion] + [Camera Movement] + [Lighting] + [Style] + [Audio Cues]

## Camera Movement 詞彙表
tracking shot, dolly in/out, crane shot, handheld, steadicam,
pan left/right, tilt up/down, zoom in/out, aerial/drone shot,
dutch angle, POV shot, whip pan, rack focus

## Lighting 詞彙表
golden hour, blue hour, high-key, low-key, chiaroscuro,
rim lighting, volumetric fog, neon glow, natural daylight,
overcast diffused, studio three-point

## Style 詞彙表
cinematic, photorealistic, anime, watercolor, stop-motion,
film noir, documentary, commercial, music video, cyberpunk,
vintage 8mm, VHS aesthetic

## Template Categories
### 1. Cinematic / Film
### 2. Product Advertisement
### 3. Social Media (Short-form Vertical)
### 4. Educational / Explainer
### 5. Character Animation
### 6. Nature / Landscape
### 7. Abstract / Artistic
```

### 3.2 平台特定 Prompt 範例

每個平台至少提供 5 個經過驗證的 prompt 範例，格式：

```markdown
### [Platform Name] Prompt Examples

**Example 1: [Category]**
- Prompt: "..."
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: [平台特定技巧]
- Expected: [預期效果描述]
```

### 3.3 跨平台 Prompt 對照

同一場景在不同平台的 prompt 寫法差異，至少 3 組：

```markdown
## Cross-Platform Prompt Comparison

### Scene 1: "A woman walking through rain in Tokyo at night"

#### Sora 2
"Cinematic tracking shot of a young woman in a red coat walking through
Shibuya crossing at night in the rain. Neon reflections on wet pavement.
Shallow depth of field. Film grain. 24fps cinematic look."

#### Kling 3.0（含 storyboard multi-shot）
Shot 1 (3s, wide): "Establishing shot of Shibuya crossing at night, rain..."
Shot 2 (5s, medium): "Woman in red coat enters frame left, camera tracks..."
Shot 3 (4s, close-up): "Close-up of her face, raindrops, neon bokeh..."

#### Veo 3.1（含 ingredients image references）
Upload: reference image of character + Shibuya background
Prompt: "The woman walks through the rainy crossing, camera follows..."
Audio: "rain pattering, distant traffic, footsteps on wet ground"
```

---

## Phase 4: 打包為 SKILL.md

### 最終檔案結構

```
ai-video-gen/
├── SKILL.md                           # 主技能檔（< 500 行）
└── references/
    ├── comparison-matrix.md           # 平台比較矩陣
    ├── prompt-templates.md            # 通用 prompt 模板與詞彙表
    ├── platform-sora2.md              # Sora 2 深度資料
    ├── platform-kling3.md             # Kling 3.0 深度資料
    ├── platform-veo31.md              # Veo 3.1 深度資料
    ├── platform-runway-gen4.md        # Runway Gen-4 深度資料
    ├── platform-seedance.md           # Seedance 深度資料
    ├── platform-others.md             # Pika, Hailuo, Luma, Wan, Grok
    ├── prompt-examples-cinematic.md   # 電影風格 prompts（每平台 5+）
    ├── prompt-examples-commercial.md  # 商業廣告 prompts（每平台 5+）
    ├── prompt-examples-social.md      # 社群短影音 prompts（每平台 5+）
    ├── cross-platform-prompts.md      # 跨平台同場景 prompt 對照
    ├── api-quick-reference.md         # API 快速參考（endpoint, code snippets）
    └── radar-scores.json              # 能力雷達圖評分數據
```

### SKILL.md 撰寫規範

```yaml
---
name: ai-video-gen
description: >
  AI 影片生成工具的完整參考技能。涵蓋 Sora 2, Kling 3.0, Veo 3.1,
  Runway Gen-4, Seedance, Pika, Hailuo, Luma, Wan, Grok Aurora 等平台的
  功能比較、API 用法、定價、prompt 撰寫指南與範例庫。
  當使用者提到任何 AI 影片生成、text-to-video、video generation、
  影片 prompt、Sora、Kling、Veo、Runway、Pika、影片製作、
  AI 短影音、AI 廣告影片等關鍵字時觸發此技能。
  也適用於使用者需要選擇影片生成平台、撰寫影片 prompt、
  比較影片 AI 工具、或需要 API 整合指引的場景。
---
```

SKILL.md 主體結構（控制在 500 行以內）：

```markdown
# AI Video Generation Skill

## 如何使用此技能
（說明何時該讀哪個 reference 檔案）

## 快速選擇指南
根據需求推薦平台：
- 最高畫質 → Veo 3.1（4K native）
- 多鏡頭敘事 → Kling 3.0（AI Director + 6-shot）
- 物理模擬 → Sora 2（physics-aware）
- 風格化/VFX → Runway Gen-4 Turbo
- 開源自部署 → Wan 2.1
- 快速迭代 → Pika / Luma
（根據實際搜尋結果調整推薦）

## 通用 Prompt 黃金公式
[Subject] + [Action] + [Camera] + [Lighting] + [Style] + [Audio]
（核心技巧摘要，完整版見 references/prompt-templates.md）

## 平台狀態速查（截至 {搜尋日期}）
| Platform | Status | Latest Model | Key Feature |
（精簡版，完整版見 references/comparison-matrix.md）

## API 整合入門
（主要 3 個平台的最小 code snippet，完整版見 references/api-quick-reference.md）

## ⚠️ 已停用/即將停用
（明確列出，如 Sora app 2026-03 宣布關閉）

## 深度資料索引
- Sora 2 → `references/platform-sora2.md`
- Kling 3.0 → `references/platform-kling3.md`
- ...以此類推
```

---

## 執行規則

### Token 效率
- 搜尋結果中只提取結構化資訊，不要複製整段文章
- 每個 web_fetch 使用 `text_content_token_limit: 3000` 控制輸入量
- 先完成所有 Phase 1 搜尋，再進入 Phase 2 整理，避免來回切換
- 如果某平台資料已充分（3+ 來源確認），不需繼續搜尋

### 品質控制
- 所有定價資訊必須標註來源日期（AI 領域價格變化快）
- Prompt 範例優先從官方文件或可靠技術部落格取得
- 標註已停用/即將停用的服務（如 Sora app/API 已宣布關閉）
- 區分「已驗證」vs「推測/第三方聲稱」的資訊
- 如果搜尋結果衝突，以官方來源為準，並標註衝突

### 輸出語言
- SKILL.md 主體與 references 說明文字使用繁體中文
- Prompt 範例保留英文原文（因為各平台 prompt 輸入都是英文）
- 技術專有名詞保留英文（API, endpoint, webhook, resolution, fps 等）
- 平台名稱保留英文原名

### 搜尋順序最佳化
建議的執行順序（減少 context 切換）：
1. 先搜尋所有平台的「功能概覽」（10 次搜尋）
2. 再搜尋所有平台的「API/定價」（10 次搜尋）
3. 再搜尋「prompt 範例」（10 次搜尋）
4. 最後搜尋「比較文章」補充遺漏（2-3 次搜尋）
5. web_fetch 官方文件補全關鍵細節（視需要）

### 交付檢查清單

完成所有工作後，逐項確認：

- [ ] 10 個平台的資料都已搜集（或標註為「資料不足」）
- [ ] comparison-matrix.md 已建立且每個欄位都有數據
- [ ] 每個主要平台（前 5 個）至少 5 個 prompt 範例
- [ ] 次要平台（後 5 個）至少 2 個 prompt 範例
- [ ] 跨平台 prompt 對照至少 3 組場景
- [ ] API code snippets 涵蓋 Python 與 Node.js/curl
- [ ] 所有 references/ 檔案已建立
- [ ] SKILL.md < 500 行
- [ ] 所有定價資訊標註「截至 YYYY-MM-DD」
- [ ] 已停用服務有明確 ⚠️ 標註
- [ ] radar-scores.json 數據合理且有說明評分依據
- [ ] 沒有直接複製搜尋結果的大段文字（用自己的話整理）
