# Behavioral Rubrics for Harness Evolution

**Source:** [[raw/papers/paper-behavioral_rubrics_for_self_evolving_agent_harnesses.pdf|Local PDF]] · [arXiv:2612.33053v1](https://arxiv.org/abs/2612.33053v1)

Rubric-guided harness evolution (RHE) abstracts observed failures into behavioral requirements that specify a desired action, when it applies, and its boundaries. An implementation can enforce a requirement through prompts, memory, tools, or middleware. Hierarchical experience memory retains links between execution evidence, the resulting rubric, and previous implementations so later iterations can reuse and inspect them.

The paper evaluates three backbones on SWE-bench Verified and AppWorld with frozen model weights. It reports gains over its harness evolution and experience-based baselines and tests reuse of SWE-bench rubrics on AppWorld. The transfer evidence is scoped to those environments. [[Meta-Squared]] transfers guidance for the evolver about when and how to edit. RHE transfers requirements about the task agent's behavior that a new harness can realize differently.

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
