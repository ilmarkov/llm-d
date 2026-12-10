# Aggregate GLM-5.3 DP6/EP24 EPLB overlays

Each overlay runs six one-node TP4/DCP4 workers (DP6/EP24) with MTP3. The
target uses the pinned c2cc nightly, 500 GiB node-local CPU KV offload per
engine, FlashInfer autotune, and a 1,048,576 token model length. Each variant
logs balancedness and writes target/draft EPLB JSONL every 1,000 steps.

- `nr8-si5k`: NR=8, SI=5,000
- `nr56-si5k`: NR=56, SI=5,000

GLM-5.3 has 256 logical experts. EP24 requires `(256 + NR) % 24 == 0`; NR=16
and 48 are invalid, so these are the closest valid counts to the EP16 values.
