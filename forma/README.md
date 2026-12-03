# Forma — Pure-Rust 3D Modeling for AI Agents

[HazratCrypto's X post](https://x.com/HazratCrypto/status/2128306639199764701) highlights Forma as a lightweight, agent-oriented alternative for scripted 3D mesh and part modeling.

| Item | Details |
|---|---|
| Upstream repository | [wrong-nebula/forma](https://github.com/wrong-nebula/forma) |
| Your individual fork | [benyamin-persia/forma](https://github.com/benyamin-persia/forma) |
| License | GPL-3.0 |
| Main interfaces | Rust CLI, WebAssembly/npm package, MCP server, and an agent skill |
| Modeling approach | Declarative Forma-Pipe syntax for polyhedral geometry, mesh operations, and CSG |
| Rendering | Built-in CPU-based studio preview; no GPU required for the preview renderer |
| Export formats | GLB, STEP, 3MF, STL, OBJ, SVG, PNG; BLEND through an optional Blender bridge |

Forma targets headless, programmatic mesh and CAD-style part generation for agents. It is not a replacement for Blender's full interactive modeling, animation, materials, and production-rendering environment. The upstream documents its own comparison benchmarks against headless Blender; treat the speed, memory, token, and pass-rate figures as maintainer-reported results rather than independently verified benchmarks.

The X post's graphic says the native binary is 1.2 MB. The current upstream README describes approximately 1.7–1.8 MB native and approximately 0.8 MB WASM, so binary-size figures vary by build/version and should not be treated as fixed specifications.

## References

- [Original X post by HazratCrypto](https://x.com/HazratCrypto/status/2128306639199764701)
- [Forma upstream repository and documentation](https://github.com/wrong-nebula/forma)
- [Your fork](https://github.com/benyamin-persia/forma)
