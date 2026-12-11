# GLM-5.3 PCP/DCP4 + DP2/EP8 prefill + DEP8/EP8 decode EPLB campaign

Managed campaign overlays for c32 AIPerf at 600 seconds:

- No EPLB
- NR=0, SI=10M
- NR=0, SI=5K
- NR=8, SI=5K
- NR=16, SI=5K

Prefill uses PCP4/DCP4 + DP2/EP8 across two 4-GPU workers; decode remains DEP8/EP8 and has no target EPLB. Draft-model EPLB is disabled. Prefix caching is disabled on both roles. Prefill CPU/P2P KV offload is disabled; decode retains its existing 100 GiB CPU/P2P offload. EPLB JSONL stats are dumped every 1,000 steps to a unique Lustre directory for each enabled variant.
