# Freehand: The Bitter Lesson Comes to Agent Harnesses

**Source:** `raw/papers/paper-freehand_the_bitter_lesson_comes_to_agent_harnesses.pdf` (Zezi Zeng et al., arXiv:2612.02442v1, 2026-12-01)

## Design question

Many coding-agent harnesses prescribe a workflow, expose a large set of specialized tools, and compact the conversation at fixed thresholds. Freehand asks whether these presets help frontier models or constrain them. It leaves task strategy, execution details, and working-memory management to the model while retaining environmental boundaries such as permissions, sandboxing, and total budgets.

The model-facing interface has three elements:

- A short runtime description (about 200 words) that explains the loop and available controls without prescribing a task-solving workflow.
- A general shell tool, `bash(command, timeout_s?)`, through which the model can compose task-specific scripts and set command timeouts itself.
- An editable file containing the conversation in the provider-native message format. The model can inspect, prune, reorganize, or insert native image blocks through the shell. A status footer reports turn number, active context, cumulative tokens and cost, and elapsed time, so the model can decide whether memory management is worthwhile.

The key design principle is that handing the model a decision requires also exposing the corresponding control. A shell without control of timeout, an append-only transcript, or no view of accumulated cost would leave important decisions fixed in the harness.

## Evaluation and findings

The report evaluates GPT-6-astra and Claude Opus 5.5 on Terminal-Bench 4, Terminal-Bench Science, Agents’ Last Exam, OSWorld 2.1, and AutomationBench, and Gemini 4 Carbon on Terminal-Bench 4 (11 frontier model–benchmark settings). Against the first-party harnesses, Freehand reports higher scores in all 11 settings, with a 5.1 percentage-point average advantage and 49% lower mean task cost; a controlled runtime rerun reports other harnesses taking 17–62% longer. The experiments use high reasoning effort and isolated containers or VMs.

The paper also reports a model-capability interaction on Terminal-Bench 4: three lower-tier models score 5.1–6.7 points higher with their first-party harnesses than with Freehand, while Freehand is 2.5–7.6 points higher for three frontier models. This supports a conditional claim that external presets can help weaker models and constrain stronger ones in these tested settings; it does not locate a general capability threshold for all tasks or harnesses.

Trajectory analysis associates the results with model-authored multi-step shell programs, fewer polling/reminder turns, and horizon-sensitive transcript editing. On short tasks, the model usually leaves memory untouched; on long-horizon or GUI tasks it more often edits prior context and inserts or removes screenshots.

## Relationship to other harness designs

Freehand minimizes task-specific decisions made outside the model. [[MiniMax Code]] takes a different path: it engineers explicit mechanisms for token, human-attention, and reuse efficiency, while still giving the model direct control over selected runtime choices. [[Meta-Harness]], [[AHE]], and [[HarnessX]] study evolving a harness from task feedback rather than choosing a fixed minimal or optimized design. These approaches and their evidence boundaries are compared in [[Agent Harness Design and Efficiency]].

Freehand does not claim that prompt-level minimalism is a complete safety system. Its authors place safety boundaries in the execution environment and recommend scoped credentials and isolation for shell access. Their model-capability results motivate further study of how harness complexity should vary with model, task horizon, and reasoning budget.
