# Harness²: Recursive Agent Harnessing for an Open World

**Source:** [[raw/papers/paper-harness_squared.pdf|Local PDF]] · [arXiv:2610.14224v1](https://arxiv.org/abs/2610.14224v1)

Task-level recursion proposes harness changes, probes alternatives to obtain contrastive evidence, and composes a revised harness. The process can run sequentially or in parallel. A second loop extracts experience from these trials to improve how future harness changes are made. The online probes guide selection where ground truth is unavailable.

The paper reports single-step gains up to 11.5 points on WorkBuddy-Bench, 4.5 points on JobBench, and 11.8 percentage points on LAB. These are maxima from different settings. The benchmarks provide evaluation evidence even though their ground-truth verifiers are unavailable to the online editing loop. Compare the cross-task learning boundary with [[Meta-Squared]] and the use of generated tests in [[HarnessPro]].

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
