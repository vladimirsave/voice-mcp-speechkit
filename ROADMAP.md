# Roadmap

> **Status: plans, not features.** Everything below is planned work. None of it
> is implemented yet unless it is listed under [What works today](#what-works-today).
> Items will move there only when they ship and are covered by the self-test.

The goal is to turn this single-provider prototype into a **lightweight,
provider-neutral speech adapter layer for Claude and other MCP clients**: plug in
the speech provider that actually understands the user's language — a regional
cloud provider, a global one, or a fully local engine — with your own key, on an
ordinary laptop, without adopting a whole voice-agent framework.

This project is deliberately **not** another real-time voice-agent framework.
Pipecat and LiveKit Agents already do that well; the plan is to be usable from
them, not to compete with them.

## What works today

- One Python file, standard library only; ffmpeg handles audio.
- Five MCP tools: `voice_check`, `wake`, `listen`, `speak`, `converse`.
- Speech recognition and synthesis through Yandex SpeechKit.
- An offline self-test (`python voice_mcp.py --selftest`) — no network,
  microphone or key — run in CI on Ubuntu and Windows (it also passed once on
  macOS; macOS CI is paused while GitHub's macOS runners keep timing out in the queue).
- Microphone recording currently uses DirectShow, so live recording works on
  Windows only; the server itself starts and passes the self-test everywhere.

## Planned

### 1. Provider interfaces

- [ ] Common `STTProvider` and `TTSProvider` interfaces, with the current
      Yandex SpeechKit code moved behind them unchanged in behaviour.
- [ ] Google Cloud Speech-to-Text / Text-to-Speech provider.
- [ ] Local providers: Whisper (recognition) and Piper (synthesis).
- [ ] Provider and language chosen per call or by configuration, not by
      editing the file.

### 2. Keys and privacy

- [ ] Bring-your-own-key by default: credentials only from the user's own
      environment or file, never bundled, never logged.
- [ ] Local-only privacy mode: when enabled, no audio leaves the machine and
      cloud providers refuse to start.

### 3. Real-time audio

- [ ] Streaming over WebSocket or WebRTC instead of record-then-send.
- [ ] Voice activity detection (VAD) to end a turn when the user stops talking.
- [ ] Echo suppression, so the agent does not hear itself.
- [ ] Barge-in: the user can interrupt the agent mid-sentence.

### 4. Install and platforms

- [ ] One-command install and a ready Claude Code plugin. Target: a new
      developer is talking to Claude within five minutes.
- [ ] Bring macOS back into CI.
- [ ] Windows, Linux and macOS for live recording and playback, not just the
      self-test.
- [ ] Package on PyPI (`pyproject.toml` is in place; publication pending).
- [ ] Docker image.
- [ ] Listing in the MCP Registry (`server.json` is in place; publication pending).

### 5. Interoperability

- [ ] Adapters usable from Pipecat and LiveKit Agents, so their users get the
      same providers instead of a competing stack.

### 6. Observability

- [ ] Optional OpenTelemetry metrics: latency, errors, provider, language, cost.
      **Off by default.** Metrics never contain audio or transcripts.

### 7. Evidence and community

- [ ] Published latency and cost benchmark across providers, with the script
      to reproduce it.
- [ ] Short demo video.
- [ ] Table of supported languages and providers (multilingual-ready: any
      language a configured provider supports).
- [x] [CONTRIBUTING.md](CONTRIBUTING.md) — how to add a provider or a language.
- [ ] `good first issue` tasks for people who want to add their language or
      provider.

## How to influence the plan

Open an issue describing your language, provider or use case. Concrete reports
("provider X recognises my language much better than Y") move items up.
