# Uzu, DFlash, and Weaver — Avi Chawla

Sources: [Avi Chawla's post](https://x.com/_avichawla/status/2128041351455670658) and the [quoted technical article by Akshay Pachaar](https://x.com/i/article/2108246386538094592), “Karpathy’s Trick for Faster Local LLMs, finally has a proper solution.”

## Repository and fork

- **Upstream:** [trymirai/uzu](https://github.com/trymirai/uzu)
- **Your individual fork:** [benyamin-persia/uzu](https://github.com/benyamin-persia/uzu)
- **License:** MIT

The post describes Uzu's DFlash + Weaver speculative-decoding workflow: DFlash drafts token candidates in parallel, Weaver selects coherent continuations, and the target model verifies a tree of candidates. Uzu's public source tree includes DFlash and Weaver components.

## Results, attributed to their sources

- Avi reports a Qwen3.5 9B prompt taking 42 seconds without speculative decoding, 30 seconds with regular speculative decoding, and 11 seconds with DFlash + Weaver on an M5 MacBook Pro.
- The quoted article gives a separate 92–117 tokens/second result on its M5 setup. These are source-reported measurements, not independent benchmarks, and should not be treated as interchangeable or generalized to other devices.
- The cited [Trees from Marginals paper](https://arxiv.org/abs/2607.06763) introduces Weaver and reports its own experimental results. Paper benchmarks, the article's measurements, and Avi's demonstration use different setups; compare their methods and conditions before drawing performance conclusions.

The article also links model checkpoints and a quantization write-up; those are Hugging Face and web resources rather than additional GitHub repositories to fork. The source post's directly linked GitHub project is Uzu.
