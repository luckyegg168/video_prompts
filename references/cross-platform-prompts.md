# Cross-Platform Prompt Comparison — 跨平台同場景 Prompt 對照

> 同一場景在不同平台的 prompt 撰寫差異對照  
> 每組場景展示各平台的最佳化寫法與平台特色發揮

---

## Scene 1: 「一位女子雨夜穿越東京澀谷十字路口」

### Sora 2
```
Cinematic tracking shot of a young East Asian woman in a red trench coat
walking through Shibuya crossing at night in heavy rain. Neon signs
(Japanese text) reflect on the wet pavement in streaks of pink, blue, and 
gold. Shallow depth of field with bokeh from city lights. She holds a 
transparent umbrella. Camera dollies alongside her at shoulder height. 
Film grain, 24fps cinematic look. Sound of rain, distant traffic, 
footsteps on wet asphalt.
```
- **平台優勢**：物理模擬（雨水反射、水花飛濺）自然逼真
- **注意事項**：⚠️ Sora 2 已於 2026-09 停用
- Settings: 1080p, 10s, 16:9, audio=enabled

### Kling 3.0（AI Director 多鏡頭分鏡）
```
Shot 1 (3s, wide establishing): "Night aerial view of Shibuya crossing in
  heavy rain. Thousands of umbrellas, neon reflections on wet road. Camera
  slowly descends from above."
Shot 2 (4s, medium tracking): "A woman in a red trench coat walks through
  the crowd holding a transparent umbrella. Camera tracks beside her at
  shoulder height. Rain streams down her umbrella. Neon reflections on
  her face."
Shot 3 (3s, close-up): "Close-up of her face through the transparent
  umbrella. Raindrops on the umbrella surface create natural bokeh.
  She looks slightly upward with a subtle smile. Neon colors wash
  across her features."
Shot 4 (2s, low angle): "Low angle shot of her red heels stepping through
  a puddle. Water splashes in slow motion. Neon lights reflected in the
  puddle surface."  
```
- **平台優勢**：4 鏡頭分鏡 → 敘事結構清晰；角色一致性跨鏡頭維持
- **注意事項**：每鏡頤分別指定「鏡頭語言」（wide, medium, close-up, low angle）
- Settings: 1080p, 12s total, 16:9, audio=enabled（支援原生雨聲）

### Veo 3.1（4K + 原生音訊）
```
A woman in a red trench coat walks through the rain at Shibuya crossing 
in Tokyo at night. She carries a clear umbrella as neon light from 
surrounding buildings reflects off the wet pavement. The camera follows 
her in a smooth tracking shot at eye level. Cinematic depth of field 
with bokeh from city lights. 4K resolution. 

Audio: Heavy rain pattering on umbrella and pavement, splash of footsteps
in puddles, muffled J-pop from a nearby store, distant crosswalk signal 
beeping, crowd murmur.
```
- **平台優勢**：4K 原生解析度 → 霓虹燈細節極致；原生音訊同步（自動生成雨聲環境音）
- **注意事項**：可額外上傳「角色參考圖 + 場景參考圖」作為 ingredients
- Settings: 4K, 8s, 16:9, audio=enabled

### Runway Gen-4.5（風格化 VFX）
```
A woman in an oversaturated red trench coat walks through Shibuya crossing
in a stylized, slightly surreal rain scene. Each raindrop catches neon 
light like tiny prisms. The wet ground acts as a perfect mirror reflecting 
the world above in hyper-real clarity. Camera tracks alongside her in a 
fluid Steadicam movement. Color grading: teal and orange cinematic look.
Anamorphic lens flare from headlights. Atmospheric fog adds depth layers.
```
- **平台優勢**：VFX 風格化強（超現實雨滴、完美鏡面反射、鏡頭光暈）
- **注意事項**：Gen-4.5 的 Act-One 可上傳人物照讓角色一致
- Settings: 1080p, 10s, 16:9

### Luma Ray3.14
```
A woman in a red coat walks through a rainy Shibuya crossing at night. 
Neon reflections on wet streets. Tracking shot. Cinematic rain scene.
Soft bokeh, warm and cool tones contrast.
```
- **平台優勢**：快速生成（迭代速度快）；提示詞精簡即可出好效果
- **注意事項**：Ray3.14 處理複雜場景需較短 prompt 反而效果更好
- Settings: 1080p, 5s, 16:9

### Wan 2.1（開源自部署）
```
A woman wearing a red trench coat walks through Shibuya crossing in 
Tokyo at night during heavy rain. Neon signs reflect on the wet ground. 
She holds a transparent umbrella. Tracking shot from the side. 
Cinematic, moody atmosphere. Rain details visible.
```
- **平台優勢**：開源免費、可自部署訓練 LoRA 確保風格一致
- **注意事項**：對複雜場景動態（人群+雨+反射）需使用 14B 版本
- Settings: 720p, 5s, 16:9

---

## Scene 2: 「一杯咖啡的拉花過程（產品廣告風格）」

