# 10 AI Reverse-Engineering Repositories — Cabbitar

Source: [Cabbitar's X post](https://x.com/cabbitar/status/2127090628626653185) (November 2026; includes a graphic/video and follow-up material).

The post collects ten GitHub projects for connecting reverse-engineering, runtime inspection, and binary-analysis tools to Claude. The descriptions below summarize the post; capabilities and compatibility can vary by project version.

| # | Project | Role | Upstream | Your individual fork |
|---|---|---|---|---|
| 1 | GhidraMCP | Connect Claude to Ghidra for decompilation and firmware analysis. | [LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP) | [GhidraMCP](https://github.com/benyamin-persia/GhidraMCP) |
| 2 | REA | Agent tools for app, binary, and runtime-behavior investigations. | [morluto/rea](https://github.com/morluto/rea) | [rea](https://github.com/benyamin-persia/rea) |
| 3 | frida-mcp | Use Frida to inspect a running app. | [dnakov/frida-mcp](https://github.com/dnakov/frida-mcp) | [frida-mcp](https://github.com/benyamin-persia/frida-mcp) |
| 4 | IDA Pro MCP | MCP/plugin integration for IDA Pro. | [mrexodia/ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp) | [ida-pro-mcp](https://github.com/benyamin-persia/ida-pro-mcp) |
| 5 | Craft Anything | Study a reference and build/compare an independent implementation. | [storytold/craft-anything](https://github.com/storytold/craft-anything) | [craft-anything](https://github.com/benyamin-persia/craft-anything) |
| 6 | radare2-mcp | Drive radare2 analysis through an MCP integration. | [radareorg/radare2-mcp](https://github.com/radareorg/radare2-mcp) | [radare2-mcp](https://github.com/benyamin-persia/radare2-mcp) |
| 7 | jadx-ai-mcp | Bring Android APK/Java analysis into an agent workflow. | [zinja-coder/jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp) | [jadx-ai-mcp](https://github.com/benyamin-persia/jadx-ai-mcp) |
| 8 | mitmproxy | Inspect and record application network traffic; the post suggests handing HAR captures to REA. | [mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy) | [mitmproxy](https://github.com/benyamin-persia/mitmproxy) |
| 9 | Binary Ninja MCP | Connect Binary Ninja analysis to Claude Code. | [fosdickio/binary_ninja_mcp](https://github.com/fosdickio/binary_ninja_mcp) | [binary_ninja_mcp](https://github.com/benyamin-persia/binary_ninja_mcp) |
| 10 | Awesome AI Reverse Engineering | Directory of AI-assisted reverse-engineering resources. | [zhuyansen/awesome-ai-reverse-engineering](https://github.com/zhuyansen/awesome-ai-reverse-engineering) | [awesome-ai-reverse-engineering](https://github.com/benyamin-persia/awesome-ai-reverse-engineering) |

The post recommends starting with REA and gives `npx rea-agents setup`. Five of these forks already existed; the five missing forks were created individually for this collection, one repository at a time.

Use these tools only on software and systems you own or are authorized to inspect. Captures, binaries, and agent outputs may contain secrets or personal data; do not expose them to a model/provider unless you have reviewed the data-handling implications. For REA setup details see the [upstream README](https://github.com/morluto/rea).
