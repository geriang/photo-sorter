# ADR-3: Local vision model through Ollama, configurable

Status: accepted

## Context
Photo understanding (type, people count, scene, visible text, ephemeral content, description) needs a vision-language model that runs locally. The owner chose Ollama and Qwen2.5-VL. `qwen2.5vl:32b` is pulled; `qwen2.5vl:7b` is not. Speed on this hardware is not yet measured. The model call must be one structured call per photo with the result cached by file hash.

## Options considered
1. **Ollama HTTP API on `localhost:11434`, model name in config.**
   - Pros: owner's choice; model and runtime swappable via config; simple client; resumable by caching.
   - Cons: speed unknown until the benchmark; JSON output must be validated; another process to run.
2. **MLX or LM Studio.**
   - Pros: potentially faster on Apple silicon.
   - Cons: the owner rejected them; different API.
3. **Cloud vision API.**
   - Pros: fast and strong.
   - Cons: violates the local-only rule (BR-5, FR-13).
4. **Classical checks only, no VLM.**
   - Pros: fast.
   - Cons: cannot read text or judge type, so FR-4 and FR-18 would be weak.

## Decision
Option 1. A thin client in `vlm/`:
- Endpoint must resolve to a loopback address. A non-local endpoint is refused at config load and again at call time.
- Images are resized to about 1024 px on the longest side before sending.
- One call per photo, JSON validated against a schema. Invalid output is retried a limited number of times and then recorded as "VLM failed" so the photo gets Maybe, not Toss.
- Results are cached by sha256 and model name. A model change creates new cache entries rather than overwriting.
- The 32B model is the default. The 32B-versus-7B benchmark (roadmap Phase 5) decides the final choice against NFR-1.
- The app never pulls models. The owner does that.

## Consequences
- A full pass can be stopped and resumed without repeated calls.
- If the 32B model cannot meet NFR-1, switch to 7B or run the VLM only on photos the classical checks cannot decide. That is a config change plus a small selection rule.
- Face identification is not done by the VLM (see ADR-6).

## Related
FR-4, FR-13, FR-18, FR-32; NFR-1, NFR-2, NFR-6.
