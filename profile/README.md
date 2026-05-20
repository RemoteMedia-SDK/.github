# RemoteMedia SDK

**A multi-runtime, multi-transport pipeline framework for real-time media.**

Build streaming audio/video/text pipelines that run locally with native Rust performance — or offload to remote servers and Docker containers seamlessly. Same manifest, four transports (gRPC, HTTP/SSE, WebRTC, FFI), three runtimes (native Rust, multiprocess Python, WASM).

---

## Featured: Real-Time Avatar Speech-to-Speech

End-to-end avatar pipeline running entirely on a workstation:

`mic → VAD → Whisper STT → Qwen3.6-27B → Kokoro TTS → Character-Creator avatar with lipsync`, streamed over WebRTC. All body movements are **diffusion-generated on the fly** by `KimodoMotionNode` — the LLM emits a text-prompt tool call (*"a person waves the right hand"*) and Kimodo's motion-diffusion model synthesizes per-frame SMPL skeletal poses live.

https://github.com/user-attachments/assets/9231a4d8-5dcc-45c0-9c8a-b7b218e42032

Nothing pre-recorded, scripted, or keyframed. See [`scripts/run-avatar-s2s.sh`](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/scripts/run-avatar-s2s.sh) in the main repo.

---

## What's distinctive

- **Native Rust audio nodes** — VAD, resampling, Whisper STT run 2–16× faster than Python equivalents.
- **Zero-copy IPC** — process-isolated Python nodes communicate via iceoryx2 shared memory; no serialization, no socket overhead.
- **Transport-agnostic manifests** — the same pipeline JSON runs over gRPC, HTTP/SSE, WebRTC, or Python FFI without changes.
- **Capability resolution** — automatic format negotiation (sample rate, channels, dtype) at pipeline construction time, with actionable error messages and auto-inserted converters where possible.
- **Loadable plugins** — ship a node as a single `.so`/`.dylib`/`.dll` with `abi_stable` FFI; works across host-vs-plugin dep-version conflicts (e.g. `ort=rc.10` plugin against `ort=rc.12` host).
- **Per-node managed Python venvs** — declare deps via PEP 723 + `@python_requires`; the runtime provisions a content-addressed `uv` venv per node so `transformers<5.0` and `transformers>=5.0` nodes coexist in the same pipeline.

## Quick start

```bash
# CLI — fastest path
cargo install --git https://github.com/RemoteMedia-SDK/remotemedia-sdk \
              --path examples/cli/remotemedia-cli
remotemedia nodes list                     # 41+ built-in nodes
remotemedia run pipeline.yaml -i audio.wav

# Python
pip install remotemedia
python -c "import remotemedia; print(remotemedia.is_rust_runtime_available())"

# Node.js
npm install @matbee/remotemedia-native
```

