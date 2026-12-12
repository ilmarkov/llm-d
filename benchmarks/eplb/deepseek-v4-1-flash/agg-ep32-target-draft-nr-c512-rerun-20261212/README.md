# DeepSeek V4.1 Flash · aggregate EP32 · target/draft EPLB campaign (retry)

Seven sequential managed overlays for rack-3, owned by `MANIFESTO_USER=ilmarkov`.
The DP32/EP32 deployment uses eight GB200 worker pods (four local DP ranks per pod).
Each overlay uses AIPerf concurrency 512 for 600 seconds, with the same workload,
image, launch scripts, and DSpark settings as the successful EP16 campaign. Adaptive
verification stays disabled. EPLB snapshots are dumped every 1,000 steps to a unique
variant directory when target EPLB is enabled.

| Overlay | Target NR | Draft EPLB | Draft NR | Step interval |
| --- | ---: | --- | ---: | ---: |
| `no-eplb` | disabled | off | — | — |
| `target0-draft0-si10m` | 0 | on | 0 | 10,000,000 |
| `target0-draft0-si5k` | 0 | on | 0 | 5,000 |
| `target32-draft0-si5k` | 32 | on | 0 | 5,000 |
| `target32-draft32-si5k` | 32 | on | 32 | 5,000 |
| `target0-draft-off-si5k` | 0 | off | — | 5,000 |
| `target32-draft-off-si5k` | 32 | off | — | 5,000 |

The six EPLB-enabled overlays use separate dump directories under
`/mnt/lustre/ilmarkov/eplb-research/dsv41f-agg-ep32-eplb-c512-600s-20261212-r3/`.

Each overlay also carries the same release-scoped EPP Role and RoleBinding as the `llm-manifesto` renderer: read-only access to Pods, the stable InferencePool API, and EPP discovery CRDs.
