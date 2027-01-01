[![Yoomi — Your own AI research team.](https://raw.githubusercontent.com/yoomi-labs/yoomi/main/docs/brand/readme.png)](https://yoomi-labs.github.io/yoomi/)

Yoomi is an open-source agent for improving AI agents, fine-tuning models and optimizing inference. Set a goal and a budget. Compare each trial with your baseline and see what got faster, what improved and what broke.

[Download for macOS, Windows or Linux](https://yoomi-labs.github.io/yoomi/#download) · **[Python quickstart](https://github.com/yoomi-labs/yoomi/tree/main/examples/improvement#start-with-a-predictor)** · [Source code](https://github.com/yoomi-labs/yoomi) · [Docs](https://github.com/yoomi-labs/yoomi/blob/main/docs/desktop.md) · [Contribute](https://github.com/yoomi-labs/yoomi/blob/main/CONTRIBUTING.md)

## Would you take 49% more throughput?

Codex suggested batching four articles at a time in vLLM on one NVIDIA T4. Throughput rose from **21.85 to 32.46 articles/s**. Yoomi checked all 256 predictions. Every answer stayed the same, including 41 mistakes. Batch p95 reached **131.3 ms**, over our 100 ms limit. We kept the baseline.

[Inspect all four rounds](https://yoomi-labs.github.io/yoomi/#vllm) · [Replay the checks on CPU](https://github.com/yoomi-labs/yoomi/tree/main/examples/inference/vllm-batching)

## What would you like to optimize?

Choose a metric, set limits and decide how many changes to try. Yoomi compares candidates on the same cases and checks the winner once on fresh cases you provide. You decide what to keep.

- [**Agents**](https://github.com/yoomi-labs/yoomi/tree/main/examples/improvement/workflow) · In a simulation with four retry policies, checking receipts raised held-out completions from **2/9 to 7/9**. The agent stayed within six calls per order and never duplicated a write.
- [**Post-training**](https://github.com/yoomi-labs/yoomi/tree/main/examples/improvement/finetune) · Training SmolLM2 longer raised its development score from **39/80 to 64/80**. It also misrouted three tickets the baseline got right and used 32 extra tokens. We kept the baseline.
- [**Inference**](https://github.com/yoomi-labs/yoomi/tree/main/examples/transfer/serving) · With one trial per search, prior results helped choose a larger cache for SmolLM2 on an Apple M4 Pro. Median warm time to first token fell from **24.87 ms to 10.40 ms**. All 24 held-out outputs matched. Setup cost 14.13 ms more.

**[Try your own predictor in Python](https://github.com/yoomi-labs/yoomi/tree/main/examples/improvement#start-with-a-predictor)** with `yoomi.experiment.run`. In the [CPU example](https://github.com/yoomi-labs/yoomi/blob/main/examples/improvement/custom.py), a limit of six comparisons per request selects a small index at **4/6** correct. Allow nine and a larger index wins at **6/6** on the same development requests.

**[Desktop Auto improve](https://github.com/yoomi-labs/yoomi/blob/main/docs/desktop-classifier.md)** uses built-in strategies to test corrections or train classifiers on recorded short-label answers.

<a name="would-you-ship-a-cli-assistant-that-scored-9696"></a>

## Worked example · Would you ship a CLI Assistant that scored 96/96?

Our assistant picks a command for each request. Yoomi tested 13 combinations of search terms proposed by Codex. On the 96 questions used for tuning, the best version fixed all 12 mistakes and cut model calls from seven to five.

On 48 questions held back, the score rose from **26/48 to 31/48**. Seven answers improved, but two broke. The assistant sent both chart exports and tool installations to the log reader. **We kept the original search.**

[Inspect all 144 answers](https://yoomi-labs.github.io/yoomi/cli-assistant/) · [Rescore the experiment](https://github.com/yoomi-labs/yoomi/blob/main/docs/cli-assistant-study.md) · [Test your own agent](https://github.com/yoomi-labs/yoomi/blob/main/docs/regression.md)

## Two more experiments on an Apple M4 Pro

- [**Can we speed up the first token?**](https://yoomi-labs.github.io/yoomi/#docs-assistant) A warm cache cut Qwen2.5’s median time to first token from **109.3 ms to 12.5 ms** after a 104.4 ms cache build. Both runs missed the same three commands.
- [**Should we train longer?**](https://yoomi-labs.github.io/yoomi/#banking77) SmolLM2 improved from **62/80 to 64/80**. All seven new errors routed transfer cancellations to the refund queue.

## Explore the app

Use [past results](https://github.com/yoomi-labs/yoomi/blob/main/docs/experiment-memory.md) to plan a training run on your GPU. Or explore these examples in your browser without an account.

- [**Post-training**](https://yoomi-labs.github.io/yoomi/#post-training) · Would you stop at step 60 if validation loss started rising?
- [**Inference**](https://yoomi-labs.github.io/yoomi/#inference) · Which setting gets all eight simulated refunds right within 250 ms?
- [**Profiling**](https://yoomi-labs.github.io/yoomi/#profiling) · How much of a 350 ms wait for the first token came from the vLLM server queue?
- [**Agents**](https://yoomi-labs.github.io/yoomi/#example) · Why did a simulated refund agent confirm payment after both receipt lookups failed?
- [**Experiments**](https://yoomi-labs.github.io/yoomi/#experiments) · How many requests need to share a prompt before caching saves time on an M4 Pro?

## Yoomi Labs

[Turn a paper into an experiment](https://yoomi-labs.github.io/yoomi/#research) or [test a GPU kernel change](https://github.com/yoomi-labs/yoomi/blob/main/docs/kernel-profiling.md#compare-a-kernel-change). [Audit a fine-tuning dataset](https://yoomi-labs.github.io/yoomi/labs/template-overlap/) where all 40 test messages reuse a training template, or [reproduce a prefix-cache experiment](https://github.com/yoomi-labs/yoomi/tree/main/examples/inference/prefix-cache) on Apple silicon.

[Propose a reproducible experiment](https://github.com/yoomi-labs/yoomi/issues/new?template=experiment.yml) · [Report a hardware test](https://github.com/yoomi-labs/yoomi/issues/new?template=compatibility.yml) · [Roadmap](https://github.com/yoomi-labs/yoomi/blob/main/ROADMAP.md)
