---
title: Speech To Speech（Hugging Face）
slug: huggingface-speech-to-speech
created: '2027-01-02'
updated: '2027-01-02'
stars: 14762
language: Python
topics:
- voice-agent
- speech-to-text
- text-to-speech
- openai-realtime
- local-llm
---

# Speech To Speech（Hugging Face）

> ⭐14.8k · Hugging Face 的全本地語音 Agent 管線：Silero VAD → Parakeet TDT → Qwen3.5-4B → Qwen3-TTS，每一段都可替換；伺服器講 OpenAI Realtime 協定（WebSocket／WebRTC），`pip install` 一行指令就能離線語音對話，Apache-2.0。

## 快速導航

- 🎙 [[語音辨識\|語音辨識 (ASR/TTS)]] — VAD、STT、TTS 三段都在這個管線裡
- 🤖 [[AI-Agent]] — 支援串流 tool call 的語音 Agent
- 🧠 [[模型推論與部署]] — MLX LM／Transformers／llama.cpp／vLLM 後端切換
- 🏠 [[self-hosted\|自架]] — 不需 API key、首次下載模型後可完全離線

## 是什麼

Speech To Speech 是 Hugging Face 官方維護的開源語音 Agent 框架，目標是用開放模型組出「低延遲、全本機」的語音對話系統。它把語音對話拆成四段 cascade：VAD（偵測說話邊界與輪替）→ STT（語音轉文字，可輸出即時 partial transcript）→ LLM（串流文字與 tool call）→ TTS（合成並串流音訊回客戶端），每段各跑在自己的 thread，用 queue 串接。

它最關鍵的設計是**伺服器實作 OpenAI Realtime API 協定**（WebSocket 與 WebRTC）。原本接 OpenAI Realtime 的 App，只要把 `base_url` 改指向本機 `ws://127.0.0.1:8765/v1/realtime` 就能改用自己的機器；CI 會用 `@openai/agents` 的 `RealtimeSession` 實測兩種傳輸。官方也強調這是「測過的核心子集」，不是完整等價。

這套管線已在生產環境當成數千台 Reachy Mini 機器人的對話後端，v1.1.0 於 2026-10 發布。它不是單一模型，而是「可換零件的語音 Agent 骨架」：想要更好的中文可換 Paraformer／Qwen3-ASR、想要更小的 TTS 可換 Pocket TTS 或 Kokoro、想要更強的腦可把 LLM 交給 llama.cpp 或雲端供應商。

## 核心特色

- **一行指令本地語音對話**：`speech-to-speech local` 同時起伺服器與麥克風客戶端，說話、停頓、就回答；`--echo-cancellation` 讓喇叭模式下也能用語音打斷。
- **依平台自動選模型**：Apple Silicon 用 MLX 跑 Qwen3.5-4B 4-bit（約 16 GB 統一記憶體）；NVIDIA 用 Transformers（約 24 GB VRAM）；其他機器退回 CPU（慢）。
- **每段可替換**：VAD 有 Silero／FireRed；STT 有 Parakeet、Nemotron、Whisper／Faster Whisper／Lightning Whisper MLX、Paraformer、Qwen3-ASR、OpenAI 相容端點；TTS 有 Qwen3-TTS、Kokoro、KittenTTS、Pocket TTS、ChatTTS、OmniVoice、Irodori、Phonon。
- **OpenAI Realtime 相容伺服器**：支援 `session.update`、`input_audio_buffer.append`、`response.create／cancel`、串流轉錄、音訊 delta、tool call 等核心事件；也能當 LiveKit Agents 的 realtime model、接 Open WebUI 範例。
- **LLM 後端彈性**：in-process（mlx-lm／transformers）、自架 server（llama.cpp、vLLM 走 `chat-completions`／`responses-api`）、或雲端（OpenAI、HF Inference Providers）。
- **LLM Proxy**：`--enable_llm_proxy` 把設定好的遠端 LLM 以 OpenAI 相容端點暴露，讓摘要、標題等背景任務與語音對話並行且不被打斷。
- **延遲觀測與 Viseme**：每回合記錄 STT／LLM／首段 TTS 音訊延遲；`--enable_visemes` 輸出口型時間軸給虛擬人或機器人。
- **YAML 設定 API**：可重用區塊、具名 pipeline、環境變數參照，`num_pipelines` 控制隔離實例數。

