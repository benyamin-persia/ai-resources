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


## Next-1000 target — bounded fast UI scan

Native X AI tab, Android UI Automator compressed XML, local Python batching, and GitHub metadata checks only. **10 additional posts captured**, six expansions succeeded, five attempts remained incomplete, and 12 scan passes completed. The 1,000-post target is not complete. Feed ordering and exact post IDs were not verified; profile links are provenance leads. URLs shortened in the app were resolved by matching the project name and owner on GitHub. All forks below were checked for their upstream parent; no duplicate forks created for verified matches. Claims in tweets are not independently benchmarked.

### 3D roadmap — @kenonews

Discovery: https://x.com/kenonews

| Upstream | Personal fork | Status | Use |
|---|---|---|---|
| [elithril/blender-kiln](https://github.com/elithril/blender-kiln) | [blender-kiln](https://github.com/benyamin-persia/blender-kiln) | new, parent verified | AI-assisted Blender modeling; MIT |
| [lightningpixel/modly](https://github.com/lightningpixel/modly) | [modly](https://github.com/benyamin-persia/modly) | existing, parent verified | Local GPU-based 3D generation; license requires review |
| [carson-katri/dream-textures](https://github.com/carson-katri/dream-textures) | [dream-textures](https://github.com/benyamin-persia/dream-textures) | new, parent verified | Stable Diffusion textures in Blender; GPL-3.0 |
| [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) | [UniRig](https://github.com/benyamin-persia/UniRig) | new, parent verified | Automatic skeletal rigging; MIT |
| [google/model-viewer](https://github.com/google/model-viewer) | [model-viewer](https://github.com/benyamin-persia/model-viewer) | new, parent verified | Interactive 3D and AR web viewer; Apache-2.0 |

### Other repository posts — @0xdierich and @mikenevermiss

Discovery: https://x.com/0xdierich

| Upstream | Personal fork | Status | Use |
|---|---|---|---|
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [open-code-review](https://github.com/benyamin-persia/open-code-review) | new, parent verified | Hybrid automated code review; Apache-2.0; discovery @0xdierich |
| [webbrain-one/webbrain](https://github.com/webbrain-one/webbrain) | [webbrain](https://github.com/benyamin-persia/webbrain) | new, parent verified | Browser agent; license requires review; discovery https://x.com/mikenevermiss |

### 20 motion and video projects — @wanerfu

Discovery: https://x.com/wanerfu

| Upstream | Personal fork | Status | Use |
|---|---|---|---|
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | [hyperframes](https://github.com/benyamin-persia/hyperframes) | existing, parent verified | HTML video rendering |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | [remotion-dev-skills](https://github.com/benyamin-persia/remotion-dev-skills) | new, parent verified | React video agent skills; license not confirmed |
| [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | [gsap-skills](https://github.com/benyamin-persia/gsap-skills) | existing, parent verified | Animation agent skills |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | [mcp-for-blender](https://github.com/benyamin-persia/mcp-for-blender) | existing, parent verified | Blender MCP integration |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | [three.js](https://github.com/benyamin-persia/three.js) | existing, parent verified | Web 3D |
| [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | [react-three-fiber](https://github.com/benyamin-persia/react-three-fiber) | existing, parent verified | React 3D |
| [theatre-js/theatre](https://github.com/theatre-js/theatre) | [theatre](https://github.com/benyamin-persia/theatre) | existing, parent verified | Animation sequencing |
| [juliangarnier/anime](https://github.com/juliangarnier/anime) | [anime](https://github.com/benyamin-persia/anime) | existing, parent verified | Animation timelines |
| [motion-canvas/motion-canvas](https://github.com/motion-canvas/motion-canvas) | [motion-canvas](https://github.com/benyamin-persia/motion-canvas) | existing, parent verified | Programmatic explainers |
| [ManimCommunity/manim](https://github.com/ManimCommunity/manim) | [manim](https://github.com/benyamin-persia/manim) | existing, parent verified | Mathematical animation |
| [airbnb/lottie-web](https://github.com/airbnb/lottie-web) | [lottie-web](https://github.com/benyamin-persia/lottie-web) | existing, parent verified | Vector animation |
| [motiondivision/motion](https://github.com/motiondivision/motion) | [motion](https://github.com/benyamin-persia/motion) | existing, parent verified | UI animation |
| [liabru/matter-js](https://github.com/liabru/matter-js) | [matter-js](https://github.com/benyamin-persia/matter-js) | new, parent verified | 2D physics |
| [dimforge/rapier](https://github.com/dimforge/rapier) | [rapier](https://github.com/benyamin-persia/rapier) | new, parent verified | Physics engine |
| [tsparticles/tsparticles](https://github.com/tsparticles/tsparticles) | [tsparticles](https://github.com/benyamin-persia/tsparticles) | new, parent verified | Particles |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | [video-shotcraft](https://github.com/benyamin-persia/video-shotcraft) | new, parent verified | Video production skills |
| [processing/p5.js](https://github.com/processing/p5.js) | [p5.js](https://github.com/benyamin-persia/p5.js) | new, parent verified | Creative coding |
| [FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg) | [FFmpeg](https://github.com/benyamin-persia/FFmpeg) | existing, parent verified | Media processing |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | [impeccable](https://github.com/benyamin-persia/impeccable) | existing, parent verified | UI design refinement |
| [anthropics/skills](https://github.com/anthropics/skills) | [anthropics-skills](https://github.com/benyamin-persia/anthropics-skills) | new, parent verified | Agent skills; license not confirmed |

### Further leads from tweet text (not independently verified)

- [@maysamlotfi](https://x.com/maysamlotfi): Bina 4, a claimed compact Persian OCR model; exact repository/model URL not captured. Potentially valuable for Persian OCR evaluation; reported accuracy and parameter count require verification.
- [@CallMeDiegoJr](https://x.com/CallMeDiegoJr): Naive N0.5 Flash open-weight MoE model; [NaiveAI on Hugging Face](https://huggingface.co/NaiveAI) and [ultrafast.naive.ai](https://ultrafast.naive.ai) were mentioned. Speed, parameter counts and availability are unverified.
- [@hunterchi20](https://x.com/hunterchi20): Qwen-Audio-3.1-Live claimed simultaneous listening, response generation and tool execution; exact model link not captured.
- [@GaoShanZkk](https://x.com/GaoShanZkk): reported 28 Blender skills; actual repository link was said to be in comments and was not captured. No speculative fork created.
- [@ArchiveExplorer](https://x.com/ArchiveExplorer): planner/reader/verifier workflow for authorized code analysis, with file-and-line evidence and explicit uncertainties; no exact repo link captured.
- [@MatrixTeam403](https://x.com/MatrixTeam403): mentioned [argoai.top](https://argoai.top); service, free quota, privacy and trustworthiness unverified. No site visit or signup.

**Batch totals:** 27 upstream repositories checked, 13 new forks, 14 existing forks verified. Scan records saved locally in `~/ai-feed-next-1000.jsonl`; display density restored. No external non-GitHub research sites intentionally opened.
