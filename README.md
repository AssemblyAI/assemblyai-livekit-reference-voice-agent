<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/assemblyai-logo-dark.svg">
    <img alt="AssemblyAI" src="assets/assemblyai-logo-light.svg" width="280">
  </picture>
</p>

<h1 align="center">AssemblyAI voice agent for LiveKit</h1>

<p align="center">A production-ready voice agent starter where speech-to-text, the LLM and text-to-speech all run on AssemblyAI, with one API key.</p>

| | Model | |
|---|---|---|
| **Ears** | [AssemblyAI STT 3.7 Realtime Agent](https://www.assemblyai.com/docs/voice-agents/livekit) | Fast transcription and turn detection that won't cut users off mid-number |
| **Brain** | [AssemblyAI LLM Gateway](https://www.assemblyai.com/docs/llm-gateway/quickstart) | 50+ models from Google, OpenAI, Anthropic and more, Gemma 4 31B by default |
| **Voice** | [AssemblyAI TTS 1.1](https://www.assemblyai.com/docs/tts/getting-started/select-the-model) | 4,000+ voices in 25 languages, or your own cloned voice |

## What it costs

About **1.5¢ per minute** of conversation, on one AssemblyAI bill:

| | Per minute |
|---|---|
| AssemblyAI STT 3.7 Realtime Agent | 0.75¢ |
| AssemblyAI TTS 1.1 | ~0.63¢ |
| Gemma 4 31B on the AssemblyAI LLM Gateway | ~0.12¢ |
| **Total** | **~1.5¢** |

Assumes the agent speaks half the time and replies every 15 seconds. See [pricing](https://www.assemblyai.com/pricing).

## Get started

You need [uv](https://docs.astral.sh/uv/getting-started/installation/), the [LiveKit CLI](https://docs.livekit.io/intro/basics/cli/) and an [AssemblyAI API key](https://www.assemblyai.com/dashboard/api-keys).

```console
git clone https://github.com/AssemblyAI/assemblyai-livekit-reference-voice-agent.git
cd assemblyai-livekit-reference-voice-agent
uv sync
cp .env.example .env.local   # add your API key
lk agent console             # talk to it (wear headphones), or add --text to type
```

## Make it yours

Open the repo in Claude Code, Cursor or Codex and describe the agent you want. The coding agent asks who it's for and where it'll be used, then applies the right settings from [`skills/`](skills/): voice, turn detection, noise suppression, key terms, languages, medical mode, LLM choice, EU data residency and tools.

## Deploy

```console
lk agent create --secrets ASSEMBLYAI_API_KEY=<your key>
```

Deploys to [LiveKit Cloud](https://docs.livekit.io/deploy/agents/), where it's reachable from a [web app](https://github.com/livekit-examples/agent-starter-react) or a [phone number](https://docs.livekit.io/telephony/). The [`Dockerfile`](Dockerfile) runs on any container host too.

Using Pipecat? See the [Pipecat version](https://github.com/dan-ince-aai/assemblyai-pipecat-reference-voice-agent).

[MIT license](LICENSE)
