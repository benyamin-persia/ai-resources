# Open Code Review: hybrid automated code review

- Category: Software engineering & review
- Source: [@0xdierich](https://x.com/0xdierich) (0xdierich)
- Captured: 2026-11-30
- Source provenance: X profile link only; exact post permalink was not captured.
- Content: original explanatory notes and paraphrase of the captured post; not a verbatim transcript.

## Main idea

The upstream combines deterministic analysis pipelines and LLM review, supports several languages and offers line-level feedback. The X post claimed substantial token savings and broad bug coverage.

## Practical application

Trial on a Java/Spring sample repository and evaluate true positives, false positives, token use and runtime. Use findings as review suggestions, not automatic production changes. Keep test results and code references.

## Verification and caveats

Promotional star counts, internal history and comparative efficiency are not independently benchmarked. Upstream Apache-2.0 at check.

## Resources and fork status

| Upstream | Personal fork | Status at capture |
|---|---|---|
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | [open-code-review](https://github.com/benyamin-persia/open-code-review) | new verified |

## Related catalog

- [November 30 batch and verification history](../../ai-feed-2026-11-30/README.md)
