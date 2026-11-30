# OpenSet Local / openset-llm — Maysam Lotfi

Source: [Maysam Lotfi's X post](https://x.com/maysamlotfi/status/2127474718626218476). Its attached comparison image identifies OpenSet Local (`openset-llm`) and compares an answer with DeepSeek. The author reports roughly 22 tokens/second and says Gemini Neon judged the answers; these are the author's test results, not an independent benchmark.

## Repository and fork

- **Upstream:** [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm)
- **Your individual fork:** [benyamin-persia/openset-llm](https://github.com/benyamin-persia/openset-llm)
- **Upstream license:** MIT

The upstream describes `openset-llm` as a local inference engine for Qwen3.8-27B using a ternary Bonsai-2-27B model, with an OpenAI-compatible API and CPU inference. Its README reports 17–20 tokens/second on a particular 8-vCPU, 8-GB Ice Lake Xeon setup. That benchmark is not a guarantee for other devices or directly comparable to the post's approximately 22 tokens/second.

## Hardware note

The project is not a generic “runs on every laptop” package. The upstream currently documents Linux x86-64 (or Windows via WSL2), at least 8 GB of available RAM, and a model download of roughly 7.3 GB; AVX-512 is its fastest path, while AVX2 CPUs are also supported with slower kernels. Check the current [upstream README](https://github.com/opensetlabs/openset-llm#readme) for prerequisites and measured CPU-specific results before installing.