Full reference in [`remotemedia-sdk`'s main README](https://github.com/RemoteMedia-SDK/remotemedia-sdk#readme).

## Repository map

### Core SDK

| Repo | Purpose |
|---|---|
| [`remotemedia-sdk`](https://github.com/RemoteMedia-SDK/remotemedia-sdk) | Main monorepo — Rust runtime, Python/Node clients, gRPC server, CLI, transports, examples. |

### Loadable plugins (single-`.so` distribution)

| Repo | Backend | What it ships |
|---|---|---|
| [`lfm25-audio-onnx`](https://github.com/RemoteMedia-SDK/lfm25-audio-onnx) | ONNX Runtime | LFM2.5-Audio-1.5B speech-to-speech (Path 3 dep-conflict isolation). |
| [`moss-tts-realtime`](https://github.com/RemoteMedia-SDK/moss-tts-realtime) | HuggingFace Transformers | MOSS-TTS realtime streaming TTS with vendored sub-package. |
| [`whisper`](https://github.com/RemoteMedia-SDK/whisper) | Candle | OpenAI Whisper STT, dual-emit loadable. |
| [`silero-vad`](https://github.com/RemoteMedia-SDK/silero-vad) | ONNX Runtime | Silero voice-activity detection. |
| [`speaker-diarization`](https://github.com/RemoteMedia-SDK/speaker-diarization) | Pyannote | Speaker diarization. |
| [`pyannote-rs`](https://github.com/RemoteMedia-SDK/pyannote-rs) | — | Workspace fork pinned to ort=rc.12 (host-compatible). |
| [`llama-cpp`](https://github.com/RemoteMedia-SDK/llama-cpp) | llama.cpp | GGUF LLM generation. |
| [`whisper-to-vad`](https://github.com/RemoteMedia-SDK/whisper-to-vad) | — | Composite Whisper+VAD chain. |

### Avatar / rendering

| Repo | Purpose |
|---|---|
| [`audio2face`](https://github.com/RemoteMedia-SDK/audio2face) | NVIDIA Audio2Face lipsync integration. |
| [`cc-render`](https://github.com/RemoteMedia-SDK/cc-render) | Character Creator (CC4/CC5) avatar renderer with wgpu. |
| [`live2d-render`](https://github.com/RemoteMedia-SDK/live2d-render) | Live2D Cubism avatar renderer. |

### Plugin templates

| Repo | Purpose |
|---|---|
| [`echo-python-loadable`](https://github.com/RemoteMedia-SDK/echo-python-loadable) | Smallest valid Python loadable plugin — copy as starting point. |
| [`echo-python-source`](https://github.com/RemoteMedia-SDK/echo-python-source) | Source-node variant for input-driving plugins. |

## Documentation

Start here if you're new:

- [**SDK developer guides**](https://github.com/RemoteMedia-SDK/remotemedia-sdk/tree/main/docs/sdk-developer) — tutorials for the four common integration tasks:
  - [Running a pipeline from Python](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/sdk-developer/running-pipelines-from-python.md) — 5 entry points + decision tree.
  - [Ship a HuggingFace model as a Python node](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/sdk-developer/python-node-from-huggingface.md).
  - [Ship a HuggingFace ONNX export as a Rust node](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/sdk-developer/rust-node-from-onnx.md).
  - [Benchmark a node](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/sdk-developer/benchmarking-nodes.md) (TTS / STT / S2S / video / data).
  - [Smoke-test a node](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/sdk-developer/smoke-testing-nodes.md) — probes, pytest, manifest validators.

Reference docs (in the main repo):

- [Node reference](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/NODES.md) — every built-in node with parameters.
- [Custom node registration](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/CUSTOM_NODE_REGISTRATION.md) — all four shipping paths.
- [Managed Python environments](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/MANAGED_PYTHON_ENVIRONMENTS.md) — PEP 723, `@python_requires`, content-addressed venv cache.
- [Session control & typed RPC](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/SESSION_CONTROL.md).
- [Benchmarking](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/BENCHMARKING.md).
- [Performance tuning](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/PERFORMANCE_TUNING.md).
- [Architecture deep-dive](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/docs/TRANSPORT_DECOUPLING_ARCHITECTURE.md).

## Requirements

| Component | Version |
|---|---|
| Rust | 1.87+ |
| Python | 3.10+ (for Python nodes) |
| Node.js | 18+ (for JS/TS clients) |
| FFmpeg | 7.x (for media I/O) |
| CUDA / cuDNN | 12.x / 9 (optional, for GPU nodes) |

## License

Apache 2.0 for the open-source runtime + plugins. Commercial license available — see [COMMERCIAL-LICENSE.md](https://github.com/RemoteMedia-SDK/remotemedia-sdk/blob/main/COMMERCIAL-LICENSE.md) in the main repo.

## Contributing

Issues, discussions, and pull requests are welcome on each repo. For substantial changes, please open an issue first to discuss approach — most non-trivial work goes through an [OpenSpec change proposal](https://github.com/RemoteMedia-SDK/remotemedia-sdk/tree/main/openspec/changes).
