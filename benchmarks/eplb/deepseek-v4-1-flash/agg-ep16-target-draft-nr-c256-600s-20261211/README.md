# DeepSeek V4.1 Flash · aggregated EP16 · target/draft EPLB matrix

Four sequential managed overlays for the Dec 11 target/draft redundant-expert comparison. They reuse the Dec 10 no-adaptive-verification campaign's model image, topology, DSpark settings, rack-3 placement, AIPerf workload, and RAM request. Each EPLB-enabled overlay dumps stats every 1,000 steps into a variant-specific Lustre path under `/mnt/lustre/ilmarkov/eplb-research/dsv41f-target-draft-eplb-c256-600s-20261211-r3`. The baseline disables EPLB for both target and draft.

| Overlay | Target NR | Draft NR | Step interval |
|---|---:|---:|---:|
| `no-eplb` | disabled | disabled | — |
| `target16-draft16-si5k` | 16 | 16 | 5,000 |
| `target0-draft16-si5k` | 0 | 16 | 5,000 |
| `target16-draft32-si5k` | 16 | 32 | 5,000 |

AIPerf remains c256 for 600 seconds on each overlay.
