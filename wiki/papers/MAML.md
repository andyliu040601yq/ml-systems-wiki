# Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks

**Source:** [[raw/papers/paper-maml.pdf|Local PDF]] · [arXiv:1703.03400v3](https://arxiv.org/abs/1703.03400v3)

For each sampled training task, compute a gradient update from its support examples. Evaluate the adapted parameters on separate query examples, then differentiate that loss through the inner update to train the shared initialization. At deployment, the new task supplies support examples for a small number of updates. Full MAML differentiates through the inner gradient, which adds second-order computation. The paper also evaluates a first-order approximation.

The paper studies few-shot classification and regression and fast policy adaptation. Its shared artifact is a parameter initialization. [[Meta-Squared]] instead transfers textual guidance for making runtime harness edits. This is a functional analogy about learning how to adapt across tasks, with distinct artifacts and feedback requirements.

See [[Agent Self-Improvement]] and [[Online and Offline Harness Improvement]].
