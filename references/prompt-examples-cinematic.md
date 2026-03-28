# Cinematic Prompt Examples — 電影風格

> 每個主要平台至少 5 個電影風格 prompt 範例

---

## Sora 2（OpenAI）

> ⚠️ Sora 2 將於 2026-09-24 停用。以下 Prompts 可遷移至其他平台。

**Example 1: Film Noir Opening**
- Prompt: `"A black-and-white film noir scene. A detective in a trench coat and fedora stands under a flickering street lamp on a rain-slicked city street at night. Smoke curls from his cigarette. Slow dolly in from wide shot to medium close-up. High contrast chiaroscuro lighting. Jazz saxophone plays softly in the background. Film grain, 1940s atmosphere."`
- Settings: resolution=1080p, duration=15s, aspect=16:9
- Tips: Sora 2 對物理模擬（雨水反射、煙霧動態）表現優異
- Expected: 雨夜街頭的高對比黑白偵探場景，煙霧自然飄散

**Example 2: Nature Epic**
- Prompt: `"Aerial drone shot soaring over Iceland's black sand desert at sunrise. Volumetric mist rises from geothermal vents. Camera tilts down to reveal a lone horseback rider galloping through the volcanic landscape. Golden hour light creates long dramatic shadows. Cinematic, photorealistic, Terrence Malick style."`
- Settings: resolution=1080p, duration=20s, aspect=16:9
- Tips: 用 "Terrence Malick style" 來引導自然紀錄片感；extend 可延長
- Expected: 壯闊冰島火山地貌空拍，騎馬者在黃金時段中前進

**Example 3: Character Drama**
- Prompt: `"A weathered old fisherman sits alone in his small wooden boat at dawn. He stares at the horizon with tired but hopeful eyes. Camera slowly orbits around him. Soft pink and blue sky reflected in the calm ocean. Shallow depth of field. Melancholic, meditative tone. Film grain, 24fps."`
- Settings: resolution=1080p, duration=15s, aspect=16:9
- Tips: 使用 Characters 功能可確保漁夫外觀一致（限非真人）
- Expected: 老漁夫在平靜海面上的沉思特寫，攝影機緩慢環繞

**Example 4: Sci-Fi Establishing Shot**
- Prompt: `"Establishing shot of a massive space station orbiting a gas giant planet. Camera slowly pushes in as cargo ships dock at the station's central hub. Hundreds of tiny lights illuminate the station's modular structure. Lens flare from the distant sun. Hans Zimmer-style deep ambient score. Epic, awe-inspiring scale."`
- Settings: resolution=1080p, duration=20s, aspect=21:9
- Tips: 超寬比例增強太空感；物理模擬讓太空站結構可信
- Expected: 宏偉太空站全景，貨船緩緩對接

**Example 5: Action Chase**
- Prompt: `"Intense handheld tracking shot following a woman sprinting through a neon-lit Tokyo alley at night. She glances back in fear. Puddles splash under her boots. Quick whip pans reveal pursuers behind her. Rain pours heavily. Neon signs reflect off wet pavement. Tense, urgent atmosphere. Bourne-style shaky cam."`
- Settings: resolution=1080p, duration=15s, aspect=16:9
- Tips: "handheld" + "tracking shot" 組合營造緊迫感
- Expected: 霓虹東京巷弄追逐戲，手持攝影機跟隨跑動

---

## Kling 3.0（Kuaishou）

> 使用 AI Director 功能時，每個 Shot 獨立描述

