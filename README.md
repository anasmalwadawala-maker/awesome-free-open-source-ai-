# Awesome Free & Open-Source AI Tools (Unlimited Use)

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Open Source](https://img.shields.io/badge/Open%20Source-100%25-brightgreen.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange.svg)

A curated directory of **100% open-source and open-weight AI tools** for image generation, video generation, 3D modeling, upscaling, lip-sync, audio/music, local LLMs, and automation—with no subscriptions, no credit limits, and no paywalls when self-hosted.

> **Note on "Unlimited & Free":** Open-source software and open-weight models have zero generation limits when run locally on your own hardware (CPU/GPU) or on free cloud GPU notebooks (Google Colab / Kaggle).

---

## Contents
- [Image Generation](#image-generation)
- [Video Generation](#video-generation)
- [3D Model Generation](#3d-model-generation)
- [Image & Video Upscaling & Restoration](#image--video-upscaling--restoration)
- [Lip-Sync & Talking Avatars](#lip-sync--talking-avatars)
- [Audio, Voice & Music](#audio-voice--music)
- [Local LLMs & Chat](#local-llms--chat)
- [AI Coding Assistants](#ai-coding-assistants)
- [All-in-One Studios & Workflow Automation](#all-in-one-studios--workflow-automation)
- [Free Cloud GPU Runners (No PC GPU Needed)](#free-cloud-gpu-runners-no-pc-gpu-needed)
- [Quick Hardware Guide](#quick-hardware-guide)

---

## Image Generation

### Interfaces & Engines
| Tool | What It Does | Best For | License |
| :--- | :--- | :--- | :--- |
| **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** | Node-based visual workflow editor for image and video diffusion models | Power users, custom pipelines, latest models | GPL-3.0 |
| **[AUTOMATIC1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui)** | Classic browser UI for Stable Diffusion with massive extension support | Beginners, LoRAs, ControlNet, inpainting | AGPL-3.0 |
| **[InvokeAI](https://github.com/invoke-ai/InvokeAI)** | Polished creative canvas with unified layer editing, inpainting & outpainting | Designers & illustrators | Apache-2.0 |
| **[Hugging Face Diffusers](https://github.com/huggingface/diffusers)** | Python library to run almost any open image/video model in code | Developers & custom apps | Apache-2.0 |

### Top Open-Weight Image Models
- **[FLUX.1 Schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell)** *(Apache-2.0)* — Fast, photorealistic text-to-image with accurate text rendering; free for commercial use.
- **Stable Diffusion XL (SDXL) / SD 1.5** — Huge community ecosystem of fine-tunes, styles, and LoRAs; lightweight enough for older GPUs.

---

## Video Generation

Most open-weight video models below can be run directly inside **ComfyUI** or via Python (`diffusers`).

| Model / Tool | Capabilities | Key Strength | License |
| :--- | :--- | :--- | :--- |
| **[Wan 2.2 (Alibaba)](https://github.com/Wan-Video)** | Text-to-Video & Image-to-Video | Top-tier all-around open video quality with strong ComfyUI/LoRA support | Apache-2.0 |
| **[LTX-Video / LTX-2.3 (Lightricks)](https://github.com/Lightricks/LTX-Video)** | Text-to-Video, Image-to-Video & Extension | Fast generation on consumer GPUs; LTX-2.3 pushes high-res, high-FPS output | Apache-2.0 |
| **[HunyuanVideo (Tencent)](https://github.com/Tencent/HunyuanVideo)** | Text-to-Video & Image-to-Video | Cinematic detail and strong prompt adherence | Community License |
| **[SkyReels V2 (SkyworkAI)](https://github.com/SkyworkAI/SkyReels-V2)** | Text-to-Video & Image-to-Video | Long, consistent multi-second scenes via Diffusion Forcing | Community License |
| **[Mochi 1 (Genmo)](https://github.com/genmoai/mochi)** | Text-to-Video | Fluid, realistic motion and permissive licensing | Apache-2.0 |
| **[MAGI-1 (Sand AI)](https://github.com/SandAI-org/MAGI-1)** | Text, Image & Video Extension | Chunk-based autoregressive video generation for longer clips | Apache-2.0 |
| **[CogVideoX-5B (THUDM)](https://github.com/THUDM/CogVideo)** | Text-to-Video & Image-to-Video | Smooth motion tuned for consumer GPU workflows | CogVideoX License |
| **[Open-Sora (HPC-AI Tech)](https://github.com/hpcaitech/Open-Sora)** | Text-to-Video & Image-to-Video | Fully open training and inference pipeline | Apache-2.0 |

---

## 3D Model Generation

| Model / Tool | Input | Key Strength | License |
| :--- | :--- | :--- | :--- |
| **[TRELLIS 2 (Microsoft)](https://github.com/microsoft/TRELLIS)** | Image / Text to 3D | High-fidelity 3D assets with PBR materials and transparency | MIT |
| **[Hunyuan3D 2.1 (Tencent)](https://github.com/Tencent/Hunyuan3D-2)** | Image / Text to 3D | Production-ready PBR texture synthesis and sharp geometry | Open Weights |
| **[Pixal3D (Tencent ARC)](https://github.com/TencentARC/Pixal3D)** | Single / Multi-View Image to 3D | Pixel-aligned 3D generation with low-VRAM mode | Open Source |
| **[TripoSR (Stability + Tripo)](https://github.com/VAST-AI-Research/TripoSR)** | Single Image to 3D | Ultra-fast prototyping; runs on ~6 GB VRAM | MIT |
| **[InstantMesh (Tencent ARC)](https://github.com/TencentARC/InstantMesh)** | Single Image to 3D | Balanced speed (~10s) and clean multi-view mesh geometry | Apache-2.0 |
| **[Hi3DGen (ByteDance)](https://github.com/Stable-X/Hi3DGen)** | Single Image to 3D | High-detail surface geometry via normal bridging | MIT |

---

## Image & Video Upscaling & Restoration

| Tool | What It Does | Best For | License |
| :--- | :--- | :--- | :--- |
| **[NextGenUp](https://github.com/riponcm/nextgenUp)** | Offline AI upscaler (8K photos, 4K video), BG remover, magic eraser, face restore & vocal splitter | All-in-one free Topaz alternative (Desktop & Android) | MIT |
| **[Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)** | General & anime super-resolution for photos and video frames | Scripting, batch pipelines, real-world footage | BSD-3-Clause |
| **[Video2X](https://github.com/k4yt3x/video2x)** | Automated multi-engine video upscaling & frame interpolation GUI/CLI | Automated video restoration pipelines | GPL-3.0 |
| **[chaiNNer](https://github.com/chaiNNer-org/chaiNNer)** | Node-based image & video processing GUI | Custom multi-model upscaling + face refinement chains | GPL-3.0 |
| **[Upscayl](https://github.com/upscayl/upscayl)** | Clean cross-platform desktop image upscaler | Beginners wanting 1-click photo upscaling | AGPL-3.0 |
| **[Anime4K](https://github.com/bloc97/Anime4K)** | Real-time GLSL shader upscaler for MPV/VLC | Real-time anime upscaling on integrated GPUs | MIT |

---

## Lip-Sync & Talking Avatars

| Tool | What It Does | Best For | License |
| :--- | :--- | :--- | :--- |
| **[MuseTalk](https://github.com/TMElyralab/MuseTalk)** | Real-time high-quality lip synchronization with latent space inpainting | Talking avatars & dubbing workflows | MIT |
| **[FaceFusion](https://github.com/facefusion/facefusion)** | Modular face enhancement, expression & lip-sync platform | Video production & creative editing | MIT |
| **[FLOAT](https://github.com/deepbrainai-research/float)** | Audio-driven talking portrait animation via latent flow matching | Natural head motion & talking portraits | Open Source |
| **[Rhubarb Lip Sync](https://github.com/DanielSWolf/rhubarb-lip-sync)** | CLI tool that generates 2D mouth shapes from voice recordings | 2D animation, cartoons & game characters | MIT |

---

## Audio, Voice & Music

| Model / Tool | Category | Key Strength | License |
| :--- | :--- | :--- | :--- |
| **[Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M)** | Text-to-Speech (TTS) | Ultra-lightweight (82M params); runs fast even on CPU | Apache-2.0 |
| **[Fish Audio](https://github.com/fishaudio/fish-speech)** | Expressive TTS & Voice Cloning | Natural storytelling, voice cloning & emotion control | Community License |
| **[ACE-Step 1.5](https://github.com/ACE-Step/ACE-Step-1.5)** | Full Song Generation | Vocals, custom lyrics, covers & music editing (<4 GB VRAM) | MIT |
| **[Meta MusicGen](https://github.com/facebookresearch/audiocraft)** | Instrumental Music | Text-to-music generation from short prompts | CC BY-NC 4.0 |
| **[Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR)** | Speech-to-Text | Multilingual transcription across 30+ languages | Apache-2.0 |
| **[OpenAI Whisper](https://github.com/openai/whisper)** | Speech-to-Text | Battle-tested local transcription & subtitles | MIT |

---

## Local LLMs & Chat

| Tool / Model | What It Does | Best For | License |
| :--- | :--- | :--- | :--- |
| **[Ollama](https://github.com/ollama/ollama)** | One-command CLI to download and run local LLMs | Running models on Windows, macOS & Linux | MIT |
| **[Open WebUI](https://github.com/open-webui/open-webui)** | ChatGPT-style self-hosted web interface for Ollama | Daily chat, RAG over local docs, web search | Open Source |
| **[DeepSeek-R1 / V3](https://github.com/deepseek-ai/DeepSeek-R1)** | Frontier open-weight reasoning & general LLMs | Complex math, coding, and logic | MIT |
| **Gemma / Qwen3 / Llama** | Versatile open-weight LLMs in multiple sizes | Fast local chat and agentic workflows | Apache-2.0 / Open |

---

## AI Coding Assistants

| Tool | What It Does | Works With | License |
| :--- | :--- | :--- | :--- |
| **[Continue](https://github.com/continuedev/continue)** | Open-source AI autocomplete & chat inside your IDE | VS Code, JetBrains + Ollama | Apache-2.0 |
| **[Aider](https://github.com/Aider-AI/aider)** | Terminal-based AI pair programmer that edits Git repos | Any local LLM (via Ollama) or API | Apache-2.0 |

---

## All-in-One Studios & Workflow Automation

| Tool | What It Does | Best For | License |
| :--- | :--- | :--- | :--- |
| **[LocalAI](https://github.com/mudler/LocalAI)** | Drop-in OpenAI-compatible local engine (LLMs, images, TTS, audio) | Running everything on CPU or GPU via one API | MIT |
| **[Open Generative AI](https://github.com/anil-matcha/open-generative-ai)** | Self-hosted desktop studio for image, video & lip-sync workflows | All-in-one visual studio | MIT |
| **[n8n](https://github.com/n8n-io/n8n)** | Visual workflow automation with built-in AI Agent nodes | Open-source alternative to Zapier/Make | Fair-code |
| **[Langflow](https://github.com/langflow-ai/langflow)** | Drag-and-drop visual builder for AI agents and RAG pipelines | Prototyping multi-agent apps | MIT |
| **[Orkas](https://github.com/Orkas-AI/Orkas)** | Local-first desktop workspace coordinating specialist agents to turn project files into reports, presentations and other outputs | Source build with a compatible local model endpoint | MIT |

---

## Free Cloud GPU Runners (No PC GPU Needed)

If you do not have a strong GPU on your PC or are working from a phone/laptop, run these open-source repos on free cloud tiers:
- **[Google Colab](https://colab.research.google.com/)** — Free T4 GPU notebooks to run ComfyUI, Diffusers, Kokoro, and ACE-Step.
- **[Kaggle Notebooks](https://www.kaggle.com/code)** — Generous weekly free GPU quota (T4 / P100) for image, audio, and 3D models.
- **[Hugging Face Spaces](https://huggingface.co/spaces)** — Thousands of free browser demos for open-weight models.

---

## Quick Hardware Guide

| Your Hardware | What You Can Run Comfortably |
| :--- | :--- |
| **CPU only (8–16 GB RAM)** | Small LLMs (via Ollama), Kokoro 82M TTS, Whisper/Qwen3-ASR, Anime4K, n8n |
| **6–8 GB VRAM GPU** | SD 1.5 / SDXL, quantized FLUX, TripoSR (3D), ACE-Step 1.5 (music), 7B–14B LLMs, NextGenUp |
| **16–24 GB VRAM GPU** | Full FLUX, Wan 2.2, LTX-Video, HunyuanVideo, TRELLIS 2, CogVideoX, 24B–32B LLMs |
| **Phone / No GPU** | Run models via Google Colab / Kaggle in browser, or use NextGenUp on Android |

---

## Contributing

Found a great free open-source AI tool? Check [CONTRIBUTING.md](CONTRIBUTING.md) or open a **Submit a Tool** issue.
