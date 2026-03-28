# Video Generation Prompt Templates

> AI 影片生成通用 Prompt 結構模板與詞彙表

---

## Universal Prompt Structure（黃金公式）

```
[Subject] + [Action/Motion] + [Camera Movement] + [Lighting] + [Style] + [Audio Cues]
```

### 各元素說明

| 元素 | 說明 | 範例 |
|------|------|------|
| **Subject** | 主體（人物、物體、場景） | "A young woman in a red coat" |
| **Action/Motion** | 動作與運動 | "walking briskly through rain" |
| **Camera Movement** | 鏡頭運動 | "tracking shot, slowly dollying in" |
| **Lighting** | 光線與氛圍 | "golden hour, warm backlight" |
| **Style** | 視覺風格 | "cinematic, film grain, 24fps" |
| **Audio Cues** | 音效描述（支援平台） | "rain pattering, distant jazz music" |

---

## Camera Movement 詞彙表

### 基礎運動
| 英文 | 中文 | 效果 |
|------|------|------|
| tracking shot | 跟蹤鏡頭 | 攝影機跟隨主體平行移動 |
| dolly in / dolly out | 推軌推近 / 拉遠 | 攝影機向主體接近或遠離 |
| pan left / pan right | 水平搖攝 | 攝影機左右轉動 |
| tilt up / tilt down | 垂直搖攝 | 攝影機上下轉動 |
| zoom in / zoom out | 變焦推近 / 拉遠 | 光學或數位變焦 |
| crane shot | 升降鏡頭 | 攝影機垂直升降 |

### 進階運動
| 英文 | 中文 | 效果 |
|------|------|------|
| steadicam | 穩定器鏡頭 | 平滑手持跟蹤 |
| handheld | 手持鏡頭 | 略帶晃動的真實感 |
| aerial / drone shot | 空拍鏡頭 | 高空俯瞰 |
| dutch angle | 荷蘭角（傾斜） | 營造不安或動態感 |
| POV shot | 第一人稱視角 | 觀眾即主角 |
| whip pan | 快速搖攝 | 場景轉換、速度感 |
| rack focus | 焦點轉移 | 前後景切換焦點 |
| orbit / arc shot | 環繞鏡頭 | 繞主體旋轉 |
| push in | 緩推 | 緩慢接近主體，增加緊張感 |
| pull back / reveal | 拉遠揭示 | 從近景拉遠，揭示全貌 |

---

## Lighting 詞彙表

### 自然光
| 英文 | 中文 | 氛圍 |
|------|------|------|
| golden hour | 黃金時段 | 溫暖、浪漫、柔和 |
| blue hour | 藍色時刻 | 冷調、寧靜、神秘 |
| natural daylight | 自然日光 | 真實、清晰 |
| overcast diffused | 陰天漫射光 | 柔和、無硬影 |
| dappled sunlight | 斑駁陽光 | 透過樹葉的光影 |

### 人工光
| 英文 | 中文 | 氛圍 |
|------|------|------|
| high-key | 高調光 | 明亮、快樂、商業感 |
| low-key | 低調光 | 暗沉、戲劇性、膠片質感 |
| chiaroscuro | 明暗對比 | 強烈光影對比，藝術感 |
| rim lighting | 輪廓光 | 從後方勾勒主體輪廓 |
| volumetric fog | 體積霧光 | 光束穿透霧氣，大氣感 |
| neon glow | 霓虹光 | 賽博朋克、夜生活 |
| studio three-point | 三點光源 | 專業、商業拍攝標準 |
| backlit silhouette | 逆光剪影 | 戲劇性、神秘 |
| stage spotlight | 舞台聚光燈 | 表演、聚焦 |

---

## Style 詞彙表

### 影片風格
| 英文 | 中文 | 說明 |
|------|------|------|
| cinematic | 電影感 | 淺景深、寬銀幕比例、色彩分級 |
| photorealistic | 照片寫實 | 如實拍般真實 |
| documentary | 紀錄片 | 真實、觀察性 |
| film noir | 黑色電影 | 高對比、暗影、偵探敘事 |
| commercial | 商業廣告 | 明亮、乾淨、產品導向 |
| music video | MV 風格 | 動態、節奏、色彩飽和 |

### 動畫 / 藝術風格
| 英文 | 中文 | 說明 |
|------|------|------|
| anime | 動漫 | 日式動畫風格 |
| watercolor | 水彩 | 柔和、流動、手繪感 |
| stop-motion | 定格動畫 | 手工模型逐幀動畫 |
| 3D render | 3D 渲染 | 乾淨的數位 3D |
| pixel art | 像素藝術 | 復古遊戲風格 |
| cyberpunk | 賽博朋克 | 霓虹、高科技低生活 |
| vintage 8mm | 復古 8mm | 顆粒、褪色、懷舊 |
| VHS aesthetic | VHS 美學 | 掃描線、噪點、80s 氛圍 |

