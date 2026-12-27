# Model

[SenseNova Loop 9B](https://huggingface.co/sensenova/SenseNova-Loop-9B), the full release of 17 November 2026, as text-only
GGUF files. Three are from the runtime fork's author,
[guideboardlabs/SenseNova-Loop-9B-GGUF](https://huggingface.co/guideboardlabs/SenseNova-Loop-9B-GGUF), and one, which keeps
the model's MTP head, from [drofn/SenseNova-Loop-9B-8GB-v3-GGUF](https://huggingface.co/drofn/SenseNova-Loop-9B-8GB-v3-GGUF).
Each file is pinned to a commit of its repository and to its SHA-256 checksum.

| | `Q4_K_M` | `Q4_0` | `Q3_K_M` | `Q4_K_MTP` |
|---|---|---|---|---|
| **Weights** | 5.63 GB | 5.33 GB | 4.64 GB | 6.19 GB |
| **Inside** | Q4_K, Q6_K | Q4_0 | Q3_K and up | Q4_K, Q5_K and Q8_0, with an importance matrix |
| **MTP head** | No | No | No | Yes: see [MTP](#mtp) |
| **Model id in pi** | `sensenova-loop-9b-q4-k-m` | `sensenova-loop-9b-q4-0` | `sensenova-loop-9b-q3-k-m` | `sensenova-loop-9b-q4-k-mtp` |
| **Default on** | more than 11 GB | | 11 GB or less | |

The convolution kernels, norms and routers stay in FP32 in all four. The looped block is stored once, and the runtime
reuses it for the second pass, so the files are 36% smaller than storing it twice. Vision is not in these files, so
this setup is text only.

**Other GGUF files of this model do not load here.** [SenseNova's own](https://huggingface.co/sensenova/SenseNova-Loop-9B-GGUF),
and the many made like them, follow its [llama.cpp pull request](https://github.com/ggml-org/llama.cpp/pull/32588), which
names and merges the tensors differently. This fork has Metal kernels for the routing, and that pull request does not, so this
repository will move to those files when llama.cpp can run them on Metal as well.

## Coming from the Preview

This repository served SenseNova Loop 9B Preview until December 2026. The release has the same architecture, chat template
and sampling, and SenseNova reports better scores on all seven benchmarks it compares, such as 59.55 against 40.45 on
Terminal-Bench 2.1. What changes for you:

- `./loop setup` builds the newer runtime and downloads the release. Your `.env` and pi's settings still work.
- `IQ3_M`, the Preview's file with the MTP head, is now `Q4_K_MTP`, which is 1.1 GB larger. An `.env` that asks for `IQ3_M`
  gets `Q4_K_MTP`, with a note.
- `./loop use cpu` and `metal` are gone. See [Metal](metal.md).
- The Preview's files stay in `models/`, several GB each. `./loop models` says so while they are there. Delete them when
  you no longer want them.
- The runtime's old build stays in `.runtime/llama/`, in a folder that starts with `fad174ecd8bf`. You can delete that too.

## Switching

```sh
./loop models          # list them, and which is downloaded and running
./loop use Q4_0        # switch to Q4_0
./loop use 32K         # a 32K context, on the same quant
./loop use Q3_K_M 16K  # both
./loop use auto        # back to the context by RAM
./loop use mtp         # Q4_K_MTP, with MTP speculative decoding
./loop use nomtp       # the same file, without it
```

To choose the context from a list, with the memory that each size needs for the selected quant, run `./loop ctx`:

```
The server serves Q4_K_M with a 16384-token context.
The GPU may use about 12 GB of this Mac's 16 GB. Estimated memory for each context:
  1)    8K  about 5.9 GB
  2)   16K  about 6.4 GB   (current, default for this Mac)
  3)   32K  about 7.2 GB
  4)   64K  about 9.0 GB
  5)  128K  about 12.5 GB   (too big)
  6)  256K  about 19.5 GB   (too big)
  7)  512K  about 33.5 GB   (too big)
  a) auto: by RAM, now 16K
Choose 1-7 or a, or press Enter to keep it:
```

Your choice goes through `use`, so it is kept, and the old server comes back if the new one fails. `./loop ctx 32K`
chooses without the list. See [Long contexts](#what-is-not-known-yet) for how far this has been tested.

`use` takes a quant, a context, and `mtp` or `nomtp`, in any order, and keeps the rest as it is. It:

1. warns if the setup looks too big for the Mac's memory;
2. builds and downloads what is missing, while the running server keeps serving;
3. writes the choice to `.env`, so `./loop` and every other command use it from then on;
4. restarts the server with it. If the new server does not start, `.env` and the previous server come back, and the
   failed server's log is kept in `.state/server.failed.log`.

There is nothing to set by hand. A `LOOP_QUANT` exported in your shell still wins over `.env`, so `use` tells you if
your shell sets one.

The next time pi starts, detection finds the new model and makes it the default. In a pi that is already open, run
`./loop detect` in another terminal, then pick the model in `/model`.

## MTP

The model has a multi-token prediction (MTP) head: one extra decoder block that guesses the next token from the last
hidden state. With `--spec-type draft-mtp`, llama.cpp lets the head draft two tokens, then has the model check them in the
same pass as the one before. Each accepted draft saves a pass, and a rejected one costs little, so the output is the
same as without it.

```sh
./loop use mtp       # switch to Q4_K_MTP, with MTP drafting
./loop bench         # generation speed, and how many drafts were accepted
./loop use nomtp     # the same file without drafting, to compare
./loop use Q4_K_M    # back to the fork author's file
```

On an RTX 4060, the file's author measured 47.0 tokens/s with drafting and 25.4 without, on one coding prompt, with 69% of
the drafts accepted. That was with this file, and an earlier commit of this fork.

What is not known yet:

- **How much faster it is on a Mac.** `./loop bench` reports it. Its prompts repeat one sentence, which is easy to predict,
  so expect fewer accepted drafts on real work.
- **Whether the newest head is better.** SenseNova replaced the head in its own files on 30 November 2026, after this file
  was made. No file in this fork's layout has the new one.

## Settings from the model card

- **Sampling:** temperature 1.0 and top-p 0.95, from its generation config. Top-k 50 and no min-p are transformers'
  defaults, which is how the reference samples, and llama.cpp's own defaults would differ.
- **Thinking:** its chat template turns thinking on or off, with `enable_thinking`, and has no reasoning effort. So pi's
  levels differ by thinking budget alone. See [Thinking levels](pi-integration.md#thinking-levels).
- **Tool calls:** the template's own format, `<tool_call><function=...>`, as in Qwen3.5. llama.cpp parses it with
  `--jinja`.

## Memory

The default context comes from your Mac's RAM: 8K up to 11 GB, 16K up to 23 GB, 32K up to 35 GB, 64K up to 71 GB, and
128K above that.

The KV cache is about 56 KiB per token. Only the full-attention layers keep one: 8 of the 32, 6 of them in the loop, so 14
caches. The linear-attention layers keep a fixed state instead, about 90 MiB whatever the context.

### Estimated memory by context

In GB, for the weights, the KV cache and the linear-attention state. Not measured yet.

| Context | Default on | `Q4_K_M` | `Q4_0` | `Q3_K_M` | `Q4_K_MTP` |
|---|---|---:|---:|---:|---:|
| 8K | up to 11 GB | 6.2 | 5.9 | 5.2 | 6.8 |
| 16K | up to 23 GB | 6.7 | 6.4 | 5.7 | 7.2 |
| 32K | up to 35 GB | 7.6 | 7.3 | 6.6 | 8.2 |
| 64K | up to 71 GB | 9.5 | 9.2 | 8.5 | 10.0 |
| 128K | more | 13.2 | 12.9 | 12.3 | 13.8 |
| 262K | never | 20.8 | 20.5 | 19.8 | 21.3 |
| 524K | never (the limit) | 35.8 | 35.5 | 34.8 | 36.4 |

These leave out:

- with MTP, the draft head's own cache and state;
- the prompt cache, which can grow to `LOOP_CACHE_RAM`: by default a quarter of the RAM, at most 24 GiB;
- the compute buffers, a few hundred MB;
- macOS, your other apps, and pi.

macOS also limits how much memory the GPU may use, to about three quarters of the RAM. On an 8 GB Mac that is about 5.3
GB, so even `Q3_K_M` at 8K is tight there.

## What is not known yet

- **How much MTP helps on a Mac.** See [MTP](#mtp).
- **Speed on a Mac.** The fork's author measured 31 tokens/s of generation with `Q4_0` on an AMD RX 5700 XT, with
  Vulkan. Each token goes through 56 layers for 32 stored, so expect less than a 9B model's size alone suggests. `./loop bench` measures
  your Mac.
- **Long contexts.** The release goes to 512K tokens, twice the Preview's, through YaRN scaling. The fork's author tested to
  16K. The author of `Q4_K_MTP` found three facts out of three in a text of 103K tokens, with an earlier commit of this
  fork on CUDA. Nobody has reported more on this runtime.
- **Accuracy of these quants.** At Q8_0, the fork's greedy output matches the reference implementation token for token on one
  short prompt. `Q4_K_MTP` was compared with Q8_0, and chose the same token 90 to 95% of the time on four texts. The
  other three have not been compared.
- **How it does as a coding agent.** The model card describes it as made for agentic work, and its template supports tool
  calls. It has been tested here with a mock server only.