### Sora 2
```
Extreme close-up of a barista pouring steamed milk into a ceramic cup of
espresso. The milk creates an intricate rosetta latte art pattern. Camera 
locked off, macro lens, slightly above. Warm café lighting, shallow depth
of field. The crema surface breaks as milk integrates. Steam rises gently.
Sound: milk steaming, gentle pouring, café ambience with soft jazz.
Product photography style, premium feel.
```
- **平台優勢**：液體物理模擬（牛奶注入咖啡的混合效果）
- Settings: 1080p, 8s, 1:1

### Kling 3.0（AI Director 多鏡頭）
```
Shot 1 (2s, close-up): "Espresso dripping from a portafilter into a white 
  cup. Rich brown crema forming on the surface. Macro detail."
Shot 2 (3s, overhead): "Barista's hands holding a stainless steel pitcher. 
  Steamed milk pours in a thin stream into the cup. Rosetta pattern
  starts forming."
Shot 3 (3s, close-up, slow-mo): "The final leaf of the rosetta is drawn.
  Milk and espresso create a perfect contrast. Camera slowly pulls back
  to reveal the completed art."
```
- **平台優勢**：多視角展示完整拉花過程，每鏡頭獨立最佳化
- Settings: 1080p, 8s total, 1:1, audio=enabled

### Veo 3.1
```
A skilled barista pours textured milk from a steel pitcher into a cup of
espresso, creating a detailed rosetta latte art design. Extreme close-up
overhead view. The milk integrates smoothly with the dark espresso as the 
pattern forms. Premium café setting with warm tungsten lighting. 4K macro 
detail showing individual bubbles in the crema.

Audio: Gentle sound of milk pouring into liquid, quiet café background, 
soft instrumental music.
```
- **平台優勢**：4K 微距 → 液面泡沫顆粒感清晰可見
- Settings: 4K, 8s, 1:1, audio=enabled

### Runway Gen-4.5
```
Hyper-stylized latte art pour. Steamed milk flows into espresso in extreme
slow motion, creating a rosetta with surreal precision. Each droplet of
milk is individually visible. The crema surface ripples outward like a 
pond. Tilt-shift effect makes the cup look miniature. Warm, golden café 
light with lens flare grazing the cup rim. Product hero shot energy.
```
- **平台優勢**：超風格化慢動作液體 → 廣告視覺衝擊力
- Settings: 1080p, 8s, 1:1

### Pika 2.5
```
Top-down shot of latte art being created. Milk pours into espresso cup.
Beautiful rosetta pattern. Clean, bright, café aesthetic.
```
- **Additions**：上傳品牌 logo → Pika 可自動融入場景
- **平台優勢**：快速低成本 → 適合 A/B test 多版本
- Settings: 1080p, 5s, 1:1

---

## Scene 3: 「一位跑者在城市日出中晨跑（運動品牌風格）」

### Sora 2
```
Tracking shot at ground level following a runner's feet hitting wet 
pavement at dawn. Puddle splashes catch the warm orange sunrise light. 
Camera rises gradually to reveal the full runner in athletic gear sprinting 
through empty city streets. Lens flare from the low sun. Long shadows 
stretch behind them. Breath visible in the cool morning air. Sound: 
rhythmic footsteps, steady breathing, distant city waking up. Nike-style 
commercial energy. 24fps.
```
- **平台優勢**：物理模擬（水花飛濺、晨霧氣息）+ 運鏡升降流暢
- Settings: 1080p, 10s, 16:9, audio=enabled

### Kling 3.0（AI Director 多鏡頭）
```
Shot 1 (2s, extreme low angle): "Runner's sneakers hit wet pavement. Slow-
  motion splash with sunrise backlight. Golden hour rim lighting on the 
  shoes."
Shot 2 (3s, drone tracking): "Aerial following the runner through empty 
  downtown streets at dawn. Long shadows stretch out. City skyline in 
  background with orange and pink sky."
Shot 3 (2s, medium, frontal): "Runner approaches camera head-on. 
  Determined expression. Sweat glistening. Camera holds position as they 
  run past."
Shot 4 (3s, wide, epic): "Runner silhouetted against the full sunrise on 
  a bridge. City skyline below. Inspirational, epic moment. Camera slowly 
  zooms in."
```
- **平台優勢**：4 鏡頭故事弧 — 從細節到宏觀 → 完整運動品牌廣告
- Settings: 1080p, 10s total, 16:9, audio=enabled

### Veo 3.1
```
A runner in sleek athletic gear sprints through empty city streets during 
golden hour sunrise. The camera tracks alongside at waist height in a 
smooth Steadicam movement. Morning dew on the ground catches sunlight. 
The runner's breath is visible in the cool air. Cinematic depth of field 
with the blurred city skyline in the background. 4K resolution captures 
every droplet of sweat and fabric texture.

Audio: Rhythmic footsteps on pavement, controlled breathing pattern, 
wind passing the mic, distant birds, subtle inspirational music building.
```
- **平台優勢**：4K 汗水和衣物紋理細節 + 原生音訊自動同步呼吸和腳步
- Settings: 4K, 8s, 16:9, audio=enabled

