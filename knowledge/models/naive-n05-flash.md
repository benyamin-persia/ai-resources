# Naive N0.5 Flash MoE model lead

- Category: Models, speech & image inference
- Source: [@CallMeDiegoJr](https://x.com/CallMeDiegoJr) (CallMeDiegoJr)
- Captured: 2026-11-30
- Source provenance: X profile link only; exact post permalink was not captured.
- Content: original explanatory notes and paraphrase of the captured post; not a verbatim transcript.

## Main idea

The author reports experimenting with an open-weight Chinese MoE model with claimed 309B total and 15.5B active parameters, one-million-token context and a hybrid sparse/sliding-window attention approach. They report differing compatibility across coding harnesses and better English response style than Persian.

## Practical application

Identify the exact checkpoint and quantization. Compare actual time-to-first-token, decoding rate, Persian accuracy and coding reliability on the same prompts. Do not equate active parameter count with the RAM needed to store all expert weights.

## Verification and caveats

Reported 2,000–3,000 tokens/s are unverified hosted measurements, not local hardware performance. Exact Hugging Face model path was truncated.

## Resources and fork status

No verified GitHub repository associated with this specific post; no fork attempted.

### Other source links

- https://huggingface.co/NaiveAI
- https://ultrafast.naive.ai

## Related catalog

- [November 30 batch and verification history](../../ai-feed-2026-11-30/README.md)
