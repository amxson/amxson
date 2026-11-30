# Amar Asfaw

**Software Engineer | Backend & AI**

I build AI agents, inference runtimes, and search systems. I write most of my backend code in Python and Rust, and use benchmarks and tests to check how it behaves.

[Portfolio](https://amarasfaw.com/) · [LinkedIn](https://www.linkedin.com/in/amar-asfaw-/) · [Email](mailto:amar@amarasfaw.com)

## Selected projects

| Project | What I built |
| --- | --- |
| [LLM Inference Runtime](https://github.com/amxson/llm-inference-runtime) · [Live profiler](https://llm.amarasfaw.com/#/runtime) | A PyTorch runtime with request-local KV caching, continuous batching, and token streaming. Qwen2.5-0.5B reached **76.8 tokens/s at four concurrent requests** on an NVIDIA T4 and matched vLLM on all 720 paired FP32 outputs. |
| [Recall](https://github.com/amxson/recall) · [Search demo](https://recall.amarasfaw.com/) · [Add to Chrome](https://chromewebstore.google.com/detail/recall/hgfalkafpdgjdnkijabmboagnlagomjj) | A local-first Chrome extension that searches saved pages using BM25 and on-device embeddings in Rust and WebAssembly. It ranked the relevant passage first for **47 of 50 queries** across 40 FastAPI docs, with **0.28 ms median retrieval latency** on that benchmark. |
| [ResolveAI](https://github.com/amxson/resolveai-support-platform) · [Support demo](https://resolveai.amarasfaw.com/) | A FastAPI support workspace that triages tickets, retrieves policies, drafts replies, and routes cases for review or escalation. The public demo runs on sample tickets and requires no API key. |

## Smaller builds

- [AI Inference over gRPC](https://github.com/amxson/ai-inference-grpc) implements unary and all three streaming RPC patterns through a shared inference adapter.
- [Inside the Backward Pass](https://github.com/amxson/inside-the-backward-pass) implements a small neural network in NumPy and checks its backpropagation gradients against finite differences.
- [Amharic Word Embeddings from Scratch](https://github.com/amxson/amharic-word-embeddings-from-scratch) trains Skip-gram embeddings with manual gradients and the Python standard library.
