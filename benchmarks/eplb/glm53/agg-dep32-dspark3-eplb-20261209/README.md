# GLM-5.3 NVFP4 aggregate DEP32 EPLB overlays

Four sequential managed deployment variants for the aggregated DEP32/EP32
campaign. Each overlay renders one eight-worker LWS (32 DP/EP ranks, four local
ranks per GB200 node) and enables target EPLB. All dump load stats every 1,000
steps to a variant-specific Lustre path. The campaign uses DSpark3, c320 for
600 seconds, and max output length 64.
