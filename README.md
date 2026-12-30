# Magnitude on Pascal: a native CUDA port (preliminary results)

Magnitude is an inference engine whose CUDA kernels start at sm_80. A GTX 1070 Ti is sm_61, a 2017 Pascal card, so on this hardware Magnitude could only run through its Vulkan fallback. This repo is the record of porting its CUDA path to Pascal anyway.

The port re-forms the kernels that assume up to 228 KB of shared memory per block so they fit inside Pascal's 49,152-byte ceiling, one kernel family at a time. The native CUDA build now loads Qwen4-35B-A3B (a 35B mixture-of-experts model, UD-Q4_K_M GGUF) and serves it end to end on the 1070 Ti.

## Hardware of record

| Component | Detail |
|---|---|
| GPU | EVGA GeForce GTX 1070 Ti, sm_61, 8 GB, +200 MHz core / +650 MHz memory, 217 W |
| CPU | AMD Ryzen 7 1700X |
| RAM | 32 GB DDR4 at 2800 MT/s |
| Driver | NVIDIA 580.196.07 |
| OS | Ubuntu 24.04 |

## Preliminary results

Measured on the hardware above. Outputs from the model are unaffected by the port: the same answers it gives on hardware the engine was built for, at Pascal speeds.

| Measurement | Result |
|---|---|
| Quality battery (six checks, same battery used for the other engines on this card) | 5.0 / 6 |
| Needle retrieval at 128k context (a fact hidden in 128k of text, then asked back) | All passed |
| Decode at 64k context | 8.77 tok/s |
| Decode at 128k context | 8.40 tok/s |
| Decode, 15-minute soak | 10.1 tok/s average |
| Prefill at 128k context | 21.2 tok/s |

For scale: Strata, an engine built Pascal-first, decodes at about 40 tok/s on this same card and holds the production seat on the test machine. This port was never about beating it today. It proves the native CUDA path runs on Pascal, and it unlocks Magnitude's own Elastic Quant formats, which are next in line to test.

## What is not done

One intermittent failure is still open: short-prompt sampling under chained drafting occasionally produces a nonfinite distribution and the request dies instead of answering. It is narrowed to a single write site in the attention output path. Every value feeding that write has been measured finite, and the current round of the hunt is checking the write's addressing. The soak figure above was measured with a mitigation fitted for a second, separate path of the same defect; the unguarded build does not yet complete the same soak cleanly.

Until the defect is fixed and the full test gate re-runs clean, these numbers are preliminary and the port is not in production use here.

## What comes next

1. Fix the nonfinite defect and re-run the full gate (quality, needles, same-clock soak) on the unguarded build.
2. Ship the port as a patch set plus a build script against Magnitude's Apache-2.0 tree, the same format as the llama.cpp DP4A release. The license analysis is in the Pascal Inference Kit: https://github.com/darek225/pascal-kit (MAGNITUDE-LICENSE.md).
3. Test Elastic Quants on the native path.
4. Speed work, if it comes, starts with DP4A, the integer dot-product path already ported to llama.cpp on this hardware: https://github.com/darek225/llama-cpp-dp4a-pascal

## Context

This is one of three engines measured on the same card in the Pascal Inference Kit, which holds the full benchmark table and method: https://github.com/darek225/pascal-kit
