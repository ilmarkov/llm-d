# GLM-5.3 PCP4/DCP4 DP6/EP24 prefill → DEP8/EP8 decode

This campaign varies target EPLB on the prefill role only. The single PCP4/DCP4 prefill group spans six workers (DP6/EP24); decode is the existing DEP8/EP8 MTP3 group across two workers. Prefill keeps MTP1. Both roles use `max_model_len=1048576`.

Variants run sequentially:

1. `prefill-no-eplb`
2. `prefill-nr8-si5k`
3. `prefill-nr8-si10m`
4. `prefill-nr32-si5k`
5. `prefill-nr64-si5k`

Every EPLB-enabled prefill variant dumps expert-load statistics every 1,000 steps to its own Lustre directory. Draft-model EPLB and decode EPLB are disabled. The no-EPLB variant does not dump.

AIPerf uses c96 and c128 for 900 seconds each, matching the adjacent DEP24 campaign. No `max_context_length` filter is set, so input lengths are not filtered. `max_output_length=256` maps to AIPerf's `--synthesis-max-osl 256`: AgentX replay caps parent-turn output lengths, while subagent turns remain uncapped by the scenario's design. The server's model length remains 1,048,576.

The AIPerf campaign runner source has been updated to pass and report the OSL option. The runner job image must carry that bundled source when the campaign is submitted.
