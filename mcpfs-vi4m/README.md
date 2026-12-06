# MCPFS — MCP Servers as a Read-Only Filesystem

- Source: [Marcin Kliks's X post](https://x.com/vi4m/status/2129239198095843615)
- Upstream: [openai/mcpfs](https://github.com/openai/mcpfs)
- Your individual fork: [benyamin-persia/mcpfs](https://github.com/benyamin-persia/mcpfs)
- Fork status: Created individually for this entry; GitHub reports `openai/mcpfs` as the parent.
- License: Apache-2.0 (as shown by the upstream repository).

## What it does

The upstream describes MCPFS as a developer demo that exposes one or more MCP servers through a read-only filesystem. MCP resources and skills appear as files; tools can be inspected and invoked as shell commands. It supports local Linux FUSE mounts and serving a filesystem to a Linux guest via vhost-user virtio-fs. This offers a filesystem-oriented way to browse and use MCP capabilities, rather than a replacement for MCP itself.

The post jokes through a succession of “X is dead, long live Y” shifts—MCP, Skills, Plugins, Skills over MCP, then MCPFS—and says the author is trying to make sense of the changing agent-engineering landscape. Its attached diagram depicts this same humorous progression. It is not a technical claim that the preceding standards or patterns are actually obsolete.

## Compatibility and safety caveats

The upstream README explicitly says this is a developer demo and is not production-ready. It currently targets Linux with Rust/Cargo; FUSE use requires Linux FUSE support. The README cautions users to mount only trusted MCP servers because discovery runs immediately at mount time, and tool calls can have remote effects. Use secure HTTPS when sending bearer tokens; the upstream warns HTTP transmits them in cleartext. Review the project README and threat model before experimenting.