## 怎麼用

### 本機快速啟動（CPython 3.11–3.14）

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install speech-to-speech
speech-to-speech local                 # 第一次會下載模型
speech-to-speech local --echo-cancellation   # 用喇叭時加上
```

### 只起伺服器給自己的 App 連

```bash
speech-to-speech serve        # ws://127.0.0.1:8765/v1/realtime
speech-to-speech talk --url ws://127.0.0.1:8765/v1/realtime
```

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8765/v1",
                websocket_base_url="ws://localhost:8765/v1",
                api_key="not-needed")
with client.realtime.connect(model="local") as conn:
    ...
```

### 可選元件

```bash
pip install "speech-to-speech[kokoro]"       # Kokoro TTS（macOS 需 Python 3.11–3.12）
pip install "speech-to-speech[paraformer]"   # Paraformer STT（FunASR，中文友善）
pip install "speech-to-speech[whisper-mlx]"  # macOS Lightning Whisper MLX
```

### 使用界線

- Ubuntu 需先 `apt-get install libportaudio2 libsndfile1`；Linux 預設 Qwen3-TTS wheel 針對 CUDA 12.8，其他 CUDA 版本要裝對應 wheel。
- LLM Proxy 沒有驗證與限流，只能在可信網路開，或放在 gateway 後面。
- Python 3.10 已停止支援；3.15 尚未支援。

## 跟其他方案的關係

| 方案 | Stars | 類型 | 全本地 | 強項 | 授權 |
|------|-------|------|--------|------|------|
| **Speech To Speech** | ⭐14.8k | 語音 Agent 管線（VAD→STT→LLM→TTS） | ✅ | OpenAI Realtime 相容、每段可換、生產驗證 | Apache-2.0 |
| [[microsoft-VibeVoice\|VibeVoice]] | ⭐48k | ASR＋TTS 模型 | ✅ | 長語音辨識、串流 TTS | 見原頁 |
| [[jamiepine-voicebox\|Voicebox]] | ⭐31k | AI 語音工作室 | ✅ | 7 TTS 引擎、語音克隆、MCP | 見原頁 |
| [[kyutai-labs-pocket-tts\|Pocket TTS]] | ⭐6.2k | CPU TTS 模型 | ✅ | 100M 參數、低延遲，可當本專案 TTS 後端 | 見原頁 |
| [[OpenBMB-MiniCPM-o\|MiniCPM-o]] | ⭐28k | 端到端全模態模型 | ✅ | 原生全雙工，不需 cascade | Apache-2.0 |
| OpenAI Realtime API | — | 雲端語音模型 | ❌ | 端到端品質、免維運 | 商業 |

Speech To Speech 走 cascade 路線，優點是每段都能挑最適合的模型、可觀測延遲、可接任意 LLM 與工具；缺點是延遲與情緒表達通常不如 MiniCPM-o 這類端到端全雙工模型。想做「自己的 Siri／語音客服／機器人對話」，它是最務實的骨架。

## 相關概念

← [[語音辨識]] · [[AI-Agent]] · [[模型推論與部署]] · [[self-hosted]] · [[microsoft-VibeVoice]] · [[kyutai-labs-pocket-tts]] · [[OpenBMB-MiniCPM-o]]

## 來源

- GitHub: <https://github.com/huggingface/speech-to-speech>
- PyPI: <https://pypi.org/project/speech-to-speech/>
- 原始 README: `raw/2027-01-02-huggingface-speech-to-speech.md`
- Metadata: `raw/2027-01-02-huggingface-speech-to-speech.metadata.json`

---

| 項目 | 值 |
|------|-----|
| GitHub | [huggingface/speech-to-speech](https://github.com/huggingface/speech-to-speech) |
| Stars | ⭐14,762（2027-01-02 快照） |
| License | Apache-2.0 |
| Language | Python |
| 最新版本 | v1.1.0（2026-10-24） |
| 收錄日期 | 2027-01-02 |
