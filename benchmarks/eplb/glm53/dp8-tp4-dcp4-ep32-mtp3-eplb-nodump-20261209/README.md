# GLM-5.3 aggregate EP32 EPLB campaign (ilmarkov, no stats logging)

Owner `ilmarkov`. DP8/EP32 aggregated across eight rack-3 nodes, with TP4/DCP4
within each node and MTP3. Variants are `no-eplb`, `nr0-si5k`, `nr32-si5k`,
and `nr64-si5k`. Balancedness logging and EPLB JSONL dumping are disabled.
The c2cc JSONL-only prelaunch patch is omitted because no dump fields are used.
