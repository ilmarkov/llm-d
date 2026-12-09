# GLM-5.3 DP4/EP16, TP4/DCP4 per node EPLB campaign

Four GB200 nodes host four DP ranks. Each rank is one local TP4/DCP4 engine,
with EP16 spanning all sixteen TP ranks. The model, vLLM nightly, MTP3,
FlashInfer autotune, precise prefix routing, CPU KV offload, and EPLB dump
instrumentation match the DP8/EP32 campaign.

Each variant is a separate sequential overlay. The AIPerf Weka agentic trace
uses concurrency 48 and a 600-second profile, with no ISL or OSL cap. All
variants log balancedness every 1,000 steps and write EPLB stats every 1,000
steps to distinct Lustre directories.

| Variant | Redundant experts | EPLB step interval |
|---|---:|---:|
| `nr0-si10m` | 0 | 10,000,000 |
| `nr0-si5k` | 0 | 5,000 |
| `nr32-si5k` | 32 | 5,000 |
| `nr64-si5k` | 64 | 5,000 |
