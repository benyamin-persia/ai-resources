# Agent Memory and Living-Wiki Projects — AKhomssi

- Source: [AKhomssi's X post](https://x.com/AKhomssi/status/2129721046320451636)
- Capture: Complete visible post text
- Scope: Eight projects in the author's numbered list, plus the separately linked SoMem repository and a Google research paper.
- Fork verification: All nine GitHub upstreams are paired with an individual fork under `benyamin-persia`; each personal fork's GitHub parent was checked. `supermemory` already existed; I created the other eight individually.

## Projects, in source order

| # | Project and description in the post | Upstream | Your fork |
|---:|---|---|---|
| 1 | LLM Wiki — turn document folders into an organized, interlinked, persistent knowledge base | [nashsu/llm_wiki](https://github.com/nashsu/llm_wiki) | [llm_wiki](https://github.com/benyamin-persia/llm_wiki) |
| 2 | LLM Wiki Compiler — compile raw sources into a structured, linked wiki, inspired by Karpathy's workflow | [atomicstrata/llm-wiki-compiler](https://github.com/atomicstrata/llm-wiki-compiler) | [llm-wiki-compiler](https://github.com/benyamin-persia/llm-wiki-compiler) |
| 3 | A-MEM — agent memory inspired by Zettelkasten; create and connect notes as new information arrives | [agiresearch/A-mem](https://github.com/agiresearch/A-mem) | [A-mem](https://github.com/benyamin-persia/A-mem) |
| 4 | Claude-Mem — capture and summarize Claude Code work, then retrieve useful context in later sessions | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | [claude-mem](https://github.com/benyamin-persia/claude-mem) |
| 5 | LangMem — extract useful information from conversations and update long-term agent memory | [langchain-ai/langmem](https://github.com/langchain-ai/langmem) | [langmem](https://github.com/benyamin-persia/langmem) |
| 6 | MemU — organize personal information as reusable memory for different agents | [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) | [memU](https://github.com/benyamin-persia/memU) |
| 7 | Memvid — portable, file-based memory and retrieval without a conventional vector-database stack | [memvid/memvid](https://github.com/memvid/memvid) | [memvid](https://github.com/benyamin-persia/memvid) |
| 8 | Supermemory — persistent context platform for AI applications and agents | [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) | [supermemory](https://github.com/benyamin-persia/supermemory) |
| + | SoMem — research code linked separately in the post on agents organizing their own memory | [Qi202/SoMem](https://github.com/Qi202/SoMem) | [SoMem](https://github.com/benyamin-persia/SoMem) |

## Research linked in the post

- [Self-Improvement Memory Enables Continual Recursive Self-Improvement (arXiv:2611.18856)](https://arxiv.org/abs/2611.18856) — The paper studies memory for an *agent-harness optimizer*: it records edit rationales, predicted and observed outcomes, and evaluation context so later optimization runs can reuse or revise prior work across related benchmarks or policy models. The authors report gains in their tested domains and coding continuations. This is narrower than a general-purpose persistent memory for any conversational agent; the results are research findings, not proof of universal improvement.
- [SoMem code repository](https://github.com/Qi202/SoMem) — Separate code link in the X post, not the arXiv code for the Google paper.

## Synthesis and evaluation ideas

The post's common thread is turning experience into reusable, attributed state instead of repeatedly retrieving raw context from scratch. The projects approach different layers: source-to-wiki construction (LLM Wiki and its compiler), evolving/episodic agent memory (A-MEM, Claude-Mem, LangMem, MemU), portable storage (Memvid), and application/platform context (Supermemory). These descriptions reflect the post and project positioning, not a comparative test.

For a practical comparison, measure: provenance preservation; whether memory updates are incremental and reversible; retrieval precision and stale-fact handling; cross-session/cross-agent portability; privacy and storage behavior; model/API dependence; and the effort required to inspect or edit the resulting memory. Test with a fixed set of facts and changing evidence rather than judging only by demo quality.
