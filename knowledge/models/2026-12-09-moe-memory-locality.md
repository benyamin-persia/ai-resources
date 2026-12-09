# Memory locality in multi-die MoE inference

## Main idea

The post describes placing expert weights near the compute dies using them, reducing cross-die traffic. The optimization is attributed to Modal and SGLang on Rubin hardware.

## Practical implementation and evaluation

Profile memory traffic and end-to-end latency for the same workload. Check output equivalence, energy and context; do not assume applicability to consumer GPUs.

## Source evidence

- Captured record 1118; @OLDPANN; 2026-12-09T15:14:34Z; Show more expanded and content verified. Exact X status URL unavailable.
  - [Author profile (fallback)](https://x.com/OLDPANN)
  - Incomplete visible reference: modal.com/blog/reprogram…

Claims are attributed to captured posts, not independently benchmarked. No software was installed or run.

[Batch catalog](../../ai-feed-2026-12-09/README.md)
