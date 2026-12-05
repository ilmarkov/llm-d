# GLM-5.3 PCP4/DCP4 + DP8/EP32 prefill → DEP8/EP8 decode · FlashInfer NVLink two-sided

This is one 32-GPU prefill group across eight 4-GPU workers, with PCP4/DCP4 and DP8/EP32. Decode remains DEP8/EP8 across two 4-GPU workers. Prefill uses FlashInfer NVLink two-sided all-to-all; DCP communication remains ag_rs. The prefill keeps max_model_len=1,048,576, max_num_batched_tokens=16,384, long_prefill_token_threshold=4,096, and the inherited node-local CPU/P2P KV offload. The decode configuration is inherited unchanged.

The prefill uses `gpu_memory_utilization=1.0`: the initial run at 0.94 failed KV-cache planning with no cache blocks after warmup. The campaign runs EPLB variants first, then no-EPLB: NR=0/SI=10,000,000; NR=0/SI=5,000; NR=32/SI=5,000; NR=64/SI=5,000; no-EPLB. EPLB-enabled prefill overlays install the c2cc JSONL patch before vLLM starts and dump every 1,000 steps to distinct Lustre directories. EPP args and its service-account binding use namespace `vllm`.
