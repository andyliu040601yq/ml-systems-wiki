# Agent Harness Design and Efficiency Comparison

**Papers:** [[Freehand]], [[MiniMax Code]], [[Meta-Harness]], [[AHE]], [[HarnessX]]

The first two papers describe designed harnesses with contrasting priorities; the latter three study automated search or evolution. Their scores use different models, benchmarks, costs, and protocols and are not directly comparable.

| Approach | Harness design stance | Important mechanisms | Evidence and boundary |
| --- | --- | --- | --- |
| Freehand | Minimize decisions made by the harness; delegate task strategy, execution choices, and memory curation to the model | Short prompt, shell with model-selected timeout, editable native transcript, per-turn resource meter | Beats first-party harnesses on its 11 tested frontier model–benchmark settings; lower-tier models benefit from presets on Terminal-Bench 4. Results do not show a universal crossover point. |
| MiniMax Code | Engineer explicit controls to reduce machine, human-attention, and repeated-work costs under a quality gate | Prefix Freeze, Tool Search, programmatic tool calling, asynchronous compaction, compact perception, coordinator/workers, reusable skills/plugins/apps | Same M4 across 230 tasks shows large token-cost differences among harnesses, but the eight-harness snapshot is single-run; attention and leverage claims have proxy/counterfactual limitations. |
| Meta-Harness | Let a coding-agent proposer search harness code using accumulated execution evidence | Filesystem access to prior source, scores, and traces; Pareto selection | Demonstrates useful search, but [[Harness-Delta Attribution]] finds some gains come from task artifacts or additional inference compute. |
| AHE | Make editable components, trajectories, and edit decisions observable | File-level components, layered evidence, predicted-impact manifests | Reports coding-agent gains and transfer, while self-attribution is better at finding fixes than predicting regressions. |
| HarnessX / AEGIS | Treat harness as a composable typed system and evolve configurations | Typed processors, trace-driven multi-agent evolution, deterministic acceptance; optional model co-training | Broad benchmark study; global harnesses can stall on heterogeneous tasks and peak results show noise. |

## Synthesis

Harness design spans two questions: **who decides behavior**, and **how the system pays for behavior**. Freehand pushes task-level decisions toward the model, but retains hard environmental boundaries. MiniMax Code keeps a richer runtime architecture while reducing repeated schema/history costs and separating human attention from token expense. Harness evolution methods add a third axis: whether the harness itself changes from experience.

These positions suggest conditional rather than universal design rules. Specialized prompts/tools may compensate for model weaknesses; the same presets can add cost or constrain a stronger model. General execution interfaces increase composability but make sandboxing and permissions important. Rich tool catalogs need discovery and cache-aware management. Long-horizon agents need explicit memory and cost policies, whether selected by the model or embedded in the harness.

For evolved-harness performance claims, score deltas should be checked for overfitting and test-time scaling using [[Harness Evolution Gain Attribution]]. For a comparison limited to evolution substrates, see [[Automated Harness Engineering Methods]].
