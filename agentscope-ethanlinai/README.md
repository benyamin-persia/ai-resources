# AgentScope — Ethan Lin AI

Source: [Ethan Lin AI's X post](https://x.com/EthanLinAI/status/2126971476876366209).

The post presents AgentScope as a way to make multi-agent execution easier to inspect, highlighting ReAct agents, tools/MCP, memory, RAG, and realtime voice. It contrasts a visual tracing/debugging workflow with reading logs manually. Treat the post's “36K stars” as a time-specific promotional figure, not a durable project property.

## Project and fork

- Upstream: [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope)
- Your individual fork: [benyamin-persia/agentscope](https://github.com/benyamin-persia/agentscope) — created for this entry.
- Official docs: [docs.agentscope.io](https://docs.agentscope.io/)

The upstream README currently describes AgentScope 2.0 as a Python agent framework. It lists ReAct, a toolkit for Python tools and MCP servers, event streaming of reasoning/tool calls, context and memory middleware, permission controls, and a console UI; it also documents an agent-service layer. The upstream quickstart currently requires Python 3.11+ and gives `uv pip install agentscope` as the PyPI installation command. Check the current upstream docs for version-specific setup and compatibility.

The post mentions debugging LangChain and CrewAI agents, but does not establish that AgentScope automatically instruments arbitrary existing agents from those frameworks. Confirm integration support and required instrumentation in the official docs before adopting it for that use case.
