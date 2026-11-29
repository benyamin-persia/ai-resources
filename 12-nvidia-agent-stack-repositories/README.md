# 12 NVIDIA and Agent-Stack Repositories — X1Kafadzhy

Source: [X1Kafadzhy's X post](https://x.com/X1Kafadzhy/status/2126730341897351437). The post groups these repositories into three parts. Its star counts are snapshots from the post and are not treated as current. Each upstream below is paired with the corresponding fork under your GitHub account; fork-parent relationships were verified individually.

## Run it safely

1. **NemoClaw** — More securely run agents such as Hermes, LangChain Deep Agents, and OpenClaw inside OpenShell.
   - Upstream: [NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw)
   - Your fork: [benyamin-persia/NemoClaw](https://github.com/benyamin-persia/NemoClaw) — forked for this post.
2. **OpenShell** — Runtime for autonomous agents.
   - Upstream: [ai-openshell/openshell](https://github.com/ai-openshell/openshell)
   - Your fork: [benyamin-persia/openshell](https://github.com/benyamin-persia/openshell) — forked for this post.
3. **garak** — LLM vulnerability scanner.
   - Upstream: [NVIDIA/garak](https://github.com/NVIDIA/garak)
   - Your fork: [benyamin-persia/garak](https://github.com/benyamin-persia/garak) — already existed; verified parent is `NVIDIA/garak`.
4. **NeMo Guardrails** — Programmable safety and security controls for LLM/agent applications.
   - Upstream: [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)
   - Your fork: [benyamin-persia/Guardrails](https://github.com/benyamin-persia/Guardrails) — forked for this post.

## Give it a brain

5. **Auto Ontology** — Semantic layer over data, with MCP support.
   - Upstream: [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)
   - Your fork: [benyamin-persia/auto-ontology](https://github.com/benyamin-persia/auto-ontology) — already existed; verified parent is `NVIDIA/auto-ontology`. See the [full Auto Ontology entry](../auto-ontology/README.md).
6. **NeMo Retriever** — Document content and metadata extraction for retrieval-augmented generation (RAG).
   - Upstream: [NVIDIA/NeMo-Retriever](https://github.com/NVIDIA/NeMo-Retriever)
   - Your fork: [benyamin-persia/NeMo-Retriever](https://github.com/benyamin-persia/NeMo-Retriever) — forked for this post.
7. **Deep Researcher Agent** — Reference blueprint for a research agent.
   - Upstream: [NVIDIA-AI-Blueprints/deep-researcher-agent](https://github.com/NVIDIA-AI-Blueprints/deep-researcher-agent)
   - Your fork: [benyamin-persia/deep-researcher-agent](https://github.com/benyamin-persia/deep-researcher-agent) — forked for this post.

## Make it a team

8. **NeMo Agent Toolkit** — Connect and optimize agent teams.
   - Upstream: [NVIDIA/NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit)
   - Your fork: [benyamin-persia/NeMo-Agent-Toolkit](https://github.com/benyamin-persia/NeMo-Agent-Toolkit) — forked for this post.
9. **NeMo Evaluator** — Reproducible model and benchmark evaluation.
   - Upstream: [NVIDIA-NeMo/Evaluator](https://github.com/NVIDIA-NeMo/Evaluator)
   - Your fork: [benyamin-persia/Evaluator](https://github.com/benyamin-persia/Evaluator) — forked for this post.
10. **NeMo Data Designer** — Synthetic data generation.
    - Upstream: [NVIDIA-NeMo/DataDesigner](https://github.com/NVIDIA-NeMo/DataDesigner)
    - Your fork: [benyamin-persia/DataDesigner](https://github.com/benyamin-persia/DataDesigner) — forked for this post.
11. **NeMo RL** — Reinforcement-learning toolkit for model training.
    - Upstream: [NVIDIA-NeMo/RL](https://github.com/NVIDIA-NeMo/RL)
    - Your fork: [benyamin-persia/RL](https://github.com/benyamin-persia/RL) — forked for this post.
12. **Dynamo** — Distributed inference serving framework.
    - Upstream: [ai-dynamo/dynamo](https://github.com/ai-dynamo/dynamo)
    - Your fork: [benyamin-persia/dynamo](https://github.com/benyamin-persia/dynamo) — forked for this post.

The post's suggested starting trio is NemoClaw, garak, and Auto Ontology. That is the author's recommendation, not an independent ranking. Review each repository's current requirements, license, security posture, and maintenance status before deployment; a fork is a copy for tracking/contribution, not an endorsement or secure configuration.
