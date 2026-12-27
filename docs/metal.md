# Metal

The model needs two operations that llama.cpp does not have, `ggml_mhc_route` and `ggml_mhc_merge`, for the routing
between its two residual streams. Without them, each router would be about 110 small operations. They run about two
hundred times per token: 48 layer passes in the loop, each with two routed sublayers.

The runtime fork has Metal kernels for both, and this repository builds it as it is. It also has Metal kernels for the
linear attention's state as MTP drafting keeps it, and faster ones for 4-bit weights with a few rows, which is what
drafting multiplies.

Until December 2026 the fork had none of these, and this repository added its own routing kernels as a patch. That patch,
`patches/`, `LOOP_METAL_PORT` and `./loop use cpu` are gone. A `LOOP_METAL_PORT` left in `.env` does nothing.

## How the kernels were checked

- **By the person who wrote them for the fork:** on an M4 MacBook Air with macOS 15.7, all 18 routing cases matched the CPU's, and a Q6_K build
  chose the same token as the full-precision reference 98.5% of the time.
- **On your Mac:** `./loop doctor` runs those 18 cases, and 7 for the linear attention's state, in the server's sandbox. It
  passes only if all 25 pass on Metal:

  ```
  Server sandbox
    ok    the Metal kernels for this model match the CPU's (25 of 25 cases)
  ```

Metal compiles its kernels when the server starts, and a kernel that does not compile takes the whole Metal library with
it, so the server would find no GPU.

## If it fails

Do not rely on the model's answers. Please report it, with the output of `./loop doctor` and the end of
`.state/server.log`. If only the `GATED_DELTA_NET_LAZY` cases fail, the model without MTP is not affected:
`./loop use nomtp`.

## Measuring it

```sh
./loop bench
```

Each result in `.state/bench.jsonl` names the commit it ran on. For a rough idea of what to expect, the fork's author
measured 31 tokens/s of generation with `Q4_0` on an AMD RX 5700 XT, with Vulkan.
