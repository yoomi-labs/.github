[![Yoomi — Your own AI research team.](https://raw.githubusercontent.com/yoomi-labs/yoomi/main/docs/brand/readme.png)](https://yoomi-labs.github.io/yoomi/)

Yoomi is an open-source desktop app for AI agent evaluation, inference optimization and post-training. Work with Codex or Claude Code to propose changes, compare runs and catch regressions before you ship.

**[Explore Yoomi](https://github.com/yoomi-labs/yoomi)** · [Download](https://yoomi-labs.github.io/yoomi/#download) · [Set up an agent team](https://github.com/yoomi-labs/yoomi/blob/main/docs/connect.md#run-a-team-in-yoomi) · [Python quickstart](https://github.com/yoomi-labs/yoomi/tree/main/examples/improvement#start-with-a-predictor)

## Help us decide what to ship

Yoomi Labs publishes experiments you can check yourself. Pick a result, inspect the evidence and tell us which test you would add.

- **[Replay a vLLM benchmark](https://yoomi-labs.github.io/yoomi/#batch-check)**. Batch size four raised median throughput by 49% on an NVIDIA T4 with Qwen2.5 3B. Call p95 exceeded our 100 ms limit. Change both targets and see when the decision flips.
- **[Find the regression](https://yoomi-labs.github.io/yoomi/cli-assistant/)**. Our CLI assistant scored 96/96 on development questions, then broke two previously correct answers on fresh questions.

Both replays use recorded results. You can explore them without a GPU or an account.

## Contribute to Yoomi

| If you have | A useful first contribution |
| --- | --- |
| A browser | [Reverse the voting order](https://yoomi-labs.github.io/yoomi/community/) and [propose a rule for ties](https://github.com/yoomi-labs/yoomi/issues/7). |
| Python | [Replay the benchmark on CPU](https://github.com/yoomi-labs/yoomi/tree/main/examples/inference/vllm-batching) and [suggest a regression case](https://github.com/yoomi-labs/yoomi/issues/12). |
| A GPU | [Compare 40 answers with vLLM](https://github.com/yoomi-labs/yoomi/issues/16) or [test training recovery over SSH](https://github.com/yoomi-labs/yoomi/issues/19). |

[Open tasks](https://github.com/yoomi-labs/yoomi/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22) · [Contributor guide](https://github.com/yoomi-labs/yoomi/blob/main/CONTRIBUTING.md) · [Offer a review](https://github.com/yoomi-labs/yoomi/blob/main/MAINTAINERS.md#offer-a-review)

## Explore the desktop app

[Post-training](https://yoomi-labs.github.io/yoomi/#post-training) · [Inference](https://yoomi-labs.github.io/yoomi/#inference) · [GPU profiling](https://yoomi-labs.github.io/yoomi/#profiling) · [Agent evaluation](https://yoomi-labs.github.io/yoomi/#example) · [Experiments](https://yoomi-labs.github.io/yoomi/#experiments)

[Compare CUDA kernels](https://github.com/yoomi-labs/yoomi/blob/main/docs/kernel-profiling.md#compare-a-kernel-change) · [Reuse experiment history](https://github.com/yoomi-labs/yoomi/blob/main/docs/experiment-memory.md)
