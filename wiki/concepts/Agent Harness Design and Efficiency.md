# Agent Harness Design and Efficiency

**Sources:** [[Freehand]], [[MiniMax Code]], [[Meta-Harness]], [[AHE]], [[HarnessX]], [[Harness-Delta Attribution]], [[SHarP]]

An agent harness controls how a model receives context, acts through tools, manages state, and spends resources. Its design is a joint choice with the model and task: scaffolding can provide useful structure to a weaker model, while fixed workflows and interfaces can restrict a stronger model that could adapt its behavior to the task.

## Design dimensions

- **Decision authority:** which choices are made before the task by the harness, and which are delegated to the model?
- **Action interface:** is the model given specialized tools, or a general execution primitive from which it can compose task-specific programs?
- **Working state:** is history append-only and compacted by threshold, or can the model inspect and edit persistent memory directly?
- **Resource feedback:** can the model see token/cost/time usage and adjust timeouts, calls, or memory accordingly?
- **Efficiency objective:** are machine tokens, latency, human attention, failures/rework, and reusable workflow costs measured separately?
- **Environment boundary:** can permissions, sandboxing, and total budgets be enforced outside the model-facing prompt and tool policy?

## Conditional design evidence

[[Freehand]] tests a minimal, autonomy-first harness: a short prompt, shell, editable native transcript, and resource meter. Its evidence suggests that frontier-model outcomes can benefit from fewer prescribed decisions in the tested coding, science, research, GUI, and automation tasks, while lower-tier models gain from first-party presets on Terminal-Bench 4.

[[MiniMax Code]] engineers a richer set of mechanisms to reduce repeated context costs and human coordination. Its three-layer model separates token efficiency, attention efficiency, and capability reuse. This lets a harness explicitly expose, defer, batch, compact, route, and package work, while imposing a quality gate on efficiency claims. The report also documents the limits of its metrics, including simulated attention estimates and missing counterfactual reuse measurements.

These results are not contradictory head-to-head evidence: model families, tasks, versions, baselines, and metrics differ. Together they motivate measuring harness complexity as a function of model capability and task horizon rather than assuming that either “more scaffolding” or “less scaffolding” is universally better.
[[SHarP]] adds a subtractive design question: which existing modules can be removed while preserving performance and reducing token cost? Its ablations show substantial but task-dependent redundancy, including cases where removed stopping or retrieval mechanisms increase cost or where aggressive pruning harms success. This supports measuring each module in context rather than assuming complexity is either beneficial or wasteful.

## Harnesses as design or optimization targets

Freehand and MiniMax Code are designed harnesses; [[Meta-Harness]], [[AHE]], and [[HarnessX]] search or evolve harness components from feedback. A better evolved benchmark score may reflect overfitting or extra inference compute, so use [[Harness Evolution Gain Attribution]] to interpret deltas. Compare the static design approaches and evolution methods in [[Agent Harness Design and Efficiency Comparison]] and [[Automated Harness Engineering Methods]].

## Calls per task and tokens per call

[[HarnessMM]] removes reasoning callbacks when a previously resolved action is ready. [[RSI for Agent Token Efficiency]] finds savings with little change in call count by reducing repeated input or checker output. Measure input and output separately by call role, along with calls per task and success. Report the search and validation budget separately from deployment tokens so the expected task volume can be used to judge amortization.
