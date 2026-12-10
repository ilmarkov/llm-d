# GLM-5.3 PCP/DCP4 + DP8/EP32 prefill → DEP8/EP8 decode

Four sequential overlays: no EPLB; NR=0/SI=5,000; NR=32/SI=5,000; NR=64/SI=5,000. EPLB applies to the prefill target only; draft EPLB remains disabled. No EPLB balancedness logging or JSONL stats dumping.

Prefill keeps NIXL for request KV transfer but has no CPU/P2P OffloadingConnector. Decode remains unchanged, including its existing CPU/P2P tier. vLLM prefix caching is disabled on both roles, and EPP prefix-cache routing plugins are removed.

Workloads per overlay, sequentially: AIPerf c64 for 600s with OSL capped at 256 (the existing 262,144 context cap retained); then ShareGPT Nyann c128/c512/c1024, 300s each, ISL=2,048, OSL=8,192.
