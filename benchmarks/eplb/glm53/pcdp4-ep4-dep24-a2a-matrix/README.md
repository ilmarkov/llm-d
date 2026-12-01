# GLM-5.3 PCP/DCP + DEP24 EPLB campaign

The campaign keeps the existing PCP4/DCP4 + DP1/EP4 prefill and increases the decoder from DEP16 to DEP24: six 4-GPU worker pods. Both roles use `max_model_len=262144`, matching AIPerf's `max_context_length=262144`. Decoder A2A stays `auto`; the four EPLB variants enable target EPLB on decode and disable draft EPLB on both roles. The fifth variant disables target EPLB entirely and uses no redundant experts.

## Expert-count alignment

GLM-5.3 has 256 routed experts. At EP=24, vLLM requires routed plus redundant experts to divide evenly by 24. The minimum valid total is 8 redundant experts, so this table preserves the requested increments above that mandatory minimum. The `redundant_experts` values are the actual vLLM settings.

| Requested extra beyond minimum | Actual `num_redundant_experts` | EPLB step interval | Dump interval |
|---:|---:|---:|---:|
| 0 | 8 | 10,000,000 | 5,000 |
| 0 | 8 | 5,000 | 5,000 |
| 24 | 32 | 5,000 | 5,000 |
| 48 | 56 | 5,000 | 5,000 |
| EPLB disabled | 0 | — | — |

With EPLB disabled, vLLM distributes the 256 routed experts unevenly across EP24 (10 or 11 experts per rank); it does not need divisibility padding. The EPLB-only dump and rearrangement settings are omitted in that overlay.

Campaign workload is AIPerf c32, c48, and c64 for 900 seconds each, with a 60-second cache warmup and 1,800-second warmup grace period. Its `max_context_length=262144` cap filters on total prompt-plus-output context; it is not an input-only ISL cap.
