# GLM-5.3 DEP32 prefill → DEP8 decode · FlashInfer NVLink two-sided

Five sequential managed overlays. Prefill is one DEP32/EP32 group across eight 4-GPU workers; decode remains the known-good DEP8/EP8 group across two 4-GPU workers. The only role-level topology/backend changes are on prefill. Decode retains its prior args and settings.

Prefill alone sets `--all2all-backend flashinfer_nvlink_two_sided`; rendered commands were checked for all five variants. The two-sided backend's 256-expert divisibility check is satisfied by EP32. The routing-proxy init container uses `IfNotPresent` so cached sidecar layers do not depend on node DNS.

Variants, in execution order:
1. `no-eplb`
2. `nr0-si10m` — EPLB on, NR=0, SI=10,000,000
3. `nr0-si5k` — EPLB on, NR=0, SI=5,000
4. `nr32-si5k` — EPLB on, NR=32, SI=5,000
5. `nr64-si5k` — EPLB on, NR=64, SI=5,000

All EPLB-enabled prefill variants use window size 100, async EPLB, `symm_mem` communicator, and a unique Lustre dump directory at 1,000-step intervals. Decoder EPLB and draft-model EPLB are disabled in every overlay.

AIPerf: concurrency 160 and 320, 900 seconds each, OSL capped at 512; no ISL/context cap.
