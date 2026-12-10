# DeepSeek V4.1 Flash · aggregated EP16 · EPLB dump campaign

These four directories are the sequential managed-campaign overlays described
by `campaign-output/dsv41f-agg-ep16-c256-dg-noadaptive-20261210.json` in AgentX.
Each overlay contains the rendered Manifesto resources and a Kustomization.
The common `rbac-epp-bootstrap.yaml` is intentionally not included by those
Kustomizations; apply it with the cluster submission identity before submitting
the campaign, as required by the existing campaign workflow.

All variants keep the same model, EP16 topology, DSpark-5 settings, and
explicitly disable adaptive verification and enable HF Xet downloads for uncached nodes. Only the target redundant-expert
count and target EPLB step interval vary. The EPLB dump patch is installed by each model pod's
`pre_launch` hook and writes to a different shared-Lustre directory per
variant.

The overlays are committed and pushed to
`https://github.com/ilmarkov/llm-d.git`, branch
`agentx/glm53-a2a-matrix-20261201`, so the managed campaign runner can fetch
them from the configured source ref.
