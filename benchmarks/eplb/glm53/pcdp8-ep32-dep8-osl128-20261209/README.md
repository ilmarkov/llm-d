# GLM-5.3 PCP/DCP4 DP8/EP32 → DEP8 campaign (2026-12-09)

Four sequential overlays use the same rack-3 model-server topology: PCP4/DCP4 + DP8/EP32 prefill (eight 4-GPU workers), and unchanged DEP8/EP8 decode (two 4-GPU workers). The model uses the established nightly image, 1,048,576 max model length, 8,192 prefill max batched tokens, and 4,096 long-prefill threshold. No EPLB dump path or dump interval is configured.

AIPerf runs c320 for 600 seconds with max OSL 128 and the established 256k max-context filter. Variants run in this order: no EPLB; prefill EPLB NR=0/SI=1,000; NR=32/SI=1,000; NR=64/SI=1,000. Enabled EPLB logs balancedness every 1,000 steps; drafter EPLB remains disabled.
