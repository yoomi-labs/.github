[![Yoomi — Your personal agent for AI engineering.](https://raw.githubusercontent.com/yoomi-labs/yoomi/main/docs/brand/readme.png)](https://yoomi-labs.github.io/yoomi/)

Turn research into code, train models, speed up inference, and build agents with Yoomi. It works with Codex and Claude Code, learning from your experiments to decide what to try next.

[Download for macOS, Windows or Linux](https://yoomi-labs.github.io/yoomi/#download) · [Source code](https://github.com/yoomi-labs/yoomi) · [Docs](https://github.com/yoomi-labs/yoomi/blob/main/docs/desktop.md) · [Contribute](https://github.com/yoomi-labs/yoomi/blob/main/CONTRIBUTING.md)

## What does Yoomi learn about your project?

Give Yoomi a goal, such as “cut latency without breaking any answers.” It can [turn a paper into a test](https://yoomi-labs.github.io/yoomi/#research), [draft a GPU kernel change](https://github.com/yoomi-labs/yoomi/blob/main/docs/kernel-profiling.md#compare-a-kernel-change), and compare results on the same tasks. Your evals, failure cases, and [experiment history](https://github.com/yoomi-labs/yoomi/blob/main/docs/experiment-memory.md) stay with the project when you switch coding agents.

## Two experiments on an Apple M4 Pro

- [Fine-tune a ticket router](https://yoomi-labs.github.io/yoomi/#banking77). Codex suggested more training. SmolLM2 improved from 62/80 to 64/80. Yoomi found 9 fixes and 7 new mistakes, all transfer cancellations sent to the refund queue.
- [Speed up a docs assistant](https://yoomi-labs.github.io/yoomi/#docs-assistant). A warm cache cut Qwen2.5’s median time to first token from 109.3 to 12.5 ms after a 104.4 ms cache build. Both runs got the same 9 of 12 questions right.

## Explore the app

Fine-tune models and test serving configurations on your own hardware. Try these examples in your browser without a GPU or an account.

- [**Post-training**](https://yoomi-labs.github.io/yoomi/#post-training) · Would you stop at step 60 if validation loss started rising?
- [**Inference**](https://yoomi-labs.github.io/yoomi/#inference) · Which setting gets all eight simulated refunds right within 250 ms?
- [**Profiling**](https://yoomi-labs.github.io/yoomi/#profiling) · How much of a 350 ms wait for the first token came from the vLLM server queue?
- [**Agents**](https://yoomi-labs.github.io/yoomi/#example) · Why did a simulated refund agent confirm payment after both receipt lookups failed?
- [**Experiments**](https://yoomi-labs.github.io/yoomi/#experiments) · How many requests need to share a prompt before caching saves time on an M4 Pro?

## Yoomi Labs

[Audit a fine-tuning dataset](https://yoomi-labs.github.io/yoomi/labs/template-overlap/) where all 40 test messages reuse a training template, or [reproduce a prefix-cache experiment](https://github.com/yoomi-labs/yoomi/tree/main/examples/inference/prefix-cache) on Apple silicon.

[Propose a reproducible experiment](https://github.com/yoomi-labs/yoomi/issues/new?template=experiment.yml) · [Report a hardware test](https://github.com/yoomi-labs/yoomi/issues/new?template=compatibility.yml) · [Roadmap](https://github.com/yoomi-labs/yoomi/blob/main/ROADMAP.md)
