# SHarP: Saliency-based Pruning of Agent Harnesses

**Source:** [[raw/papers/paper-sharp_saliency_based_pruning_of_agent_harnesses.pdf|SHarP paper]] ([arXiv:2610.04178v1](https://arxiv.org/abs/2610.04178v1); Gao et al., 2026)

**Related:** [[Agent Harness Design and Efficiency]], [[Automated Harness Engineering Methods]], [[Harness Evolution Gain Attribution]], [[Meta-Harness]], [[AHE]], [[HarnessX]]

## Problem and contribution

Agent harnesses accumulate tools, instructions, and supporting mechanisms as developers patch failures and add capabilities. Some modules may add token cost or redundant actions without helping the task. SHarP (Saliency-based Harness Pruning) asks which existing modules can be disabled while maintaining task performance and reducing token use. It treats the harness as a set of individually switchable modules and studies pruning as a measured design intervention, rather than adding another harness-evolution loop.

## Saliency-guided pruning

For each module, SHarP performs one single-module ablation on a development set and measures task score and input-plus-output token cost. Per task, it compares that ablation with the median outcome across all single-module ablations, then averages the paired differences and applies one-sided paired t-tests. A low performance p-value indicates evidence that removing the module harms task score; a low efficiency p-value indicates evidence that removing it increases token cost. In the paper’s saliency convention, a higher p-value means less evidence that removal causes the tested harm; it is used to rank modules as candidates for removal, not as proof of a benefit.

Two strategies exchange which property is protected and which guides pruning:

- **Efficiency-oriented:** protect modules whose removal significantly harms performance (`p_perf <= 0.05`); among the rest, prune in descending `p_eff` order, following the paper’s convention that lower efficiency saliency makes a module a better removal candidate.
- **Performance-oriented:** protect modules whose removal significantly increases token cost; among the rest, prune in descending `p_perf` order, favoring modules whose removal is less clearly harmful to task performance.

The resulting configurations are evaluated on held-out validation tasks. The study also measures an all-pruned baseline, which still retains the task definition and minimal execution/environment interaction needed to run the agent.

## Evidence

The paper studies five settings across four harnesses: OpenHands on GAIA, PaperQA2 on LitQA2, LIFE-harness on the airline and retail domains of $\tau^2$-bench, and JIT agentfold on DeepPlanning-Shopping. It uses Qwen3.5-122B-A10B across settings; development sets usually contain 50 tasks, and validation uses disjoint tasks with three trials by default.

Across the evaluated settings, many reduced configurations retain similar observed performance while spending fewer tokens. OpenHands reaches 35.0% GAIA success with 24 of 27 candidate modules pruned, versus 29.44% for the full harness; pruning all 27 reduces success to 14.44%, showing that removal eventually crosses a capability boundary. In one JIT agentfold shopping trajectory, removing a cost-optimization instruction stops 26 repeated searches and 26 product-detail calls: the same cart is returned, model calls fall from 43 to 14, and token cost falls 74%. That example explains a mechanism but is not an aggregate estimate.

The results are not monotonic. PaperQA2's strongest configuration is the full harness, and some pruned configurations cost more because they lose useful stopping or evidence-selection behavior. The reported token cost includes unsuccessful as well as successful attempts.

## Interpretation and limits

SHarP turns component removal into an empirical, two-objective pruning problem. Its single-module saliency estimates are relatively cheap to obtain, but interactions among modules can make their individual ablation scores unreliable for a jointly pruned configuration. The held-out validation curves address this by evaluating combinations, but the study covers a limited set of harnesses, domains, and one base model. The findings support testing whether accumulated harness complexity is useful; they do not imply that smaller harnesses are generally better.

The saliency tests use a nominal `0.05` threshold for each module; the paper does not state a multiple-testing correction. Treat the protected set as a screening rule and rely on held-out joint-pruning evaluations to assess resulting configurations.

This differs from [[Meta-Harness]], [[AHE]], and [[HarnessX]], which search or evolve harness implementations using execution evidence. SHarP ranks removable components using controlled ablations and held-out cost/performance measurements. Its evidence is therefore about task-specific pruning, not an autonomous recursive improvement loop. For the limits of interpreting harness score gains, see [[Harness Evolution Gain Attribution]] and [[Automated Harness Engineering Methods]].
