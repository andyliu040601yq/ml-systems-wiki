# Verifier–Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks

**Source:** [[raw/papers/paper-verifier_harness_co_evolution.pdf|Local PDF]] · [arXiv:2610.17609v1](https://arxiv.org/abs/2610.17609v1)

Unified Co-Evolution selects an executable verifier by its discrimination on the weakest family of response pairs with a known preferred side. The selected verifier diagnoses a draft, guides one repair, selects the served response, and gates whether the repair can inform later tasks. Diagnostics feed new verifier candidates, which must beat the incumbent on the same contrasts before adoption.

Across six open-ended benchmarks the paper reports 59.00% preference against matched direct generation with Qwen3-8B and 57.19% with Qwen3.8-27B. The contrast suite measures discrimination on the properties it covers. A common verifier error can affect both the current response and what gets stored for future tasks. Compare the mutable verifier with the frozen tests in [[ExecCritic]].

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
