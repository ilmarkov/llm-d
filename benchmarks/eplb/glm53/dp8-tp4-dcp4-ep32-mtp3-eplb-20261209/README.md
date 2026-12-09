# GLM-5.3 DP8/EP32, TP4/DCP4 per node EPLB campaign

This campaign extends the selected 500 GiB CPU offload, precise prefix-cache,
FlashInfer autotune, and MTP3 configuration. It uses eight GB200 nodes, with
one TP4/DCP4 engine on each node (DP8, EP32). GPU KV sizing remains automatic;
there is no fixed `kv_cache_memory` override.

The AIPerf settings carry over from the prior campaign: c320 for 600 seconds,
OSL 64. Four EPLB variants enable target-model EPLB and log/dump balancedness
every 1,000 steps:

| Variant | Redundant experts | EPLB step interval |
|---|---:|---:|
| `nr0-si10m` | 0 | 10,000,000 |
| `nr0-si5k` | 0 | 5,000 |
| `nr32-si5k` | 32 | 5,000 |
| `nr64-si5k` | 64 | 5,000 |

Each variant has a distinct Lustre dump directory under
`/mnt/lustre/ilmarkov-2/eplb-research/glm53-dp8-tp4-dcp4-ep32-mtp3-eplb-20261209/`.
