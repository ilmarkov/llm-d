# DeepSeek V4.1 Flash · aggregate EP32 · target/draft EPLB campaign

Five sequential managed overlays for rack-3, owned by `MANIFESTO_USER=ilmarkov`.
The DP32/EP32 deployment uses eight GB200 worker pods (four local DP ranks per pod).
Each overlay uses AIPerf concurrency 512 for 600 seconds with the EP16 campaign's
workload settings and no ISL/OSL filter. Adaptive verification stays disabled.

| Overlay | Target NR | Draft NR | Step interval | EPLB dump |
| --- | ---: | ---: | ---: | --- |
| `no-eplb` | disabled | disabled | — | none |
| `target0-draft0-si10m` | 0 | 0 | 10,000,000 | every 1,000 steps |
| `target0-draft0-si5k` | 0 | 0 | 5,000 | every 1,000 steps |
| `target32-draft0-si5k` | 32 | 0 | 5,000 | every 1,000 steps |
| `target32-draft32-si5k` | 32 | 32 | 5,000 | every 1,000 steps |

Each enabled overlay writes to its own directory under
`/mnt/lustre/ilmarkov/eplb-research/dsv41f-agg-ep32-eplb-c512-600s-20261211-r3/`.
The vLLM image, revision, DSpark-5 settings, model serving flags, attention,
Engram, EPP routing, and dump installer are carried over from the completed EP16
campaign. The MoE backend remains `deep_gemm_mega_moe`.

AIPerf runner memory is set to 128 GiB for c512 (up from the EP16 c256 campaign's
64 GiB) to reduce the risk of a runner OOM at doubled concurrency.

This is a local draft only. The overlays have not been pushed and the campaign
has not been submitted.
