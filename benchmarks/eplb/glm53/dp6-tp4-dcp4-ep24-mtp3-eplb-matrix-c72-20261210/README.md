# GLM-5.3 aggregate DP6/EP24 EPLB campaign · c72

Five sequential overlays use six one-node TP4/DCP4 workers (DP6/EP24), MTP3,
the pinned c2cc nightly, FlashInfer autotune, 500 GiB CPU offload, and a
1,048,576 max model length. AIPerf uses c72 for 600 seconds with no ISL/OSL
caps. The EPLB-enabled variants dump stats every 1,000 steps to separate
Lustre directories.

Variants: no EPLB; NR8/SI10M; NR8/SI5K; NR32/SI5K; NR56/SI5K.
