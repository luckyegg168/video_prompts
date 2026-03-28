# Commercial Prompt Examples — 商業廣告

> 每個主要平台至少 5 個商業廣告風格 prompt 範例

---

## Sora 2（OpenAI）

**Example 1: Luxury Watch**
- Prompt: `"A premium Swiss watch rests on a polished black obsidian surface. Camera slowly dollies in to reveal intricate dial details. A single drop of water falls onto the crystal face and rolls off perfectly. Studio rim lighting with warm golden accents. Reflection visible on the surface. Ultra-premium, aspirational. Rolex-level commercial quality."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: Sora 2 的物理模擬讓水滴動態極自然
- Expected: 高端手錶廣告，水滴滑落展示防水性

**Example 2: Food Commercial**
- Prompt: `"Slow-motion pour of golden honey onto a stack of fluffy pancakes. Steam rises from the warm surface. Camera at table level, macro lens close-up. Each drop of honey catches studio light. Background: rustic wooden table, soft morning light through a kitchen window. Warm, appetizing, Instagram-worthy. Sound of honey dripping."`
- Settings: resolution=1080p, duration=8s, aspect=16:9, audio=enabled
- Tips: slow-motion + macro 組合；音訊自動生成蜂蜜滴落聲
- Expected: 食物廣告級鬆餅蜂蜜澆淋微距

**Example 3: Car Launch**
- Prompt: `"A sleek electric sports car drives along a coastal highway at golden hour. Camera mounted on a gimbal car rig at a low tracking angle. The sun reflects off the car's midnight blue metallic paint. Ocean waves crash against cliffs in the background. The car takes a sweeping curve with precision. Sound of electric motor hum and tire contact. Premium, aspirational automotive commercial."`
- Settings: resolution=1080p, duration=15s, aspect=21:9
- Tips: 超寬比例增強速度感；指定 "gimbal car rig" 取得穩定跟拍效果
- Expected: 電動跑車海岸公路追拍，金色光線

**Example 4: Skincare Product**
- Prompt: `"A dewy glass bottle of luxury serum rotates slowly on a mirrored surface. Macro camera reveals the golden liquid inside with suspended particles catching light. Soft botanical ingredients (rose petals, green tea leaves) float in slow-motion around the bottle. Clean white background with soft shadows. Premium beauty campaign aesthetic."`
- Settings: resolution=1080p, duration=10s, aspect=9:16
- Tips: 9:16 直式適合 Instagram Stories/Reels 投放
- Expected: 精華液瓶身旋轉，漂浮花瓣慢動作

**Example 5: Tech Product Unboxing**
- Prompt: `"Top-down shot of minimalist packaging being opened. Hands carefully lift the lid to reveal a new flagship smartphone. The phone's screen activates with a fluid animation. Camera then transitions to a hero shot of the phone at an angle. Clean desk setup background. Studio lighting, no harsh shadows. Apple-style product reveal."`
- Settings: resolution=1080p, duration=12s, aspect=16:9
- Tips: "top-down" + "hero shot" 產品攝影術語讓構圖更精確
- Expected: 產品開箱到英雄鏡頭展示

---

## Kling 3.0（Kuaishou）

**Example 1: Multi-Shot Product Story（AI Director）**
```
Shot 1 (3s, close-up): "Macro shot of coffee beans being poured from a 
  burlap sack. Warm side lighting catches the oily sheen on each bean."
Shot 2 (4s, medium): "Barista's hands carefully grinding beans in a manual 
  grinder. Sound of grinding. Steam rises from a nearby cup."
Shot 3 (3s, close-up): "Espresso slowly dripping into a white ceramic cup. 
  Rich crema forming on the surface. Camera at cup level."
Shot 4 (3s, medium-wide): "The completed latte art is revealed from above. 
  Customer's hands wrap around the warm cup. Brand logo visible on the cup. 
  Tagline: 'Crafted with passion.'"
