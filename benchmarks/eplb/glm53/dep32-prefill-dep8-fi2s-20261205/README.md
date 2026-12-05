# GLM-5.3 DEP32 prefill → DEP8 decode · FlashInfer NVLink two-sided

The managed overlays use one DEP32/EP32 prefill group across eight 4-GPU workers; decode remains the known-good DEP8/EP8 group across two 4-GPU workers. The only role-level topology and kernel changes are on prefill. Decode retains its prior args and settings.

Prefill alone sets `--all2all-backend flashinfer_nvlink_two_sided`; the 256 logical experts divide evenly across EP32. The MTP draft now explicitly uses `moe_backend=flashinfer_cutlass` to avoid the TRT-LLM BF16 MoE GEMM that failed during startup profiling. Target MoE auto-selection and the NVLink two-sided communication backend are unchanged. The routing-proxy init container uses `IfNotPresent` so cached sidecar layers do not depend on node DNS.

The campaign runs the EPLB variants first, followed by `no-eplb`:
1. `nr0-si10m` — EPLB on, NR=0, SI=10,000,000
2. `nr0-si5k` — EPLB on, NR=0, SI=5,000
3. `nr32-si5k` — EPLB on, NR=32, SI=5,000
4. `nr64-si5k` — EPLB on, NR=64, SI=5,000
5. `no-eplb` — EPLB disabled

All EPLB-enabled prefill variants run the c2cc patch installer before vLLM starts, then use window size 100, async EPLB, `symm_mem` communicator, and a unique Lustre dump directory at 1,000-step intervals. Decoder EPLB and draft-model EPLB are disabled in every overlay.

AIPerf: concurrency 160 and 320, 900 seconds each, 256k context cap and OSL capped at 512.
