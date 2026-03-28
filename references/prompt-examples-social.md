# Social Media Short-form Prompt Examples — 社群短影音

> 每個主要平台至少 5 個社群短影音風格 prompt（9:16 直式為主）

---

## Sora 2（OpenAI）

**Example 1: GRWM（Get Ready With Me）**
- Prompt: `"POV mirror shot: a young woman applies makeup at her vanity. She picks up a lipstick, applies it, then turns to look directly at the camera with a confident smile. Bright, clean bathroom lighting. 9:16 vertical format. Quick, satisfying transitions. Upbeat lo-fi background music."`
- Settings: resolution=720p, duration=10s, aspect=9:16
- Tips: "POV mirror shot" 引導鏡面反射效果；Sora 的物理模擬處理反射好
- Expected: 化妝 GRWM 短影片

**Example 2: Cooking ASMR**
- Prompt: `"Top-down close-up of hands chopping vegetables on a wooden cutting board. Satisfying knife sounds. Colorful peppers, tomatoes, and onions arranged neatly. Each cut is precise and rhythmic. Clean kitchen counter background. Natural window light. ASMR style, no music, only natural sounds. Cozy, aesthetic."`
- Settings: resolution=720p, duration=12s, aspect=9:16, audio=enabled
- Tips: "ASMR style" + "no music, only natural sounds" 引導音訊風格
- Expected: 切菜 ASMR 俯拍

**Example 3: Pet Content**
- Prompt: `"A fluffy orange cat sits on a windowsill watching rain. It turns its head, sees something off-screen, and pounces off the sill. Camera follows. Cozy apartment, fairy lights in the background. Soft, warm color grading. Cute, relatable, viral potential. Lo-fi beats."`
- Settings: resolution=720p, duration=8s, aspect=9:16
- Tips: 寵物內容的關鍵是「意外動作」（貓突然跳走）
- Expected: 可愛貓咪窗台觀雨後跳躍

**Example 4: Before/After Transformation**
- Prompt: `"Split screen vertical: left shows 'before' (messy desk with papers, tangled cables, empty cups) and right shows 'after' (organized desk with monitor, plant, clean setup). Camera slowly tilts down from top to bottom revealing the transformation. Satisfying, clean, organizing content. Bright natural light."`
- Settings: resolution=720p, duration=8s, aspect=9:16
- Tips: split screen + tilt 組合展示前後對比
- Expected: 桌面整理前後對比

**Example 5: Quote/Motivation**
- Prompt: `"A lone figure stands at the edge of a cliff at sunrise, arms spread wide. Camera drone shot pulls back to reveal the vast mountain landscape below. Clouds swirl at their feet. Motivational, powerful. Text overlay area left at top and bottom. Epic orchestral swell. 9:16 format."`
- Settings: resolution=720p, duration=10s, aspect=9:16
- Tips: 預留文字區域讓後製加文字；Sora 不會渲染文字所以需後製
- Expected: 激勵語錄短影片背景素材

---

## Kling 3.0（Kuaishou）

**Example 1: Multi-Shot TikTok Skit（AI Director）**
```
Shot 1 (2s, medium): "A person opens their fridge and finds it completely 
  empty. Disappointed face. Camera at fridge level."
Shot 2 (3s, close-up): "They pick up their phone and order food delivery. 
  Phone screen shows a food app. Finger taps the screen."
Shot 3 (2s, wide): "Doorbell rings. They run excitedly to the door."
Shot 4 (3s, medium): "They open the door to find a mountain of delivery 
  bags. Eyes go wide. Comedy moment. Bright, sitcom-style lighting."
```
- Settings: Total 10s, multi-shot, 1080p, 9:16
- Tips: AI Director 完美適配 TikTok 多鏡頭短劇；角色全程一致
- Expected: 外賣搞笑短劇四鏡頭

**Example 2: Dance Challenge**
- Prompt: `"A dancer performs a trendy TikTok dance routine in a neon-lit studio. Quick, sharp movements in sync with an imagined beat. Camera is static, frontal, at hip height. Colorful LED lights change with each move. High energy, confident, fun. Vertical 9:16 format. Upbeat pop beat."`
- Settings: resolution=1080p, duration=15s, 9:16, audio=enabled
- Tips: Lip Sync + Native Audio 讓舞者動作可配合節拍
- Expected: 霓虹燈舞蹈挑戰影片