```
- Settings: Total 13s, multi-shot, 1080p, 16:9
- Tips: AI Director 確保色溫和氛圍跨鏡頭一致
- Expected: 咖啡品牌四鏡頭故事廣告

**Example 2: Fashion E-commerce**
- Prompt: `"A model walks towards the camera on a clean white cyclorama background. She wears a summer floral dress that flows with her movement. Subtle wind effect. Camera at waist height, slow-motion 60fps. She makes a playful spin showing the dress from all angles. Clean, bright lighting. E-commerce product showcase."`
- Settings: resolution=1080p, duration=10s, 16:9
- Tips: 利用角色一致性確保模特外貌在不同產品影片間統一
- Expected: 電商時裝展示，旋轉裙擺動態

**Example 3: Restaurant Brand Film with Audio**
- Prompt: `"Warm interior of an upscale Asian fusion restaurant at night. Camera glides through the space passing candle-lit tables with happy diners. A chef in the open kitchen flames a wok dramatically. Sound of sizzling, conversation murmur, soft jazz. Camera ends on a beautifully plated dish being placed on a table. Cinematic, warm amber tones."`
- Settings: resolution=1080p, duration=15s, 16:9, audio=enabled
- Tips: Native Audio 生成餐廳環境音（炒菜聲、交談聲、爵士樂）
- Expected: 高級亞洲融合餐廳品牌影片

**Example 4: Real Estate Virtual Tour**
- Prompt: `"Steadicam walkthrough of a luxury penthouse apartment. Enter through the front door into the open-plan living area. Floor-to-ceiling windows reveal a panoramic city skyline. Camera smoothly moves through the kitchen with marble countertops, past the dining area, to the terrace. Golden hour light fills the space. High-end real estate showcase."`
- Settings: resolution=1080p, duration=20s, 16:9
- Tips: "steadicam walkthrough" 讓鏡頭平滑移動；Kling 的長時長適合虛擬導覽
- Expected: 豪宅虛擬看房，穩定器穿越各空間

**Example 5: Kids Toy Commercial with Character**
- Prompt: `"A friendly cartoon robot toy comes to life on a child's desk. It walks across books, waves at the camera, and does a little dance. Bright, colorful room with toys in the background. Camera follows the robot at desk level. Fun, energetic, safe for children. Bright studio lighting. Sound of cheerful music box melody."`
- Settings: resolution=1080p, duration=12s, 16:9, audio=enabled
- Tips: 角色一致性功能確保機器人玩具在系列廣告中外觀統一
- Expected: 卡通機器人玩具在桌上跳舞的兒童廣告

---

## Veo 3.1（Google DeepMind）

**Example 1: 4K Product Hero**
- Prompt: `"A pair of premium wireless headphones floating and slowly rotating against a gradient background shifting from deep purple to electric blue. Tiny particles and light streaks orbit around the product. Camera orbits in sync. Studio lighting with colored rim lights matching the gradient. 4K ultra-sharp detail shows every material texture. Sound of ambient electronic music. Premium tech commercial."`
- Settings: resolution=4K, duration=8s, aspect=16:9, audio=enabled
- Tips: 4K 原生解析度讓產品材質細節最大化
- Expected: 4K 無線耳機懸浮旋轉產品英雄鏡頭

**Example 2: Beverage Commercial with Sound Design**
- Prompt: `"A cold can of sparkling water is cracked open. Close-up of the tab pulling back with a satisfying 'psst' sound. Bubbles and mist erupt from the opening in slow-motion. Water droplets condensed on the can surface glisten. Camera at can level. Crisp white and cyan color palette. Sound of carbonation fizzing, ice clinking. Refreshing, summery, thirst-inducing."`
- Settings: resolution=4K, duration=6s, aspect=9:16, audio=enabled
- Tips: Veo 3.1 原生音訊會自動生成開罐聲和氣泡聲
- Expected: 飲料開罐慢動作，聲音設計完美

**Example 3: Travel Destination**
- Prompt: `"Aerial establishing shot of Santorini, Greece. Blue-domed churches and white buildings cascade down the volcanic cliffside. The Aegean Sea sparkles in the late afternoon sun. Camera drifts smoothly from wide aerial to a medium shot of a couple clinking wine glasses on a terrace. Church bells ring faintly in the distance."`
- Settings: resolution=4K, duration=8s, aspect=16:9, audio=enabled
- Tips: 從空拍到中景的過渡讓 AI 展示場景理解能力
- Expected: 聖托里尼旅遊廣告，空拍到人物特寫

**Example 4: SaaS Software Demo**
- Prompt: `"Clean UI animation showing a project management dashboard. Cursor clicks to create a new task, drags it across Kanban columns, and a notification pops up showing team collaboration. Split screen shows a mobile version syncing in real-time. Light mode design with subtle shadows and micro-interactions. Clean, modern, professional. Background: soft gradient."`
- Settings: resolution=1080p, duration=8s, aspect=16:9
- Tips: 對 UI 動畫使用具體描述（"drags across columns"）而非抽象概念
- Expected: SaaS 產品功能展示動畫

**Example 5: Fitness Brand Campaign**
- Prompt: `"Slow-motion sequence of an athlete doing box jumps in an industrial gym. Chalk dust explodes off her hands at peak height. Camera angle is low, looking up at her powerful silhouette against bright overhead lights. Sweat droplets freeze in mid-air. Sound of heavy breathing, sneakers hitting the box, gym ambient. Motivational, powerful, Nike campaign energy."`
- Settings: resolution=4K, duration=8s, aspect=16:9, audio=enabled
- Tips: "slow-motion" + "chalk dust" + "freeze in mid-air" 三重視覺衝擊
- Expected: 健身品牌慢動作跳箱，粉塵爆發

---

## Runway Gen-4.5

**Example 1: Perfume Commercial**
- Prompt: `"A crystal perfume bottle stands on a reflective surface. As the camera slowly approaches, the bottle dissolves into a swarm of golden butterflies that reform into the brand logo. Ethereal light, lens flares. Soft peach and gold color palette. Luxury, French haute perfumerie aesthetic. Shallow depth of field throughout the transformation."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: Runway 的 VFX 變形是其強項；瓶子到蝴蝶的過渡會特別流暢
- Expected: 香水廣告，瓶身蝴蝶變形視覺特效

