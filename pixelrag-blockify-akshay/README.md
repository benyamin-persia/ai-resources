# PixelRAG and Blockify — Akshay Pachaar

[Akshay Pachaar's X post](https://x.com/akshay_pachaar/status/2128835706965651752) introduces PixelRAG, a visual retrieval system that indexes screenshots of web pages and documents rather than converting everything to text chunks. It describes a pipeline using rendered image tiles, a screenshot-fine-tuned Qwen3-VL-Embedding model, and FAISS retrieval, plus a Claude Code plugin for screenshotting pages. The post also quotes Akshay's earlier article on Blockify, a separate preprocessing approach built around structured, deduplicated question-answer units called IdeaBlocks.

## Repositories and individual forks

| Project | Upstream | Your fork | License / terms |
|---|---|---|---|
| PixelRAG | [StarTrail-org/PixelRAG](https://github.com/StarTrail-org/PixelRAG) | [benyamin-persia/PixelRAG](https://github.com/benyamin-persia/PixelRAG) | Apache-2.0 |
| Blockify | [iternal-technologies-partners/blockify-agentic-data-optimization](https://github.com/iternal-technologies-partners/blockify-agentic-data-optimization) | [benyamin-persia/blockify-agentic-data-optimization](https://github.com/benyamin-persia/blockify-agentic-data-optimization) | Custom Blockify Community License; see caution below |

PixelRAG was already forked in your account and its parent was verified. Blockify was forked individually for this post and its parent was verified.

## PixelRAG

PixelRAG renders web pages, PDFs, and images into screenshot tiles, embeds the images for visual retrieval, and passes retrieved pixels to a vision-language model. The repo provides a pipeline for building and serving indexes, a hosted search API, and the `pixelshot` renderer. Its Claude Code plugin uses local screenshots to let Claude inspect rendered pages without DOM scraping; this plugin path does not require an MCP server. The repository also documents other integrations, including OpenCode.

The X post says the team indexed all of Wikipedia into 30M+ screenshots and reports up to an 18.1% gain over text-RAG baselines on text-centric QA. The linked [paper](https://arxiv.org/abs/2606.28344) describes a full-Wikipedia visual datastore of 30 million screenshot images and reports gains of up to 18.1% over text-based baselines across evaluated tasks. Separately, the repository currently says its hosted API serves a prebuilt index of 8.28 million Wikipedia pages. These refer to different artifacts/scale claims; do not treat the hosted index as the entire paper-scale 30M-screenshot corpus. The repository describes a downloaded local FAISS index as about 217 GB.

The post's statements that HTML-to-text can discard 40%+ of a page and that parser choice can shift accuracy by about 10 points are post-level claims; check the paper's evaluation and methodology before generalizing them to other corpora. Reported benchmark improvements are research results under the authors' tasks and setup, not a guarantee for every RAG workload.

## Blockify (quoted article)

The quoted [X article, “You're doing RAG wrong”](https://x.com/akshay_pachaar/status/2052743644411765230) presents Blockify as an indexing-time preprocessing step: it transforms source content into structured IdeaBlocks containing a question, answer, and metadata, then deduplicates similar units before retrieval. The linked repo includes a Claude Code skill, a distillation service, integrations, and a benchmark suite.

The article and repository report large improvements (the article says 40× smaller corpus, 3× fewer query tokens, and 2.3× better vector relevance; the repository currently lists 40× size reduction, 3.09× token efficiency, 2.29× vector search accuracy, and 78× aggregate performance). The repository's README describes its relevant comparison as an internal benchmark on 17 documents and 298 pages. Treat these as the vendor's own results, not independent validation; test the approach on representative data before adopting it.

License caution: despite being described in the post as open source, the Blockify repository's current GitHub metadata has no SPDX license and its README names a custom Blockify Community License. That license says the code is free for developers, researchers, and companies below $1M annual revenue, while organizations above that threshold need an enterprise license. Read the exact [license terms in the upstream repository](https://github.com/iternal-technologies-partners/blockify-agentic-data-optimization/blob/main/LICENSE) before using or redistributing it; a GitHub fork is not a grant of broader rights.

## Links

- [Original PixelRAG post by Akshay Pachaar](https://x.com/akshay_pachaar/status/2128835706965651752)
- [PixelRAG paper (arXiv)](https://arxiv.org/abs/2606.28344)
- [PixelRAG upstream](https://github.com/StarTrail-org/PixelRAG) · [your fork](https://github.com/benyamin-persia/PixelRAG)
- [Quoted Blockify article](https://x.com/akshay_pachaar/status/2052743644411765230)
- [Blockify upstream](https://github.com/iternal-technologies-partners/blockify-agentic-data-optimization) · [your fork](https://github.com/benyamin-persia/blockify-agentic-data-optimization)
