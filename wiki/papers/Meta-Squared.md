# Meta²: Precomputing Reusable Knowledge for Online Harness Evolution in Long-Horizon Agents

**Source:** [[raw/papers/paper-meta_squared.pdf|Local PDF]] · [arXiv:2611.05139v1](https://arxiv.org/abs/2611.05139v1)

Offline, the system compares three kinds of training rollout: a fixed harness, an evolver using current guidance, and an evolver given privileged verifier feedback. It condenses these contrasts into a textual Meta-Skill about when to edit and when to keep the harness. Online, the evolver uses frozen guidance and observations from the current trajectory. Edits affect the rest of the current run while preserving task progress. The held-out verifier stays outside this loop.

With GPT-5.6-Terra the paper reports 81.00% on Terminal-Bench 2.1 and 44.44% on DeepSWE 1.1. These results depend on the evaluated model and task distributions. [[Harness-Squared]] transfers experience about editing across tasks through its second recursion loop. [[MAML]] also optimizes for downstream adaptation, using a learned weight initialization and gradient updates.

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
