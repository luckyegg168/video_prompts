# API Quick Reference — AI 影片生成平台

> 截至 2026-07  
> 本文件提供主要平台的 API 端點、驗證方式和最小程式碼範例

---

## 目錄

1. [Kling 3.0](#kling-30)
2. [Veo 3.1（Google AI Studio）](#veo-31)
3. [Runway Gen-4](#runway-gen-4)
4. [Luma Dream Machine](#luma-dream-machine)
5. [Hailuo AI / MiniMax](#hailuo-ai)
6. [Pika](#pika)
7. [Wan 2.1（自架）](#wan-21-self-hosted)
8. [Wan 2.1（DashScope）](#wan-21-dashscope)

---

## Kling 3.0

| 項目 | 值 |
|------|------|
| Endpoint | `https://api.klingai.com/v1/videos/text2video` |
| Auth | `Authorization: Bearer {API_KEY}` |
| 非同步 | ✅ 提交任務 → 輪詢結果 |
| SDK | REST, Python |

### Python

```python
import requests
import time

API_KEY = "YOUR_KLING_API_KEY"
BASE = "https://api.klingai.com/v1"
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

# 1. 提交生成任務
resp = requests.post(f"{BASE}/videos/text2video", headers=HEADERS, json={
    "model": "kling-v3",
    "prompt": "Aerial shot of mount Fuji at sunrise, clouds below, golden light",
    "duration": 5,
    "aspect_ratio": "16:9"
})
task_id = resp.json()["data"]["task_id"]

# 2. 輪詢結果
while True:
    status = requests.get(f"{BASE}/videos/text2video/{task_id}", headers=HEADERS).json()
    if status["data"]["status"] == "completed":
        print("Video URL:", status["data"]["video_url"])
        break
    time.sleep(5)
```

### cURL

```bash
# 提交任務
curl -X POST "https://api.klingai.com/v1/videos/text2video" \
  -H "Authorization: Bearer $KLING_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "kling-v3",
    "prompt": "Aerial shot of mount Fuji at sunrise",
    "duration": 5,
    "aspect_ratio": "16:9"
  }'

# 查詢結果
curl "https://api.klingai.com/v1/videos/text2video/{task_id}" \
  -H "Authorization: Bearer $KLING_API_KEY"
```

---

## Veo 3.1

| 項目 | 值 |
|------|------|
| Endpoint (AI Studio) | `google-genai` Python SDK |
| Endpoint (Vertex AI) | Vertex AI SDK |
| Auth | Google API Key / Service Account |
| 非同步 | ✅ 輪詢 operation |
| SDK | Python (`google-genai`), REST |

### Python（Google AI Studio）

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_GOOGLE_API_KEY")

# 提交生成
operation = client.models.generate_videos(
    model="veo-3.1-generate-preview",
    prompt="Close-up of a barista pouring steamed milk into espresso, "
           "latte art forming, warm cafe ambient sound",
    config=types.GenerateVideosConfig(
        aspect_ratio="16:9",
        number_of_videos=1
    )
)

# 等待完成
while not operation.done:
    import time; time.sleep(10)
    operation = client.operations.get(operation)

# 下載影片
for i, video in enumerate(operation.result.generated_videos):
    with open(f"output_{i}.mp4", "wb") as f:
        f.write(video.video.video_bytes)
```

### cURL

```bash
# 提交生成
curl -X POST \
  "https://generativelanguage.googleapis.com/v1beta/models/veo-3.1-generate-preview:generateVideos?key=$GOOGLE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Aerial drone shot of a coral reef, crystal clear water",
    "config": {"aspect_ratio": "16:9", "number_of_videos": 1}
  }'

# 查詢 operation
curl "https://generativelanguage.googleapis.com/v1beta/{operation_name}?key=$GOOGLE_API_KEY"
```

---

## Runway Gen-4

| 項目 | 值 |
|------|------|
| Endpoint | `https://api.dev.runwayml.com/v1/text_to_video` |
| Auth | `Authorization: Bearer {API_SECRET}` + `X-Runway-Version: 2024-11-06` |
| 非同步 | ✅ 提交 → 輪詢 |
| SDK | REST, Python, Node.js |

### Python

```python
import requests
import time

API_SECRET = "YOUR_RUNWAY_API_SECRET"
BASE = "https://api.dev.runwayml.com/v1"
HEADERS = {
    "Authorization": f"Bearer {API_SECRET}",
    "X-Runway-Version": "2024-11-06",
    "Content-Type": "application/json"
}

# 1. 提交任務
resp = requests.post(f"{BASE}/text_to_video", headers=HEADERS, json={
    "model": "gen4_turbo",
    "promptText": "A lighthouse on a rocky cliff during a storm, "
                  "waves crashing, dramatic lightning, cinematic",
    "duration": 10,
    "ratio": "16:9"
})
task_id = resp.json()["id"]

# 2. 輪詢結果
while True:
    status = requests.get(f"{BASE}/tasks/{task_id}", headers=HEADERS).json()
    if status["status"] == "SUCCEEDED":
        print("Video:", status["output"][0])
        break
    elif status["status"] == "FAILED":
        print("Error:", status.get("failure"))
        break
    time.sleep(5)
```

### Node.js

```javascript
const API_SECRET = process.env.RUNWAY_API_SECRET;
const BASE = "https://api.dev.runwayml.com/v1";
const headers = {
  "Authorization": `Bearer ${API_SECRET}`,
  "X-Runway-Version": "2024-11-06",
  "Content-Type": "application/json"
};

// 1. Submit
const resp = await fetch(`${BASE}/text_to_video`, {
  method: "POST",
  headers,
  body: JSON.stringify({
    model: "gen4_turbo",
    promptText: "A lighthouse on a cliff during storm, cinematic",
    duration: 10,
    ratio: "16:9"
  })
});
const { id: taskId } = await resp.json();

// 2. Poll
let result;
while (true) {
  const poll = await fetch(`${BASE}/tasks/${taskId}`, { headers });
  result = await poll.json();
  if (result.status === "SUCCEEDED") break;
  if (result.status === "FAILED") throw new Error(result.failure);
  await new Promise(r => setTimeout(r, 5000));
}
console.log("Video:", result.output[0]);
```

---

## Luma Dream Machine

| 項目 | 值 |
|------|------|
| Endpoint | `https://api.lumalabs.ai/dream-machine/v1/generations` |
| Auth | `Authorization: Bearer {API_KEY}` |
| 非同步 | ✅ |
| SDK | REST, Python, Node.js |

### Python

```python
import requests
import time

API_KEY = "YOUR_LUMA_API_KEY"
BASE = "https://api.lumalabs.ai/dream-machine/v1"
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

resp = requests.post(f"{BASE}/generations", headers=HEADERS, json={
    "prompt": "A cat sleeping on a windowsill, afternoon sunlight, "
              "dust particles float in the air, cozy atmosphere",
    "aspect_ratio": "16:9",
    "loop": False
})
gen_id = resp.json()["id"]

while True:
    status = requests.get(f"{BASE}/generations/{gen_id}", headers=HEADERS).json()
    if status["state"] == "completed":
        print("Video:", status["assets"]["video"])
        break
    time.sleep(5)
```

---

## Hailuo AI

| 項目 | 值 |
|------|------|
| Endpoint | `https://api.minimaxi.chat/v1/video_generation` |
| Auth | `Authorization: Bearer {API_KEY}` |
| 非同步 | ✅ |

### Python

```python
import requests

API_KEY = "YOUR_MINIMAX_KEY"
headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

resp = requests.post(
    "https://api.minimaxi.chat/v1/video_generation",
    headers=headers,
    json={
        "model": "video-01",
        "prompt": "A golden retriever running on a beach at sunset"
    }
)
task_id = resp.json()["task_id"]
# 輪詢取回影片...
```

---

## Pika

| 項目 | 值 |
|------|------|
| Endpoint | `https://api.pika.art/v1/generate` |
| Auth | `Authorization: Bearer {API_KEY}` |
| 非同步 | ✅ |

### Python

```python
import requests

API_KEY = "YOUR_PIKA_API_KEY"
headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

resp = requests.post("https://api.pika.art/v1/generate", headers=headers, json={
    "promptText": "A cute robot waving hello in a flower garden, cartoon style",
    "options": {
        "aspectRatio": "9:16",
        "frameRate": 24,
        "parameters": {"motion": 3, "guidanceScale": 12}
    }
})
video_id = resp.json()["data"]["id"]
```

---

## Wan 2.1（Self-Hosted）

| 項目 | 值 |
|------|------|
| 模型來源 | HuggingFace: `Wan-AI/Wan2.1-T2V-14B` |
| 框架 | Diffusers (PyTorch) |
| GPU 需求 | 14B: ~40GB VRAM / 1.3B: ~8GB VRAM |
| 授權 | Apache 2.0 |

### Python（Diffusers）

```python
import torch
from diffusers import WanPipeline
from diffusers.utils import export_to_video

pipe = WanPipeline.from_pretrained(
    "Wan-AI/Wan2.1-T2V-14B",
    torch_dtype=torch.float16
)
pipe.to("cuda")

video = pipe(
    prompt="Aerial drone shot of rice terraces in morning mist, "
           "golden sunrise, cinematic color grading",
    num_frames=81,
    guidance_scale=5.0
).frames[0]

export_to_video(video, "output.mp4", fps=16)
```

---

## Wan 2.1（DashScope）

| 項目 | 值 |
|------|------|
| Endpoint | 阿里雲 DashScope API |
| Auth | DashScope API Key |
| SDK | Python (`dashscope`) |

### Python

```python
import dashscope
from dashscope import VideoGeneration

dashscope.api_key = "YOUR_DASHSCOPE_KEY"

response = VideoGeneration.call(
    model="wanx-v2",
    prompt="一隻白色柴犬在櫻花樹下奔跑",
    size="1280x720"
)
```

---

## 共通模式：非同步生成 + 輪詢

幾乎所有平台都遵循相同的非同步模式：

```python
# 通用模式 (虛擬碼)
# 1. POST 提交任務 → 取得 task_id
# 2. GET 輪詢 task_id → 等待 status == "completed"
# 3. 取得 video_url → 下載或串流

import time

def generate_and_wait(submit_fn, poll_fn, interval=5, max_wait=300):
    """通用的非同步生成等待函式"""
    task_id = submit_fn()
    elapsed = 0
    while elapsed < max_wait:
        result = poll_fn(task_id)
        if result["status"] == "completed":
            return result["video_url"]
        if result["status"] == "failed":
            raise RuntimeError(f"Generation failed: {result.get('error')}")
        time.sleep(interval)
        elapsed += interval
    raise TimeoutError(f"Generation timed out after {max_wait}s")
```

## Rate Limits 注意事項

| 平台 | 免費 | 付費 | 備註 |
|------|------|------|------|
| Kling | 5/hr | 50+/hr | 依方案 |
| Veo 3.1 | 有限 | 依 Vertex 配額 | Google Cloud 配額系統 |
| Runway | 3/hr | 依方案 | 企業可客製 |
| Luma | 5/hr | 依方案 | API tier 制 |
| Hailuo | 5/hr | 依 API key tier | — |
| Pika | 5/day | 依 credits | Credit 制 |