---

## Aspect Ratio 速查

| 比例 | 用途 | 平台支援 |
|------|------|---------|
| 16:9 | 橫式（YouTube、電影） | 所有平台 |
| 9:16 | 直式（Reels、TikTok、Shorts） | 大部分平台 |
| 1:1 | 正方形（Instagram feed） | 大部分平台 |
| 21:9 | 超寬（電影院） | Veo、Runway、Sora |
| 4:3 | 傳統比例（復古感） | 部分平台 |

---

## Template Categories

### 1. Cinematic / Film（電影感）

**通用模板：**
```
[Cinematic opening/establishing shot] of [subject description].
[Camera movement] captures [action/emotion].
[Lighting description]. [Color grading/film style].
Shallow depth of field, 24fps, anamorphic lens flare.
```

**範例：**
```
Cinematic tracking shot of a lone figure walking through an abandoned 
cathedral. Volumetric light streams through stained glass windows casting 
colorful patterns on the dusty floor. Slow dolly in. Chiaroscuro lighting, 
desaturated teal and orange color grading, film grain. 24fps cinematic look.
```

---

### 2. Product Advertisement（產品廣告）

**通用模板：**
```
[Product] in [setting/background]. [Camera movement reveals product].
[Lighting: studio/natural]. Clean, high-key commercial look.
[Product action/feature highlight]. [CTA or tagline moment].
```

**範例：**
```
A sleek matte black smartwatch slowly rotating on a dark marble surface.
Gentle orbit shot. Studio rim lighting with subtle blue accent glow.
Water droplets fall onto the watch face showing its waterproof feature.
Crisp, clean, premium commercial aesthetic. 4K macro detail.
```

---

### 3. Social Media Short-form（社群短影音）

**通用模板：**
```
[Hook action in first 2 seconds]. [Subject] doing [trending/relatable action].
[Quick cuts or dynamic camera]. Bright, saturated colors.
9:16 vertical. [Music/sound cue if supported]. High energy, fast-paced.
```

**範例：**
```
POV: You open a mystery box. Hands unboxing a glowing package on a desk.
Quick zoom into the product reveal. Bright natural lighting, saturated colors.
9:16 vertical format. Upbeat electronic music. Fast cuts, 2-second transitions.
```

---

### 4. Educational / Explainer（教育說明）

**通用模板：**
```
[Visual metaphor or diagram animation] explaining [concept].
Clean background (white/soft gradient). Smooth transitions.
[Infographic-style elements appearing]. Clear, professional, accessible.
```

---

### 5. Character Animation（角色動畫）

**通用模板：**
```
[Character description: appearance, clothing, expression].
[Character performs action] in [setting]. [Camera follows character].
[Emotional tone]. Consistent character design throughout.
```

---

### 6. Nature / Landscape（自然風景）

**通用模板：**
```
[Time of day/season] [landscape type]. [Natural phenomenon/weather].
[Aerial/crane/timelapse camera movement]. Vast, immersive scale.
[Lighting: golden hour/dramatic clouds/aurora]. 
Photorealistic, National Geographic quality.
```

---

### 7. Abstract / Artistic（抽象藝術）

**通用模板：**
```
[Abstract concept: time, emotion, music visualization].
[Flowing/morphing/fractal visual elements]. [Color palette].
[Camera moves through the abstract space]. Dreamlike, surreal atmosphere.
```

---

## Prompt 撰寫技巧

### Do's ✅
1. **具體描述** — "a 25-year-old woman with short black bob hair" 優於 "a woman"
2. **分層結構** — 先主體，再動作，再環境，再風格
3. **使用電影術語** — "dolly in", "rack focus" 比 "camera moves closer" 更精確
4. **指定情緒** — "melancholic", "tense", "serene" 幫助 AI 理解調性
5. **包含音訊線索**（支援平台）— "sound of rain", "jazz piano in the background"

### Don'ts ❌
1. **不要過度堆砌** — 20+ 個形容詞反而讓模型困惑
2. **不要矛盾指令** — "fast action, slow motion" 會造成衝突
3. **不要忽略比例** — 未指定 aspect ratio 通常預設 16:9
4. **不要期望完美文字** — 大部分模型的影片內文字渲染仍不穩定（Wan 2.1 除外）
5. **不要描述剪輯** — 單段生成就是單鏡頭，多鏡頭用 Kling AI Director 或 Pikaframes
