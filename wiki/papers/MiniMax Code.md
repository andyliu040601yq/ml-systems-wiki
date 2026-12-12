# MiniMax Code: Harness Engineering for Agent Efficiency

**Source:** `raw/papers/paper-minimax_code_harness_engineering_for_agent_efficiency.pdf` (MiniMax Code, technical report, 2026; report evaluates MiniMax Code 0.8.0)

## Efficiency model

The report treats efficiency as a property of the model–harness pair, not model capability alone. It defines accepted work per scarce resource and organizes design around three layers:

1. **Token efficiency:** reduce repeated context reads, tool-schema tokens, request count, and unnecessary model work.
2. **Attention efficiency:** reduce human time spent reorienting, polling, relaying constraints, and coordinating parallel sessions.
3. **Leverage efficiency:** package useful workflows into reusable skills, plugins, and Mini Apps so later tasks amortize the cost of building them.

The intended quality gate is non-inferiority to a reference harness before counting resource savings as an optimization. The report uses a five-point margin in some pre-registered evaluations, but explicitly notes that many experiments (including the eight-harness comparison and several ablations) did not have a pre-registered margin; those results should be read as point estimates or paired intervals, not formal non-inferiority verdicts.

## Main system mechanisms

- **Prefix Freeze:** keep the prompt/tool prefix byte-identical within a compaction window to preserve provider cache hits, including across tool updates.
- **Tool Search:** keep common tools inline, defer large extension catalogs, and retrieve/invoke a selected tool on demand. The reported policy defers extension tools when the catalog exceeds 27.5k estimated tokens or 64 tools.
- **Programmatic Tool Calling (PTC):** let the model batch tool operations in JavaScript inside a worker. Intermediate outputs stay outside the model conversation and only selected results return to context.
- **Compaction and memory:** compact long histories asynchronously, retain a concise active ledger, and retrieve archived transcript segments on demand.
- **Compact perception:** use browser programs and compact browser/desktop observations to reduce repeated interaction and screenshot payloads.
- **Coordinator/worker roles:** a persistent “Bunny” coordinator holds user intent and constraints while delegating bounded task sessions. A stronger model can handle coordination and lower-cost models can execute routine work. The report estimates rather than directly measures much of the human-attention effect.
- **Reusable capabilities:** skills, plugins, and Mini Apps are treated as investments whose future savings must exceed build/upkeep cost and the always-on context tax they impose.

## Evidence

In a single-run comparison using the same M4 checkpoint across eight coding harnesses and 230 tasks, the top six scores fall within 1.31 points (56.87–58.18%), while raw token use ranges from 20.68M to 48.23M per task. MiniMax Code reports 57.59% versus Claude Code’s 58.18%, with 57.1% fewer raw tokens and 55.1% lower weighted token cost. Because this snapshot uses one run and native harness defaults, it is evidence of a cost gap under that setup, not a formal quality-equivalence result.

Mechanism-level evaluations report, among other results, 46.4% fewer input tokens from Tool Search with 162 MCP tools; PTC reduces tokens by 23% on an internal coding benchmark and 44% on GDPval; compact perception reduces token use in browser and computer-use settings. Other parts of the report evaluate coordinator/worker routing and reusable capability packaging, but attention savings rely on converted or simulated-user measures, and leverage lacks paired counterfactual estimates of realized reuse and build cost.

## Interpretation and limitations

MiniMax Code is a feature-rich efficiency-oriented harness, unlike [[Freehand]]’s deliberately minimal interface. The shared principle is that efficiency comes from matching control and context to the task and model; the concrete design choices differ. Compared with [[Meta-Harness]], [[AHE]], and [[HarnessX]], MiniMax Code describes a hand-engineered product and evaluates its mechanisms rather than evolving the harness itself. See [[Agent Harness Design and Efficiency]] for a structured comparison.

The report explicitly identifies proxy limitations: accepted tasks are not economic value, attention is not directly human-timed in much of the study, leverage is not fully counterfactually measured, some benchmark slices informed iteration, and many comparisons lack pre-registered non-inferiority margins. Point-in-time API prices and version differences also affect cost results. Resource savings should therefore be reported alongside quality, failures, latency, human attention measurement, and full task costs.
