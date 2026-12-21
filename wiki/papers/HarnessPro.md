# HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs

**Source:** [[raw/papers/paper-harnesspro.pdf|Local PDF]] · [arXiv:2610.26770v2](https://arxiv.org/abs/2610.26770v2)

HarnessPro uses generated tests as development feedback. Dedicated roles diagnose trajectories, plan revisions for different cost and quality priorities, and implement candidates. The loop drops candidates below a performance floor and dominated candidates. Normalized weighted squared distance selects lite, medium, and heavy operating points, which can seed another iteration.

Across Terminal-Bench 2, SWE-Bench Pro, and ProgramBench with GPT-5.5 and Codex, heavy mode averages a 2.0 percentage point pass-rate gain and a 26.1% task-cost reduction relative to RHO. Generated tests are a selection proxy and can disagree with external evaluation. Compare the use of multiple deployment configurations with the quality-gated single-candidate selection in [[RSI for Agent Token Efficiency]].

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
