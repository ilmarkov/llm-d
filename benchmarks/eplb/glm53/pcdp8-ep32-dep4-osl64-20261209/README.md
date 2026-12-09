# GLM-5.3 PCP/DCP4 DP8/EP32 → DEP4/EP4 campaign (2026-12-09)

Four sequential overlays retain the existing PCP4/DCP4 + DP8/EP32 prefill and change decode to one DEP4/EP4 worker (one 4-GPU node). The model keeps the 1,048,576 max model length, 8,192 prefill max batched tokens, 4,096 long-prefill threshold, existing vLLM image, and other serving settings. Decode uses `gpu_memory_utilization=1.0`: the first startup attempt at 0.92 provided only 45.02 GiB KV cache against 53.45 GiB required for a 1M context. No EPLB dump path or dump interval is configured.

AIPerf runs c320 for 600 seconds with max OSL 64 and no max-context/ISL filter. Variants run in this order: no EPLB; prefill EPLB NR=0/SI=1,000; NR=32/SI=1,000; NR=64/SI=1,000. Enabled EPLB logs balancedness every 1,000 steps; drafter EPLB remains disabled.
