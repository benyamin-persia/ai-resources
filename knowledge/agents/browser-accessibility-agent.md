# Agent Browser: accessible browser control

- Category: Agent architectures & automation
- Source: [@dextune](https://x.com/dextune) (DEXTUNE)
- Captured: 2026-11-30
- Source provenance: X profile link only; exact post permalink was not captured.
- Content: original explanatory notes and paraphrase of the captured post; not a verbatim transcript.

## Main idea

A Rust CLI exposes compact browser accessibility snapshots and element references. Sessions retain a browser between commands, and locators can use text, CSS, XPath and semantic information.

## Practical application

For BRDC, use an accessibility-first control loop: snapshot, select an element, perform the action, verify the resulting state. Use screenshots only when accessible elements are missing. Keep a session per browser and log unsuccessful actions instead of blindly retrying.

## Verification and caveats

Browser automation is distinct from Android UI Automator. The post's reliability claims have not been tested on our devices. Do not interpret an accessible snapshot as proof of a successful click.

## Resources and fork status

| Upstream | Personal fork | Status at capture |
|---|---|---|
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | [agent-browser](https://github.com/benyamin-persia/agent-browser) | new verified |

## Related catalog

- [November 30 batch and verification history](../../ai-feed-2026-11-30/README.md)