**Example 3: Outfit of the Day (OOTD)**
- Prompt: `"Fashion transition montage: a person snaps fingers and their outfit changes instantly. Each outfit is a different style — casual, business, streetwear, party. Camera is static full-body mirror shot. Clean white background. Finger snap triggers each transition. Trendy, satisfying. 9:16."`
- Settings: resolution=1080p, duration=12s, 9:16
- Tips: Kling 角色一致性讓換裝過渡只改變服裝，人物不變
- Expected: 穿搭轉場變裝短影片

**Example 4: Product Review Reaction**
- Prompt: `"A person opens a package on camera. Close-up of their surprised expression as they see the product. They hold it up and examine it with genuine excitement. Camera is a front-facing phone camera angle. Bedroom background with ring light visible. Authentic, unpolished, relatable creator style."`
- Settings: resolution=1080p, duration=10s, 9:16, audio=enabled
- Tips: "ring light visible" 增加真實創作者感；Native Audio 生成驚呼聲
- Expected: 真實感開箱反應影片

**Example 5: Street Food Tour with Audio**
- Prompt: `"POV walking through a vibrant night market in Bangkok. Camera at hand-held phone level. Passing stalls with sizzling woks, grilled meats, and colorful fruit drinks. A hand reaches out to grab a mango sticky rice from a vendor. Close-up of the golden mango glistening. Sound of sizzling, vendor calls, crowd chatter. Immersive, delicious."`
- Settings: resolution=1080p, duration=15s, 9:16, audio=enabled
- Tips: "POV walking" + "hand-held phone level" 模擬手機拍攝的真實感
- Expected: 曼谷夜市美食 POV 第一人稱

---

## Veo 3.1（Google DeepMind）

**Example 1: Day in My Life**
- Prompt: `"Morning routine montage: alarm goes off, hand reaches for phone. Cut to making pour-over coffee (close-up of water hitting grounds). Cut to typing on laptop by a window. Cut to walking dog in a park. Each scene 2 seconds, quick transitions. Warm morning light throughout. Cozy, aesthetic, aspirational lifestyle. Background: acoustic guitar."`
- Settings: resolution=1080p, duration=8s, aspect=9:16, audio=enabled
- Tips: Veo 3.1 的原生音訊每個場景自動匹配（咖啡聲、打字聲、腳步聲）
- Expected: 晨間例行短影片集錦

**Example 2: Satisfying Process**
- Prompt: `"Close-up of a hand pouring colorful resin into a silicone mold. The resin slowly fills every corner and tiny glitter particles swirl within. Camera is locked off, macro lens. Studio table with craft supplies slightly visible. Deeply satisfying, ASMR-like. Sound of thick liquid pouring. Pastel and sparkle aesthetic."`
- Settings: resolution=4K, duration=6s, aspect=9:16, audio=enabled
- Tips: 4K 讓閃粉粒子細節在小螢幕上也清晰；指定 ASMR 音效
- Expected: 療癒系樹脂手作過程

**Example 3: Travel Reel**
- Prompt: `"Hyper-lapse walking through the streets of Kyoto in autumn. Cherry wood temples, golden ginkgo trees, and stone lanterns flash by. Camera mounted on a stabilizer at walking height. Leaves falling in slow-motion while the background moves fast. Vibrant fall colors: red, orange, gold. Cinematic travel reel energy. Sound of temple bell, footsteps on gravel."`
- Settings: resolution=4K, duration=8s, aspect=9:16, audio=enabled
- Tips: "hyper-lapse" + "slow-motion leaves" 混合速度創造視覺對比
- Expected: 京都秋季超縮時旅遊短影片

