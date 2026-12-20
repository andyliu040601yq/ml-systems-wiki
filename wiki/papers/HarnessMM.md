# HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses

**Source:** [[raw/papers/paper-harnessminusminus.pdf|Local PDF]] · [arXiv:2610.32813v3](https://arxiv.org/abs/2610.32813v3)

**Related:** [[Agent Harness Design and Efficiency]], [[Agent Harness Design and Efficiency Comparison]], [[Recursive Self-Improvement Mechanisms]]

HarnessMM reduces execution cost by reusing actions that the model already decided. Its executable decision graph records actions, arguments, dependencies, and guards. After a tool returns, the controller checks its receipt against those guards. An eligible action can go through the native tool interface without another reasoning callback. The original actor resumes when the evidence is insufficient or a fresh decision is needed.

The report studies coding, tool-based, and visual agents. Its improvement loop tunes prompts, context settings, and adapter rules with training feedback and selects configurations using validation. Separate the runtime benefit of skipping callbacks from the cost of finding those configurations. Reuse depends on how often a task exposes predictable transitions and on whether the tool receipts provide enough evidence to authorize the next action.

On 98 HumanEval tasks, Codex success stayed at 90.82% while actor tokens fell 29.54%. The report notes that graph authorship, selection, and recovery can outweigh avoided callbacks. Its receipt adapters are task specific.

Compare the callback boundary with [[MiniMax Code]] and the module removal strategy in [[SHarP]].
