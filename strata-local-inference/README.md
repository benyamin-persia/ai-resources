# Strata — Run Qwen3.8-Flash-Next Locally

Shared by [HazratCrypto on X](https://x.com/HazratCrypto/status/2123990382123848073) and [WFG8888 on X](https://x.com/wfg8888/status/2128350766750642274). [Strata](https://github.com/Niko1221/Strata) is an open-source inference engine and desktop/terminal app for running Qwen3.8-Flash-Next and other supported models locally. The upstream README lists Windows, Linux, and macOS desktop apps and OpenAI-/Anthropic-compatible APIs for coding tools including Codex and Claude Code.

Your individual fork: [benyamin-persia/Strata](https://github.com/benyamin-persia/Strata), forked from [Niko1221/Strata](https://github.com/Niko1221/Strata). The upstream repo is MIT-licensed. The additional WFG8888 post links the same upstream, so no duplicate fork was needed.

## Hardware caveat

WFG8888's Dec. 3, 2026 post reports 78–93 generated tokens/s on an RTX 5070 12 GB, 179 tokens/s on an RTX 5090, and prompt processing above 2,100 tokens/s, including at 262K context. These are post-reported speed figures, not independently reproduced here; decode speed and prompt-processing speed are different metrics, and results depend on the exact model quantization, context, hardware, settings, and cache state. Strata's own [model-sizing guide](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md) estimates 37.6–54.8 GB RAM+VRAM for its listed original Qwen3.8-Flash-Next packs, with 66–76 GB of downloads for the smaller packs plus an additional draft layer. It can read more experts from SSD when RAM is short, but the docs warn this is much slower. Therefore “12 GB GPU” does not mean a 12-GB total-system-memory setup is sufficient. Check the launch plan and size guide for your machine before downloading.

Strata's current [community benchmark guide](https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md) asks for the exact GPU/VRAM, CPU, system RAM, model revision and quantization, settings, cache state, repeated runs, and prompt/decode measurements. The post's speed figures should be treated as conditional, not a blanket guarantee. Its comparison to a 262K context refers to supported context length; that alone does not establish fast processing of a fresh 262K-token prompt. The post also alleges Basalt copied Strata; this entry records that as the poster's claim, not an independently established fact.

The upstream [safety and privacy notes](https://github.com/Niko1221/Strata/blob/main/docs/SAFETY.md) say Strata has no telemetry and that local chats stay on-device; they also explain that external model services, web tools, and connected coding agents can send data to their own services. Review those boundaries, plus the selected model's license and data terms.

## Sources

- [HazratCrypto's earlier Strata post](https://x.com/HazratCrypto/status/2123990382123848073)
- [WFG8888's Chinese-language Strata post](https://x.com/wfg8888/status/2128350766750642274)
- [Official model sizing and compatibility guide](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md)
- [Official community benchmark guide and reports](https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md)
