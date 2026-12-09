# GLM-5.3 DEP24 prefill → DEP4 decode EPLB campaign (2026-12-09)

Four sequential overlays use six 4-GPU DEP24/EP24 prefill workers and one 4-GPU DEP4/EP4 decode worker. The campaign keeps the c2cc nightly, MTP1 prefill / MTP3 decode, 1M model length, 8k prefill batch-token limit, 4k long-prefill threshold, and allgather-reducescatter prefill A2A. NVLink two-sided cannot serve EP24 because 256 experts are not divisible by 24; the configured EPLB variants add 8, 32, or 56 redundant experts, each making the total divisible by 24.

Variants run in order: no EPLB; prefill target EPLB NR=8, 32, and 56 with SI=1,000. Balancedness is logged every 1,000 steps, drafter EPLB stays disabled, and no stats dump path or interval is configured. AIPerf runs c256 for 600 seconds with max OSL 128 and the cloned 256k max-context filter.

The decoder uses GPU memory utilization 0.99: 0.98 left 53.44 GiB for KV cache, about 0.01 GiB below the 53.45 GiB required for the 1M model length.

The prefill uses GPU memory utilization 0.97. The first startup at 0.94 exposed 44.15 GiB for KV cache, below the 47.27 GiB required for a 1M sequence; 0.97 provides additional KV allocation headroom without changing the configured model length.