### Runway Gen-4.5
```
A runner bursts through a curtain of mist at sunrise on an empty boulevard.
They are backlit by the golden sun, creating a silhouette with rim-lit 
edges. Particles of dust and mist swirl in their wake. The camera flies 
alongside in impossibly smooth slow motion. Each stride freezes the moment —
water droplets suspended in air, fabric mid-ripple. Chromatic aberration 
on the sun flare. Filmic, aspirational, premium athletic brand energy.
```
- **平台優勢**：VFX 風格化（懸浮水珠、色差光暈）→ 超越真實廣告感
- Settings: 1080p, 10s, 16:9

### Hailuo AI 2.3
```
A runner jogging through a city park at sunrise. Golden light, morning 
mist. Tracking shot. Athletic, energetic, inspirational mood. 
Cinematic look.
```
- **平台優勢**：免費額度可用於快速概念驗證；S2V 模式吊起不同參考圖
- Settings: 768p, 5s, 16:9

---

## Scene 4: 「一隻柴犬在櫻花樹下等待主人」

### Sora 2
```
A Shiba Inu sits patiently under a cherry blossom tree in full bloom. 
Pink petals drift down around it. The dog tilts its head curiously as 
it watches something off-screen. Soft spring afternoon light. Shallow 
depth of field blurs the background where a park path and bench are 
visible. Camera is low, at the dog's eye level, slightly off-center.
The dog's fur ruffles slightly in a gentle breeze. Sound: birds chirping,
petals landing softly, distant children playing.
```
- **平台優勢**：動物毛髮物理模擬 + 花瓣飄落自然感
- Settings: 1080p, 8s, 16:9, audio=enabled

### Kling 3.0
```
Shot 1 (3s, wide): "A cherry blossom-lined path in a Japanese park. Pink 
  petals floating everywhere. A Shiba Inu sits at the base of the largest 
  tree, looking down the path expectantly."
Shot 2 (4s, medium): "Close on the Shiba Inu. It perks its ears, tilts 
  its head. Its tail starts wagging. Petals land on its orange and white 
  fur. Warm, soft light."
Shot 3 (3s, over-shoulder): "From behind the dog, we see a figure 
  approaching in the distance along the petal-covered path. The dog 
  stands up excitedly, tail wagging fast."
```
- **平台優勢**：3 鏡頭敘事弧完整（等待 → 發現 → 重逢）
- Settings: 1080p, 10s total, 16:9, audio=enabled

### Veo 3.1
```
A fluffy Shiba Inu sits beneath a cherry blossom tree in a serene Japanese
park during spring. Pink petals drift gently around it. The dog looks
attentively down a path, ears perked. A soft breeze rustles the blossoms.
Camera at the dog's eye level, soft focus background. Late afternoon 
golden light. 4K captures every strand of fur and petal detail.

Audio: Gentle breeze through leaves, petals brushing the ground softly,
a single bird singing, the dog panting quietly, distant park atmosphere.
```
- **平台優勢**：4K 毛髮 + 花瓣微觀細節；原生音訊的環境音極度沉浸
- Settings: 4K, 8s, 16:9, audio=enabled

### Wan 2.1（開源）
```
A Shiba Inu dog sitting under a cherry blossom tree. Pink petals falling
around it. The dog looks expectantly down a path. Soft spring light. 
Beautiful Japanese park setting. Cinematic, warm colors.
```
- **平台優勢**：開源免費 → 可無限迭代；可訓練 LoRA 固定狗的長相
- **注意事項**：中文 prompt 也有效 — `「櫻花樹下一隻柴犬安靜地等待，花瓣飄落」`
- Settings: 720p, 5s, 16:9

---

## 跨平台 Prompt 撰寫差異總結

| 要素 | Sora 2 | Kling 3.0 | Veo 3.1 | Runway Gen-4.5 | Pika 2.5 | 其他 |
|------|--------|-----------|---------|----------------|---------|------|
| **Prompt 長度** | 中長（100-150 字） | 長（每鏡頭 50-80 字） | 中等（80-120 字 + Audio 段） | 中長（風格化描述多） | 短（30-50 字即可） | 短-中 |
| **音訊描述** | 句尾添加 | 每鏡頭可加 | 獨立 Audio 段落 | 不支援原生音訊 | 不支援 | 視平台 |
| **鏡頭語言** | 內嵌 prompt | 每 Shot 獨立指定 | 內嵌 prompt | 內嵌 prompt | 簡略 | 簡略 |
| **風格化程度** | 寫實為主 | 寫實為主 | 寫實為主 | 可高度風格化 | 中等 | 視平台 |
| **最佳策略** | 詳細物理描述 | 分鏡思維 | 4K + Audio 分離 | VFX 美學描述 | 簡短 + 功能輔助 | 簡短精煉 |
| **獨特功能** | 物理模擬 | AI Director 多鏡頭 | Ingredients 參考圖 | Act-One 表情驅動 | Additions/Swaps | 各異 |