**Example 2: Sneaker Launch**
- Prompt: `"A new sneaker emerges from liquid mercury in slow-motion. The metallic surface peels away to reveal vibrant color layers underneath. Camera orbits the shoe as each material layer is highlighted. Floating fragments of the sole and upper rotate around the sneaker showing construction details. Dark studio environment, dramatic colored spotlights. Futuristic, premium, Adidas Originals style."`
- Settings: resolution=1080p, duration=12s, aspect=16:9
- Tips: "liquid mercury" + "orbits" + "floating fragments" 三層視覺效果
- Expected: 球鞋從液態金屬中誕生的未來感發表

**Example 3: Cosmetics Tutorial Style**
- Prompt: `"Split screen: left shows a hand applying lipstick in extreme close-up, right shows the model's full face result. The lipstick color appears to 'grow' across her lips in a satisfying paint-stroke motion. Perfect lighting transitions from cool to warm as the look completes. Clean beauty tutorial aesthetic on a neutral background."`
- Settings: resolution=1080p, duration=8s, aspect=9:16
- Tips: "split screen" 指令在 Runway 中可生成分割構圖
- Expected: 美妝教學風格廣告，分割畫面

**Example 4: Alcohol Brand Craft Story**
- Prompt: `"A whiskey glass sits on a dark oak bar counter. Golden liquid is poured in slow-motion. Ice cubes crack and fracture as the warm whiskey hits them. Wisps of cold mist rise from the glass. Single overhead light creates a spotlight effect. Background is intentionally dark and out of focus. Sound of ice cracking (if available). Moody, sophisticated, Johnnie Walker atmosphere."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: Gen-4.5 的物理模擬讓冰塊碎裂和液體流動極真實
- Expected: 威士忌倒酒慢動作，冰塊碎裂

**Example 5: Airline Brand Film**
- Prompt: `"Interior of a business class cabin bathed in soft ambient light. A well-dressed traveler reclines her seat, puts on noise-cancelling headphones, and gazes out the window at clouds painted in sunset colors. Camera slowly tracks from the aisle past several empty seats to her window position. Luxurious, serene, premium travel experience. Warm and cool tones balanced."`
- Settings: resolution=1080p, duration=12s, aspect=21:9
- Tips: 超寬比例增強機艙空間感；"slowly tracks from aisle" 引導水平移動
- Expected: 航空公司商務艙品牌形象片

---

## Pika 2.5

**Example 1: Jewelry Ad with Additions**
- Prompt: `"A diamond necklace draped over a velvet cushion. Camera slowly zooms in. Sparkles and light refractions dance across the diamonds."`
- Additions: 加入 "floating rose petals" 在背景
- Settings: resolution=1080p, duration=8s, aspect=9:16
- Tips: 利用 Pika 的 Additions 功能在生成後加入漂浮花瓣元素
- Expected: 鑽石項鏈廣告，附加玫瑰花瓣特效

**Example 2: Snack Brand Fun**
- Prompt: `"A bag of colorful gummy bears explodes open in slow-motion. Gummy bears fly toward the camera against a bright yellow background. Each bear is a different vivid color. Fun, playful, energetic. Pop art style."`
- Settings: resolution=1080p, duration=6s, aspect=9:16
- Tips: Pika 對誇張動態和鮮豔色彩的處理適合零食廣告
- Expected: 軟糖熊爆炸噴發的趣味廣告

**Example 3: App Store Preview**
- Prompt: `"A hand holds a smartphone showing a fitness app. The thumb scrolls through workout plans. The screen transitions to a live workout video. Camera slightly angled, shallow depth of field on the screen content. Modern desk background with a water bottle. Clean, tech-forward."`
- Settings: resolution=1080p, duration=8s, aspect=9:16
- Tips: 9:16 直式直接適配 App Store 預覽影片格式
- Expected: 手機 App 展示預覽影片

**Example 4: Pet Product with Swaps**
- Prompt: `"A golden retriever puppy plays with a red rubber ball in a sunlit garden. The puppy runs, pounces, and rolls with the ball."`
- Swaps: 將紅球替換為品牌橘色球
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: 生成基礎影片後使用 Swaps 替換物件為品牌產品
- Expected: 小狗玩球，品牌橱色替換

**Example 5: Quick Social Proof**
- Prompt: `"Five-star review card animations popping up one after another on a clean background. Each card shows a different happy customer quote. Stars fill in gold. Counter ticks up to '10,000+ reviews'. Clean typography, brand blue accent color."`
- Settings: resolution=1080p, duration=8s, aspect=9:16
- Tips: 適合社群廣告的評價展示動畫；Pika 生成簡單動態圖形快速
- Expected: 五星評價卡片彈出動畫