**Example 4: Fitness Motivation**
- Prompt: `"A woman performs a yoga flow in a minimalist sunlit studio. She transitions from warrior pose to tree pose to king dancer. Camera slowly orbits around her. Natural light creates her shadow on the wooden floor. Calm, centered, powerful. Sound of deep breathing and soft ambient pad. 9:16 vertical."`
- Settings: resolution=1080p, duration=8s, aspect=9:16, audio=enabled
- Tips: "orbits around her" + audio 創造冥想感
- Expected: 瑜伽流動健身短影片

**Example 5: Unboxing/Haul**
- Prompt: `"Overhead shot of hands carefully unboxing a curated subscription box. Each item is lifted and placed artfully on a marble surface: a candle, a book, a skincare product, chocolate. Camera goes from wide to close-up on each item. Soft natural light, clean aesthetic. Sound of tissue paper rustling, items placed on marble surface. Vertical format."`
- Settings: resolution=1080p, duration=8s, aspect=9:16, audio=enabled
- Tips: "overhead shot" + 逐一展示 讓 AI 理解俯拍開箱格式
- Expected: 訂閱盒俯拍開箱

---

## Runway Gen-4.5

**Example 1: Fashion Transition**
- Prompt: `"A model stands front-facing against a seamless white background. With a jump cut, her outfit transforms: casual → streetwear → evening gown → athletic wear. Each outfit perfectly styled. Camera is static frontal. Clean, high-fashion energy. Quick cuts synced to an imagined beat."`
- Settings: resolution=1080p, duration=8s, aspect=9:16
- Tips: Runway 的視覺保真度讓服裝材質轉換清晰；搭配後製加音樂
- Expected: 時尚跳切換裝

**Example 2: Art Process**
- Prompt: `"Close-up of an artist's hand painting with watercolors. The brush strokes create a beautiful flower on textured paper. Colors bleed and blend naturally. Camera is locked off, slightly angled. Natural desk light with visible paint palette. Calming, meditative, aesthetic. Satisfying brush strokes."`
- Settings: resolution=1080p, duration=10s, aspect=9:16
- Tips: Gen-4.5 對材質（水彩暈染）的渲染品質優秀
- Expected: 水彩繪畫過程療癒短影片

**Example 3: Room Tour**
- Prompt: `"POV walking into a beautifully decorated Scandinavian-style bedroom. Camera enters through the doorway, pans across the bed with layered pillows, past a reading nook by the window, to a small desk with a monstera plant. Soft morning light, neutral color palette with green accents. Cozy, aspirational. Interior design aesthetic."`
- Settings: resolution=1080p, duration=12s, aspect=9:16
- Tips: "POV walking" + "pans across" 引導空間導覽動線
- Expected: 北歐風臥室導覽 POV

**Example 4: Hair Tutorial Style**
- Prompt: `"Close-up of a woman's hands braiding her own hair in a French braid. Camera is behind and slightly above. Her hair is long, dark, and shiny. Each strand is clearly visible. Natural lighting from a bedroom window. Tutorial format, satisfying, helpful. Neutral background."`
- Settings: resolution=1080p, duration=10s, aspect=9:16
- Tips: Runway 對頭髮細節的渲染優異；指定角度和光源避免模糊
- Expected: 法式編髮教學風格

**Example 5: Dramatic Weather**
- Prompt: `"A person stands alone on a beach as a massive storm approaches. Their hair and clothes blow violently in the wind. Dark dramatic clouds roll in overhead. Single ray of sunlight breaks through the clouds spotlighting them. Camera is low angle, dramatic. Epic, cinematic for Instagram Reels. 9:16 vertical."`
- Settings: resolution=1080p, duration=8s, aspect=9:16
- Tips: Runway 的風格化能力讓暴風雲的戲劇性效果突出
- Expected: 暴風雨海灘戲劇性短影片

---

## Pika 2.5

**Example 1: Talking Head with Pikaformance**
- Prompt: `"A content creator speaks directly to camera with energetic expressions and hand gestures. Clean desk setup background with monitor and plant. Ring light reflection in eyes. Natural, authentic creator style."`
- Pikaformance: 上傳音頻驅動唇型和表情
- Settings: resolution=1080p, duration=15s, 9:16
- Tips: Pikaformance 可用音訊驅動人像的口型和表情動作
- Expected: 音頻驅動的創作者說話頭影片

