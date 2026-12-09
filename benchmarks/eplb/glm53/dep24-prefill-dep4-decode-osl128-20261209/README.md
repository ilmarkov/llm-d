# GLM-5.3 DEP24 prefill → DEP4 decode EPLB campaign (2026-12-09)

Four sequential overlays use six 4-GPU DEP24/EP24 prefill workers and one 4-GPU DEP4/EP4 decode worker. The campaign keeps the c2cc nightly, MTP1 prefill / MTP3 decode, 1M model length, 8k prefill batch-token limit, 4k long-prefill threshold, and FlashInfer NVLink two-sided prefill A2A.

Variants run in order: no EPLB; prefill target EPLB NR=8, 32, and 56 with SI=1,000. Balancedness is logged every 1,000 steps, drafter EPLB stays disabled, and no stats dump path or interval is configured. AIPerf runs c256 for 600 seconds with max OSL 128 and the cloned 256k max-context filter.

The decoder uses GPU memory utilization 0.98 to fit the 1M model length; the initial 0.92 value left only 45.02 GiB for KV cache, below the 53.45 GiB required.
