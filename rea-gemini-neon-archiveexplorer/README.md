# REA + Gemini 4 Neon — ArchiveExplorer

Source: [ArchiveExplorer's X post](https://x.com/ArchiveExplorer/status/2127009062231376066) (November 29, 2026; video attached).

The post demonstrates using [REA](https://github.com/morluto/rea) with Google's Gemini 4 Neon in Antigravity to investigate how a feature in a locally available app works. It recommends asking the model to trace the feature function-by-function and cite code evidence. This is a workflow reference, not a benchmark or independent validation of the model claims.

## Workflow shown in the post

1. Install Antigravity and select Gemini 4 Neon.
2. Run `npx rea-agents setup --client antigravity`.
3. Choose a feature in an app available on your machine.
4. Ask the agent to use REA to explain the feature step by step, with code evidence.

The post's setup command and its claims about a 1-million-token context window and analyzing an entire code map at once are attributed to the post; I have not independently verified them. REA's current upstream README documents `npx rea-agents setup` and local analysis, but does not mention the `--client antigravity` flag. Check the current [official setup guide](https://rea.tools/) for supported clients and flags before running the post's exact command.

## Project and fork

- Upstream: [morluto/rea](https://github.com/morluto/rea)
- Your existing fork: [benyamin-persia/rea](https://github.com/benyamin-persia/rea) — verified as a fork of `morluto/rea`; no duplicate fork was created for this post.
- Package: [rea-agents on npm](https://www.npmjs.com/package/rea-agents)
- Related collection: [Local-AI Reverse-Engineering Tutorial: 35 GitHub Projects](../reverse-engineering-local-ai/README.md)

REA's upstream project says analysis runs locally and returns evidence and limitations, while the configured model provider receives the results. Only investigate software you own or are authorized to inspect, and consider what information the model provider will receive.