**Example 2: POV Storytelling with Scenes**
- Prompt: `"Your alarm goes off. Hand reaches out from blankets to silence it."`
- Scenes: 設定多場景自動轉換（床→浴室→出門）
- Settings: resolution=1080p, duration=12s, 9:16
- Tips: Pikaframes + Scenes 功能可串接多場景
- Expected: POV 起床到出門場景串接

**Example 3: Meme-Style Reaction**
- Prompt: `"A surprised cat sitting at a table staring wide-eyed at a laptop screen. The laptop screen shows stock market graphs going down. Office background with papers scattered. Funny, meme-worthy. Exaggerated reaction."`
- Settings: resolution=1080p, duration=5s, 9:16
- Tips: Pika 對誇張表情和迷因素材的生成快速有效
- Expected: 貓咪看股票梗圖動態版

**Example 4: Product Showcase Carousel**
- Prompt: `"A minimalist product turntable shot. A sleek white wireless charger rotates 360 degrees on a clean surface. Soft studio lighting, gradient background from white to light gray. Product key features highlighted."`
- Settings: resolution=1080p, duration=8s, 1:1
- Tips: 1:1 正方形適合 Instagram feed；Pika 的快速生成適合批次產品圖
- Expected: 產品旋轉展示

**Example 5: Quote Card Animation with Affects**
- Prompt: `"A gentle bokeh background with warm golden light orbs drifting slowly. Calm, peaceful atmosphere. Space for text overlay."`
- Affects: "dreamy, warm, nostalgic" 風格修飾
- Settings: resolution=1080p, duration=6s, 9:16
- Tips: 生成乾淨的動態背景，後製疊加文字報價
- Expected: 語錄卡動態背景素材

---

## 次要平台範例

### Hailuo AI 2.3

**Example 1: Quick Reaction Clip**
- Prompt: `"A person dramatically drops their phone and catches it at the last second. Close-up of the hand grab. Office background. Quick, snappy, funny."`
- Settings: resolution=768p, duration=5s, 9:16
- Expected: 手機掉落接住的搞笑反應

**Example 2: Food Plating**
- Prompt: `"Overhead shot of a colorful poke bowl being assembled. Hands place each ingredient: rice, tuna, avocado, edamame, sesame seeds. Each placement is satisfying and precise. Bright, clean."`
- Settings: resolution=768p, duration=6s, 9:16
- Expected: Poke 碗組裝俯拍

### Grok Imagine

**Example 1: Quick Concept Visualization**
- Prompt: `"A futuristic self-driving car navigating through a smart city at night. Holographic road signs, autonomous vehicles, LED sidewalks. Cyberpunk style."`
- Settings: resolution=720p, duration=10s, 9:16
- Expected: 未來智慧城市概念動態化

**Example 2: Character Showcase**
- Prompt: `"A fantasy elf warrior stands on a cliff overlooking a magical forest. Her silver armor catches moonlight. Wind blows her long white hair."`
- Reference Images: 上傳 3 張角色設定圖
- Settings: resolution=720p, duration=10s, 9:16
- Expected: 奇幻角色展示（reference images 確保一致性）

### Wan 2.1（自部署）

**Example 1: Chinese Text Overlay Content**
- Prompt: `"Elegant ink wash painting style animation. A crane flies over misty mountains. Chinese calligraphy text '大道至簡' appears naturally within the scene, written by an invisible brush. Traditional Chinese aesthetic."`
- Settings: resolution=720p, duration=5s, 9:16
- Tips: Wan 2.1 是唯一支援中文影片內文字渲染的模型
- Expected: 水墨風格動畫，中文書法字自然出現

**Example 2: Lo-fi Study Background**
- Prompt: `"An anime-style room at night. A character sits at a desk studying with headphones. City lights twinkle through the window. Rain streaks on the glass. Warm desk lamp light. Cozy, lo-fi aesthetic."`
- Settings: resolution=720p, duration=5s, 16:9
- Tips: 開源模型可任意客製化風格；配合 LoRA 微調
- Expected: Lo-fi 讀書氛圍動畫背景
