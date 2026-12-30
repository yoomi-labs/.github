[![Yoomi — Your own AI research team.](https://raw.githubusercontent.com/yoomi-labs/yoomi/main/docs/brand/readme.png)](https://yoomi-labs.github.io/yoomi/)

Yoomi is an open-source agent that fine-tunes models, benchmarks inference and checks each answer for regressions. Give it one GPU and a night to train. In the morning, see what improved, what broke and which settings to keep.

[Download for macOS, Windows or Linux](https://yoomi-labs.github.io/yoomi/#download) · [Source code](https://github.com/yoomi-labs/yoomi) · [Docs](https://github.com/yoomi-labs/yoomi/blob/main/docs/desktop.md) · [Contribute](https://github.com/yoomi-labs/yoomi/blob/main/CONTRIBUTING.md)

## “I have one GPU and eight hours. Can we do better?”

Start with a completed run. [Approve a training plan](https://github.com/yoomi-labs/yoomi/blob/main/docs/post-training.md#auto-training) with a budget of three trials in eight hours. Yoomi changes one setting at a time and compares the same practice questions. The local planner, Codex or Claude Code can choose the next trial using [past results](https://github.com/yoomi-labs/yoomi/blob/main/docs/experiment-memory.md). You decide which changes to keep.

## Two real decisions on an Apple M4 Pro

- [**Can we make a CLI assistant faster?**](https://yoomi-labs.github.io/yoomi/#docs-assistant) A warm cache cut Qwen2.5’s median time to first token from **109.3 ms to 12.5 ms**, after a 104.4 ms cache build. Both runs failed the release check on the same 3 commands.
- [**Should we keep the higher score?**](https://yoomi-labs.github.io/yoomi/#banking77) SmolLM2 improved from **62/80 to 64/80**. Yoomi found 7 new mistakes, all transfer cancellations sent to the refund queue. We kept the original model.

## Explore the app

Fine-tune models and test serving configurations on your own hardware. Try these examples in your browser without a GPU or an account.

- [**Post-training**](https://yoomi-labs.github.io/yoomi/#post-training) · Would you stop at step 60 if validation loss started rising?
- [**Inference**](https://yoomi-labs.github.io/yoomi/#inference) · Which setting gets all eight simulated refunds right within 250 ms?
- [**Profiling**](https://yoomi-labs.github.io/yoomi/#profiling) · How much of a 350 ms wait for the first token came from the vLLM server queue?
- [**Agents**](https://yoomi-labs.github.io/yoomi/#example) · Why did a simulated refund agent confirm payment after both receipt lookups failed?
- [**Experiments**](https://yoomi-labs.github.io/yoomi/#experiments) · How many requests need to share a prompt before caching saves time on an M4 Pro?

## Yoomi Labs

[Turn a paper into an experiment](https://yoomi-labs.github.io/yoomi/#research) or [test a GPU kernel change](https://github.com/yoomi-labs/yoomi/blob/main/docs/kernel-profiling.md#compare-a-kernel-change). [Audit a fine-tuning dataset](https://yoomi-labs.github.io/yoomi/labs/template-overlap/) where all 40 test messages reuse a training template, or [reproduce a prefix-cache experiment](https://github.com/yoomi-labs/yoomi/tree/main/examples/inference/prefix-cache) on Apple silicon.

[Propose a reproducible experiment](https://github.com/yoomi-labs/yoomi/issues/new?template=experiment.yml) · [Report a hardware test](https://github.com/yoomi-labs/yoomi/issues/new?template=compatibility.yml) · [Roadmap](https://github.com/yoomi-labs/yoomi/blob/main/ROADMAP.md)
