# Online and Offline Harness Improvement

**Papers:** [[Continual Harness]], [[BOXBOX]], [[AIDE2]], [[Cache Engineering for Agents]]

Harness and agent-policy improvement differs along two axes: whether changes are learned from reusable prior tasks or the current task, and whether they take effect before a task, between attempts, or inside an ongoing execution. BOXBOX evaluates one online point in this design space; the comparison below is grounded in its reported baselines and should not be read as a universal ranking.

| Approach | Feedback and timing | Execution continuity | Reported evidence |
| --- | --- | --- | --- |
| Frozen harness | No revision during the task | One task-solving run | 1.442× Speedup@4h; $23.22 mean model cost/run |
| Offline Harness Evolution | Revises on training tasks, selects a harness on validation, then fixes it for test tasks | Test task uses the selected harness without in-task revision | 1.281×; $24.56/run. Offline costs bring the paper's estimate to at least $33.73 per test run when amortized as described. |
| Harness Scaling | External controller revises between attempts on the same task | Retains project progress but starts a new agent session, resetting execution context | 1.539×; $12.98/run |
| BOXBOX | Task-solving agent triggers revision from its current trajectory | Kernel hot-reloads after validation while preserving trajectory, workspace, and terminal session | 1.702×; $16.43/run |
| Continual Harness | Refiner edits prompt, sub-agents, skills, and memory every $F$ steps in the live episode; a slower outer loop trains model weights from teacher-relabeled rollouts | Embodied environment continues without resets within each refinement episode and across co-learning iterations | Pokémon Red/Emerald milestone efficiency improves over a minimal harness, with gains dependent on model capability; separate co-learning runs show sustained Gemma-4 milestone progress using a frontier teacher |

The first four rows share BOXBOX's PERFRACE evaluation and matched four-hour budgets; BOXBOX is higher on Speedup@4h and the reported Speedup/$, while Harness Scaling has lower mean model cost. Continual Harness uses a different embodied-game benchmark, metrics, and training loop, so its results cannot be ranked against the PERFRACE speedups. The distinction matters: model cost, milestone efficiency, and correctness-preserving code speedup measure different outcomes.

## Mechanistic differences

- **Who chooses to revise?** BOXBOX lets the task agent decide from emerging task evidence; Harness Scaling delegates revision timing to an outer controller.
- **What scope is editable?** BOXBOX exposes the full executable harness. The paper's restricted-editing ablation performs worse on its 14-task subset, but does not prove unrestricted editing is best in other settings.
- **What survives the update?** BOXBOX transfers the trajectory, terminal session, and workspace into the reloaded runtime. Harness Scaling preserves project files but resets conversational execution context between attempts.
- **Are model weights updated?** Not in BOXBOX's harness-revision loop. Continual Harness additionally trains student weights between iterations using process-reward scoring and frontier-teacher relabeling. Its harness still changes online during each rollout.
- **What does “improvement” refer to?** A better harness can improve how the agent acts and learns; it is distinct from directly editing the task artifact. Claims about weight improvement need to account for teacher supervision and the training budget.

[[Cache Engineering for Agents]] offers a related but separate RSI example: its recursively improved policy changes active KV-cache participation and is evaluated on held-out tasks. It does not perform Continual Harness's online harness edits or the described model–harness co-learning. See [[Agent Self-Improvement]] for a broader taxonomy. [[Harness–Engine Coordination]] and [[Agentic Serving Scheduling HEAR and TAO]] address serving interfaces and scheduling, not harness self-revision.

[[AIDE2]] operates one level up from these task-local harness revisions: its outer loop changes the research agent's own code and tests candidates across multiple AI R&D tasks under fixed budgets. Its selection and ignition evidence is distinct from the PERFRACE comparison above; see [[Recursive Self-Improvement Mechanisms]].

## Evidence at selection and execution

[[GEPA]] selects prompt candidates using task examples and traces during optimization. [[HarnessPro]] selects offline harness variants using generated tests and cost, offering several deployment operating points. [[Harness-Squared]] uses current-task contrasts to select online edits and carries lessons across tasks. [[Meta-Squared]] can use verifier information when learning editing guidance offline, then freezes that guidance and relies on the live trajectory for task-local edits. Compare these approaches by separately accounting for training feedback, online edit overhead, and held-out outcome measurement.

## Who controls the feedback?

[[ExecCritic]] separates test authoring from source repair and freezes qualified tests before repair. [[Verifier-Harness Co-Evolution]] updates the verifier between tasks and uses it to gate both immediate repairs and retained experience. [[HarnessPro]] uses generated tests to select offline harness variants. Compare the evidence that qualifies each feedback source and check whether evaluation remains independent of the signal that selected the revision. To compare the ability of the editors themselves, hold the target harness fixed as in [[Waiting for Gödel]].

## Behavioral rules and their evaluation

[[Behavioral Rubrics for Harness Evolution]] learns portable behavioral requirements from failures and tracks their implementations. [[Done But Still Working]] evaluates one class of behavioral rules by holding the observed trajectory fixed up to the stopping decision. Rules that steer earlier actions require new rollouts.
