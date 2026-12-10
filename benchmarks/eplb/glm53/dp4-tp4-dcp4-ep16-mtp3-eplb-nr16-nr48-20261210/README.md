# GLM-5.3 aggregate DP4/EP16 EPLB: NR16 and NR48

Two managed overlays cloned from the successful DP4/EP16/TP4/DCP4 campaign. Only `num_redundant_experts` and the per-overlay EPLB dump directory differ from the NR32/SI5K base manifest. Both use step interval 5,000, balancedness logging every 1,000 steps, 100-step window, and dump interval 1,000.

- `nr16-si5k`: 16 redundant experts.
- `nr48-si5k`: 48 redundant experts.

Each dump directory is unique under `/mnt/lustre/ilmarkov-2/eplb-research/glm53-dp4-tp4-dcp4-ep16-mtp3-eplb-nr16-nr48-20261210/`.
