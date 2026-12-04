# GLM-5.3 DEP32 campaign without EPLB dumps/logging

Three sequential managed overlays use the established two-prefill / DEP32 topology: two PCP4/DCP4 + EP4 prefill replicas and one DEP32/EP32 decode group (eight 4-GPU workers). Decoder A2A remains `auto`; draft EPLB stays disabled.

Variants, in campaign order:
1. `auto-nr0-no-eplb`: target EPLB disabled.
2. `auto-nr0-si5k`: target EPLB enabled, NR=0, SI=5,000.
3. `auto-nr32-si5k`: target EPLB enabled, NR=32, SI=5,000.

The enabled variants retain the prior `window_size=100`, async EPLB, and `symm_mem` communicator. Neither enabled variant configures balancedness logging or expert-load dumping.

AIPerf uses c96 and c128 for 900 seconds each, with the same 60-second cache warmup and 1,800-second warmup grace. `max_context_length=262144` is the AIPerf context filter: it limits total input-plus-output context, not ISL alone.
