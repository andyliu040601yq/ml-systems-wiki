# Evaluating Recursive Self-Improvement for Agent Token Efficiency

**Source:** [[raw/papers/paper-evaluating_recursive_self_improvement_for_agent_token_efficiency.pdf|Local PDF]] · [arXiv:2612.22689v1](https://arxiv.org/abs/2612.22689v1)

**Related:** [[Agent Harness Design and Efficiency]], [[Agent Harness Design and Efficiency Comparison]], [[Recursive Self-Improvement Mechanisms]]

The study adapts five harness revision methods to minimize total input and output tokens per task with the base model fixed. Candidates must meet a quality threshold on the selection split. The chosen candidate is then measured on held-out tasks. The five benchmarks are IFBench, ALFWorld, HotpotQA, τ²-Bench, and AppWorld.

Across 15 method–benchmark pairs with tested candidates in both runs, three reduced mean test tokens while matching or exceeding mean baseline quality. AFlow reduced HotpotQA tokens by 79.7% by cutting repeated demonstrations. RRSI reduced ALFWorld tokens by 22.7% by shortening checker responses. Call counts changed little in these two cases. Initial AFlow revisions missed the quality threshold in both runs, while later revisions met it. The study leaves open whether inheritance beats equally costly direct-edit search.

The study also notes that [[HarnessMM]] can pay to build an action bank even when it skips zero callbacks. Search costs can offset deployment savings. Compare total revision and selection cost with the per-task saving over expected deployment volume. See [[Harness Evolution Gain Attribution]] for related controls around compute and benchmark artifacts.
