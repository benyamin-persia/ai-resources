# AI feed resources — November 30, 2026

Collected from the X AI tab on Pixel 8 Pro using Android UI Automator. This is a partial scan, not a complete timeline export.

## RAG-Anything

- Discovery: [Brady Long (@thisguyknowsai)](https://x.com/thisguyknowsai), a post displayed as 14 hours old. The expanded text named RAG-Anything; the exact status URL was not captured.
- [Upstream repository](https://github.com/HKUDS/RAG-Anything) → [personal fork](https://github.com/benyamin-persia/RAG-Anything). New fork created individually on November 30; GitHub API confirmed `fork: true` and `parent.full_name: HKUDS/RAG-Anything`.
- Metadata at check: 25,143 stars, MIT, not archived.
- Multimodal document retrieval and question answering built on LightRAG; supports ingestion of mixed text, images, tables and equations, and graph-based relationships. See [upstream documentation](https://github.com/HKUDS/RAG-Anything#readme), [technical report](https://arxiv.org/abs/2510.12323), and [PyPI package](https://pypi.org/project/raganything/).
- Potential use: OCR-enriched archives and document search. Test Persian OCR accuracy, parser coverage, model/embedding requirements and compute costs before deployment. No runtime benchmark was performed.

## Other observed resource (unverified lead)

An article encountered during the scan advertised a promotional free API for a modified DeepSeek model at [oneaiapikey.com](https://oneaiapikey.com/). Availability, advertised limits, operator trustworthiness, privacy and model provenance have not been verified. It is a hosted service, not a repository; no fork or signup was attempted. Do not send credentials or private data to an unverified provider.


## Follow-up scan: native X AI tab only

The Android UI Automator scan captured text from 13 posts over 32 scrolling passes. Nine expansion operations succeeded, and 15 other distinct expansion attempts remained incomplete. This is not a verified set of the latest 100 posts: X's ranked feed is not necessarily chronological. Exact post IDs were not captured, so author profile URLs below are provenance leads, not direct post permalinks. External websites were not intentionally opened for research; external links are recorded from the tweet text only. Repository names were resolved against GitHub metadata and fork parent relationships were individually checked.

| Source account | Upstream | Personal fork | Status | Use |
|---|---|---|---|---|
| [@dextune](https://x.com/dextune) | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | [agent-browser](https://github.com/benyamin-persia/agent-browser) | New, verified; Apache-2.0; 54,813 stars | Browser accessibility snapshots and CLI automation for agents. |
| [@mingzi206](https://x.com/mingzi206) | [aicodeking/leanrea](https://github.com/aicodeking/leanrea) | [leanrea](https://github.com/benyamin-persia/leanrea) | Existing, verified; MIT | Compact CLI-based reverse-engineering skill; source post named the project, canonical URL resolved by GitHub search. Use only for authorized analysis; advertised benchmarks not independently tested. |
| [@Chenfacai0](https://x.com/Chenfacai0) | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | [ffmpeg-skill](https://github.com/benyamin-persia/ffmpeg-skill) | Existing, verified; MIT; 13,040 stars | Local media editing tools with MCP integration. |
| [@EthanLinAI](https://x.com/EthanLinAI) | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | [scientific-agent-skills](https://github.com/benyamin-persia/scientific-agent-skills) | New, verified; MIT; 59,068 stars | Agent skills for scientific research and data analysis. GitHub resolved the older repository name from the post to the canonical name. |
| [@RoundtableSpace](https://x.com/RoundtableSpace) | [fabio-rovai/open-ontologies](https://github.com/fabio-rovai/open-ontologies) | [open-ontologies](https://github.com/benyamin-persia/open-ontologies) | New, verified; MIT; 3,164 stars | Ontology change planning, validation, rollback and impact analysis. |
| [@hgg1668](https://x.com/hgg1668) | [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | [VoxCPM](https://github.com/benyamin-persia/VoxCPM) | Existing, verified; 43,366 stars | Multilingual text-to-speech and voice design; use voice cloning only with consent. |

### Useful non-repository leads from the posts

- [@hunterchi20](https://x.com/hunterchi20): described AI-assisted pull request security checks and merge gating. Pricing, beta availability and exact implementation were not independently verified.
- [@RealMarvelX](https://x.com/RealMarvelX): described a pattern for separating strong planning models from cheaper executor models. Specific Antigravity model names/settings were not verified.
- [@SlipperyGem](https://x.com/SlipperyGem): mentioned a pruned Kandinsky ImageSR 2.0 model for faster upscaling; exact link not captured.
- [@crowllmapi](https://x.com/crowllmapi): [crowllm.com](https://crowllm.com), hosted model API; pricing and availability unverified. No signup or paid use.
- [@pushpendratips](https://x.com/pushpendratips): a 30-link directory copied as link references only, not as verified free-service recommendations.

| Category | Links visible in the expanded tweet |
|---|---|
| Images | [Raphael](https://raphael.ai), [Krea](https://krea.ai), [Magnific](https://magnific.ai), [Clipdrop](https://clipdrop.co), [Remove.bg](https://remove.bg), [Cleanup Pictures](https://cleanup.pictures) |
| Audio and video | [ElevenLabs](https://elevenlabs.io), [Suno](https://suno.com), [Runway](https://runwayml.com), [Kling](https://klingai.kuaishou.com), [D-ID](https://d-id.com), [SadTalker](https://sadtalker.ai), [Opus](https://opus.pro), [Musiio](https://musiio.com), [DeepSwap](https://deepswap.ai) |
| Coding and prototyping | [Cursor](https://cursor.com), [Bolt](https://bolt.new), [v0](https://v0.app), [Replit](https://replit.com), [Uizard](https://uizard.io) |
| Writing and visuals | [Napkin](https://napkin.ai), [Gamma](https://gamma.app), [Notion AI](https://notion.com/product/ai), [Jasper](https://jasper.ai/free) |
| Search and models | [Perplexity](https://perplexity.ai), [Phind](https://phind.com), [Poe](https://poe.com), [Hugging Face Spaces](https://huggingface.co/spaces), [Claude](https://claude.ai) |
| Transcription | [Otter](https://otter.ai) |

The directory URLs are unverified leads from the post. No claims about free quotas, service quality, pricing, privacy, or availability are endorsed. No external site was intentionally visited to validate them.

### Follow-up totals

- New forks: 3. Existing parent-verified forks: 3.
- Captured posts: 13/100; 9 expansions succeeded, 15 remained incomplete.
- Device display density restored. The bounded scan ended before the target was reached.
