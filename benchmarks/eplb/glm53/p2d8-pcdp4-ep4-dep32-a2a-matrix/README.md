# GLM-5.3 P2D8 EPLB campaign

Five sequential managed overlays share the same release and Gateway. Each overlay has two PCP4/DCP4 + EP4 prefill replicas and one decode group with eight 4-GPU workers (DP32/EP32). The model image, NVFP4 model, cache layout, offload, MTP, max model length, and other serving settings inherit from the December 1 DEP24 campaign base; decoder A2A remains auto, and draft EPLB remains disabled.

The EPLB variants run first, followed by the no-EPLB baseline:
- auto-nr0-si100m: EPLB on, NR=0, step interval 100,000,000.
- auto-nr0-si5k: EPLB on, NR=0, step interval 5,000.
- auto-nr32-si5k: EPLB on, NR=32, step interval 5,000.
- auto-nr64-si5k: EPLB on, NR=64, step interval 5,000.
- auto-nr0-no-eplb: target EPLB off.

Enabled variants use window size 100, balancedness logging interval 5,000,000, async EPLB, symm_mem communicator, and dump interval 5,000. Every variant writes to a distinct Lustre dump directory.

AIPerf is kept identical to the prior campaign: c32/c64/c96, 900 seconds each, 60-second cache warmup, 1,800-second warmup grace, and max_context_length=262144. That filter caps total prompt-plus-output context, not ISL alone. Monitoring is omitted per Agent.md's Grafana-secret workaround. The campaign is owned by ilmarkov-2 on rack-3. New overlays must be present on the campaign source branch before submission.