**Example 1: Multi-Shot Film Trailer（AI Director）**
```
Shot 1 (3s, wide): "Sunset over a vast wheat field. A farmhouse in the 
  distance. Camera slowly cranes up. Warm golden light. Ambient wind sound."
Shot 2 (4s, medium): "A farmer steps out of the farmhouse door, wiping his 
  brow. He looks towards the horizon. Camera at eye level, static."
Shot 3 (5s, close-up): "Close-up of his weathered hands holding a letter. 
  Camera slowly tilts up to his emotional face. Soft piano music begins."
Shot 4 (3s, wide): "He walks into the wheat field, letter in hand. Drone 
  shot rising to reveal the endless golden expanse. Music swells."
```
- Settings: Total ~15s, multi-shot storyboard, 1080p, 16:9
- Tips: Kling 3.0 AI Director 支援跨鏡頭角色一致性和視覺+聲音綁定
- Expected: 四鏡頭完整短片，農夫角色在所有鏡頭中保持一致

**Example 2: Character Consistency Drama**
- Prompt: `"A young professional woman in a dark blue blazer enters a modern glass office building. She confidently walks through the lobby, checks her phone, and enters an elevator. Tracking shot follows her from behind then cuts to a frontal medium shot inside the elevator. Her expression shifts from confidence to nervousness. Natural daylight from floor-to-ceiling windows."`
- Settings: resolution=1080p, duration=15s, 16:9
- Tips: 利用聲音+視覺雙綁定確保語音和外貌一致
- Expected: 職場女性從走廊到電梯的連續跟蹤鏡頭，角色一致

**Example 3: Music Video with Lip Sync**
- Prompt: `"A male singer performs emotionally in a dimly lit recording studio surrounded by warm amber lights and scattered sheet music. Camera slowly orbits around him. He sings with intense expression, eyes closed. Soft bokeh from studio equipment in the background. Intimate, raw, soulful atmosphere. 4K cinematic look."`
- Settings: resolution=1080p, duration=20s, 16:9, audio=enabled
- Tips: 利用 Kling 3.0 Lip Sync 與 Native Audio 匹配歌唱動作
- Expected: 錄音室唱歌場景，唇形與音頻同步

**Example 4: Period Drama**
- Prompt: `"A grand ballroom in 1920s Shanghai. Crystal chandeliers illuminate elegantly dressed couples dancing a waltz. Camera starts wide on the ornate ceiling then cranes down to the dance floor. A woman in a red qipao stands out among the crowd. Jazz orchestra plays in the background. Warm amber and gold tones."`
- Settings: resolution=1080p, duration=15s, 16:9
- Tips: 利用多鏡頭分鏡可先拍全場再切到特定人物
- Expected: 1920 年代上海舞會全景到特寫

**Example 5: Horror Tension**
- Prompt: `"A long shadowy corridor in an abandoned hospital. Flickering fluorescent lights. Camera slowly dollies forward through the corridor. Suddenly a door at the end creaks open by itself. Low-frequency rumbling sound. Dust particles float in shafts of pale light. Desaturated, cold blue-green tones."`
- Settings: resolution=1080p, duration=12s, 16:9, audio=enabled
- Tips: Native Audio 會自動生成門的嘎吱聲和環境低頻嗡鳴
- Expected: 恐怖醫院走廊推軌鏡頭，門自動開啟

---

## Veo 3.1（Google DeepMind）

**Example 1: Epic Landscape**
- Prompt: `"A breathtaking timelapse of the Northern Lights dancing over a frozen Norwegian fjord. The aurora shifts from green to purple to pink in flowing curtains across the star-filled sky. Ice crackles and shifts in the foreground. Camera on a motorized slider creating subtle lateral movement. 4K, photorealistic, National Geographic quality."`
- Settings: resolution=4K, duration=8s, aspect=16:9, audio=enabled
- Tips: Veo 3.1 的 4K 原生解析度讓極光細節最大化
- Expected: 4K 挪威峽灣極光縮時，冰面反射極光色彩

**Example 2: Dialog Scene with Audio**
- Prompt: `"Two friends sit across from each other at a small café table by the window. One laughs while telling a story, gesturing with her hands. The other listens intently, occasionally nodding. Warm afternoon light filters through lace curtains. The sound of espresso machines, quiet chatter, and their conversation fills the scene. Medium two-shot, static with subtle handheld movement."`
- Settings: resolution=1080p, duration=8s, aspect=16:9, audio=enabled
- Tips: Veo 3.1 原生音訊支援對話、環境音效、背景音
- Expected: 咖啡廳對談，有自然語音和環境音效

