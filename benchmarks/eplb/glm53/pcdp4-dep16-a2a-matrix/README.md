# GLM-5.3 PCP/DCP + DEP16 A2A matrix

Each overlay uses the same PCP4/DCP4 + DP1/EP4 prefill and DEP16 decoder. The campaign deploys the overlays sequentially and removes each before starting the next. Each decoder writes EPLB snapshots to its own Lustre directory.

| Overlay | Decoder A2A | Redundant experts | Step interval | Dump interval |
| --- | --- | ---: | ---: | ---: |
| `flashinfer-nr0-step1m` | `flashinfer_nvlink_one_sided` | 0 | 1,000,000 | 5,000 |
| `auto-nr0-step1m` | `auto` | 0 | 1,000,000 | 5,000 |
| `auto-nr16-step5k` | `auto` | 16 | 5,000 | 5,000 |
| `auto-nr32-step5k` | `auto` | 32 | 5,000 | 5,000 |
