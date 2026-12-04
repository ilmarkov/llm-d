# GLM-5.3 P2D6 DEP24 campaign without EPLB logs or dumps

This campaign preserves the current P2D8 prefill configuration: two PCP4/DCP4 + EP4 prefill replicas, each on one 4-GPU worker. Decode uses DEP24/EP24 across six 4-GPU workers. The model image, NVFP4 weights, BLHNC cache layout, offload, MTP settings, and max model length inherit from the existing GLM-5.3 DEP24 campaign base. Decoder A2A stays `auto`; draft EPLB stays disabled.

Variants run sequentially:
1. `auto-nr0-no-eplb`: target EPLB disabled.
2. `auto-nr8-si5k`: target EPLB enabled with NR=8 and SI=5,000.
3. `auto-nr32-si5k`: target EPLB enabled with NR=32 and SI=5,000.

At EP24, NR=8 is the minimum expert padding that makes the routed expert count divisible by 24; NR=32 is also valid. Both EPLB variants use `window_size=100`, async EPLB, and the `symm_mem` communicator, with no balancedness logging and no expert-load dumping.

AIPerf uses c96 and c128 for 900 seconds each, with the established 60-second cache warmup and 1,800-second warmup grace. `max_context_length=262144` filters total input-plus-output context; AIPerf does not treat this as an ISL-only cap.
