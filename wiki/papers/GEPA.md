# GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning

**Source:** [[raw/papers/paper-gepa.pdf|Local PDF]] · [arXiv:2507.19457v2](https://arxiv.org/abs/2507.19457v2)

GEPA uses execution traces and textual feedback to propose prompt edits. It keeps a pool of candidates and uses per-example scores to identify candidates that solve different cases, preserving complementary behavior and supporting recombination. Model weights stay fixed.

Across six tasks the paper reports a 6% average improvement over its GRPO baseline and up to 35× fewer rollouts. These figures describe the tested setups and count rollouts. Comparing total cost also requires counting the reflection and candidate evaluation calls. GEPA preserves candidates by their strengths on different examples, whereas [[HarnessPro]] selects operating points using aggregate quality and execution cost.

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