**Example 3: Underwater Fantasy**
- Prompt: `"An ethereal underwater scene of a coral reef teeming with bioluminescent sea creatures. A manta ray glides gracefully overhead as schools of colorful fish part around the camera. Shafts of sunlight pierce through the ocean surface creating god rays. Slow-motion, dreamlike feel. Ambient underwater sounds: bubbles, whale song in the distance."`
- Settings: resolution=4K, duration=8s, aspect=16:9, audio=enabled
- Tips: 用 "bioluminescent" 觸發 AI 生成發光生物；4K 展現水下細節
- Expected: 夢幻海底珊瑚礁，生物發光，鬼蝠魟滑翔

**Example 4: Noir City Rain**
- Prompt: `"Rain-soaked city intersection at 3 AM. A lone taxi idles at a red light, wipers sweeping rhythmically. Reflections of traffic lights and neon signs create abstract patterns on the wet asphalt. A pedestrian with a transparent umbrella crosses slowly. Camera positioned low, slight upward tilt. Neo-noir palette: deep blues, acid greens, warm amber highlights."`
- Settings: resolution=4K, duration=8s, aspect=21:9, audio=enabled
- Tips: Veo 3.1 的物理模擬讓雨水反射自然；指定色彩搭配
- Expected: 凌晨 3 點雨夜十字路口，霓虹反射，新黑色風格

**Example 5: Single-Take Action**
- Prompt: `"Continuous single-take steadicam shot following a parkour athlete through a construction site at sunset. He jumps between scaffolding, slides under barriers, and vaults over concrete blocks. Dust particles catch the golden backlight. Camera maintains perfect follow distance. Sound of footsteps on metal, heavy breathing, distant construction hum."`
- Settings: resolution=1080p, duration=8s, aspect=16:9, audio=enabled
- Tips: "single-take" + "steadicam" 引導無剪接長鏡頭；音訊自動生成腳步聲
- Expected: 跑酷者穿越建築工地的一鏡到底

---

## Runway Gen-4.5

**Example 1: Fashion Film**
- Prompt: `"A haute couture fashion film. A model in an extravagant white feathered gown walks through an empty Baroque palace hall. Camera slowly tracks alongside her. Late afternoon light creates long dramatic shadows. Wind machines gently move the feathers. Shallow depth of field, soft bokeh. Gucci campaign aesthetic. Dreamlike, ethereal."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: Runway 的視覺保真度對時裝細節（羽毛質感、布料動態）最佳
- Expected: 高訂時裝短片，巴洛克宮殿走台，羽毛裙動態

**Example 2: VFX Transformation**
- Prompt: `"A woman's face gradually transforms into a mosaic of butterflies that scatter into the wind. Smooth morph transition over 5 seconds. Camera holds on a frontal close-up. Studio lighting, black background. Each butterfly is a different vivid color. Magical, surreal. High-end VFX quality."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: Runway Gen-4 系列對 VFX 變形效果特別擅長
- Expected: 人臉到蝴蝶群的流暢變形，黑背景

