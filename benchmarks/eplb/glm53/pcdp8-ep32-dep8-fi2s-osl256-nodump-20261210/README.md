# GLM-5.3 PCP/DCP8×EP32 → DEP8 EPLB campaign (no dump)

Based on the Dec 5 serving topology and image. Prefill remains PCP4/DCP4 + DP8/EP32 across eight 4-GPU workers, with FlashInfer NVLink two-sided all-to-all, the C2CC patch hook, and the inherited 8k batched-token setting. Decode remains DEP8/EP8 across two 4-GPU workers.

Variants run sequentially: no EPLB; NR=0/SI=5,000; NR=32/SI=5,000; NR=64/SI=5,000. EPLB operates on the prefill target only; draft EPLB stays disabled. EPLB balancedness logging and JSONL stats dumping are disabled.