**Example 3: Historical Recreation**
- Prompt: `"A 1960s American diner. Chrome barstools, checkered floor tiles, a jukebox playing in the corner. A young couple shares a milkshake with two straws, smiling at each other. Camera on a slow dolly past the counter. Warm vintage tones, slight lens vignette. Norman Rockwell meets Wes Anderson."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: 混合風格參考（"Norman Rockwell meets Wes Anderson"）可引導獨特美學
- Expected: 60 年代美式餐廳約會場景，溫暖復古色調

**Example 4: Act-Two Performance Capture**
- Prompt: `"A theatrical actor delivers a powerful monologue on an empty stage. Single spotlight overhead. He paces, gestures emphatically, his expressions shifting from anger to sorrow to determination. Camera gradually pushes in from medium to close-up. Black background with dust particles floating in the spotlight beam. Raw, emotional, stage play atmosphere."`
- Settings: resolution=1080p, duration=15s, aspect=16:9
- Tips: 利用 Act-Two 功能上傳表演影片驅動角色動作和表情
- Expected: 舞台獨白，從中景到特寫，強烈情感表演

**Example 5: Dream Sequence**
- Prompt: `"A surreal dream sequence. A girl floats through a room where furniture defies gravity — chairs, books, and teacups suspended in mid-air. She reaches out to touch a floating clock that dissolves into golden particles. Soft, diffused light from nowhere. Pastel color palette. Objects slowly rotate. Christopher Nolan inception-like atmosphere."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: Runway 對超現實場景和物件操控的生成品質一流
- Expected: 超現實夢境，無重力漂浮物件，女孩懸浮

---

## Luma Ray3.14

**Example 1: Storytelling Extended Sequence**
- Prompt: `"A street musician plays violin on a snowy evening in Prague's Old Town Square. Snow falls gently. His open violin case collects snowflakes and a few coins. A little girl in a red scarf stops to listen, mesmerized. Camera starts wide, then slowly pushes in to the girl's amazed face. Warm light from nearby café windows. Bittersweet, heartwarming."`
- Settings: resolution=1080p, duration=15s, aspect=16:9
- Tips: Ray3.14 的推理型模型擅長理解故事情境和情感轉折
- Expected: 布拉格冬夜街頭藝人與小女孩的故事片段

**Example 2: Atmospheric Horror**
- Prompt: `"A single candle illuminates a child's abandoned bedroom at night. Worn stuffed animals sit on dusty shelves. The camera slowly pans across the room. Suddenly, a rocking chair begins to move on its own. The candle flickers. Shadows dance on the walls. Dread. Silence broken only by the chair creaking."`
- Settings: resolution=1080p, duration=12s, aspect=16:9
- Tips: 推理模型對「突然」事件的時機判斷更準確
- Expected: 恐怖兒童房間，搖椅自動搖晃

**Example 3: Nature Documentary**
- Prompt: `"Macro shot of a monarch butterfly emerging from its chrysalis. Extreme close-up shows the wrinkled wings slowly unfurling and expanding. Morning dew on the leaf catches light. Time-lapse feel. Camera is completely still. David Attenborough-grade nature documentary. Warm natural light."`
- Settings: resolution=1080p, duration=10s, aspect=16:9
- Tips: "macro shot" + "time-lapse feel" 組合；Ray3 對自然場景細節出色
- Expected: 帝王斑蝶蛹化蝶微距鏡頭

**Example 4: War Drama**
- Prompt: `"A soldier writes a letter by candlelight in a World War I trench at night. Rain drips from the makeshift wooden ceiling. His hands are muddy and scarred. Camera holds on a tight close-up of the letter filling with words. Muted sepia tones. The distant sound of artillery rumbles. Somber, reflective."`
- Settings: resolution=1080p, duration=12s, aspect=16:9
- Tips: UNI-1 模型對歷史場景和情感基調有良好理解
- Expected: 一戰壕溝寫信場景，燭光搖曳

**Example 5: Romance**
- Prompt: `"Two silhouettes dance on a rooftop at twilight. The city skyline stretches behind them. Fairy lights strung overhead. Camera slowly orbits as they waltz to unheard music. The sky transitions from purple to dark blue as the first stars appear. Romantic, timeless, dreamy. Soft focus on the background."`
- Settings: resolution=1080p, duration=15s, aspect=16:9
- Tips: slow orbit + 漸層天空轉色 讓 Ray3.14 展示其時間推移能力
- Expected: 屋頂雙人舞剪影，城市夕陽到星空
