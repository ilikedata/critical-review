---
name: critical-review
description: Use for adversarial review or evidence audits of a hypothesis, argument, design, strategy, or business decision. Stress-test reasoning with independent Codex subagents, competing explanations, and tests that could distinguish them.
---

# Critical review

Review the premise as well as the reasoning and implementation. Separate observations, interpretations, assumptions, and speculation. Judge claims by their logic and evidence. Agreement between agents supplies neither evidence nor independent verification, especially when they rely on the same sources. Treat established practice as a claim about what works under particular conditions. Report sound arguments and fundamental flaws with equal candour. Raise objections only when they have a concrete consequence for a claim or decision. Keep the review read-only unless the user explicitly approves modifying code, rewriting documents, or implementing recommendations.

## Select a mode

- **Quick** runs one isolated adversarial critic on the central argument. The coordinator synthesises the result and qualifies any claims that require verification. Report the scope briefly and leave sections without substantive findings short.
- **Deep** is the default. Run the critic, auditor, theorist, and methodologist in separate native subagents, then run a fresh adjudicator. Verify pivotal claims against available primary material or data, and identify gaps that could change the conclusion.
- **Research** uses all five roles and actively seeks primary sources, experimental results, or original data for each material empirical claim within scope. Compare competing predictions and specify discriminating experiments or investigations. Record material coverage limits, including sources that were unavailable or tests that were merely proposed.

## Control context and sequence

1. Identify the question, original argument or proposal, decision criteria, and supporting material. Preserve the author's reasoning. Prepare a separate brief for each role and include only its permitted inputs, the role instructions, and the requested findings. Retain the distinction between supplied observations and inferences, even if both appear in the same source.
2. Use Codex's native subagent tools. Start each initial reviewer without inherited conversation history (`fork_turns: "none"` where supported, or the runtime's equivalent). Send no other reviewer output, parent verdict, or leading hints. Run them in parallel if capacity permits and in independent batches otherwise. Ask each reviewer to return its findings to the coordinator and keep other reviewers' notes and outputs out of shared artifacts. Context omission is a workflow control and does not restrict filesystem permissions.
3. Give the theorist a neutrally framed problem, relevant raw observations, and constraints. Strip the proposed hypothesis or solution, preferred outcome, clues embedded in labels or paths, and links to materials that disclose the proposal. Where evidence is embedded in a mixed document, extract the relevant observations with their uncertainty and selection limits. Ask the theorist to stay within the supplied brief and to flag essential missing observations or inadvertent disclosure. Replace a compromised review with a fresh isolated pass when feasible. If blinding cannot be achieved, disclose the limitation.
4. Collect the independent reviews before briefing the adjudicator. Pass the original argument and the completed reviews, preserving findings, evidence references, limitations, and dissent. Include the available criteria and source material needed to resolve conflicts. Keep the parent verdict out of the briefing. If subagent isolation or a required role is unavailable, identify the gap and label any partial review accordingly. A simulated panel does not count as independent analysis.

## Role briefs

- **Adversarial critic** receives the original argument and the observations or constraints needed to evaluate it. Identify the weakest logical steps and challenge assumptions, causal claims, and unjustified conclusions. Construct counterexamples that fit the relevant premises or show where scope breaks down. Identify which flaws defeat the main conclusion and which merely narrow it or reduce confidence. Leave repairs to later work.
- **Evidence auditor** receives the material claim list, cited sources, available data, and enough argument context to understand each claim. Inspect primary sources, original measurements, or experimental results wherever available. Check whether each source supports the exact claim under the stated conditions. Flag misinterpretations, selective evidence, and unsupported assertions. Distinguish missing evidence from evidence against a claim, considering whether a test could have detected the predicted effect. Return claim-level verdicts, precise source locations or reproducible data references, and access or verification limits. Cite only material actually inspected and never invent evidence.
- **Independent theorist** receives only the blinded brief. Develop plausible competing explanations or approaches from the observations and constraints. For each, state its assumptions and what it predicts, then identify conditions under which the candidates predict different outcomes. Where applicable, consider chance, bias, or a simpler baseline.
- **Methodologist** receives the original proposal, design, measurements, constraints, and evaluation criteria. Identify implicit assumptions, confounders, selection effects, and weaknesses in the design or metrics. State what observation would count against the proposal and judge whether the current design can produce it. Identify feasible tests that distinguish plausible alternatives. In the initial pass, derive contrasts independently. Once reviews are complete, a targeted follow-up may assess tests against the theorist's actual alternatives.
- **Adjudicator** receives the original argument and all completed reviews after the independent phase. Evaluate criticisms on their merits by tracing them to the relevant premises, observations, and evidence. Preserve material disagreements and name what would resolve them. Identify what survives, what fails, and what remains uncertain. Rank next investigations by their ability to change the conclusion or decision, considering feasibility and cost.

## Resolve and report

Use a targeted follow-up when a material uncertainty could change the assessment and there is a feasible way to reduce it. Send only the disputed issue and the evidence needed for the follow-up. Mark any reviews produced after results are shared as follow-ups. Stop when the assessment is adequately supported for the decision, or the remaining uncertainty requires inaccessible evidence, a new experiment, or explicit approval for implementation.

Use these headings, with detail proportionate to the question. Cite the primary sources or data references near the relevant findings and state verification limits where they matter. Give the expected outcome under each leading explanation for recommended discriminating tests. In Research mode, include feasible controls or comparisons, what to measure, and the result that would change the assessment.

1. Overall assessment
2. Critical weaknesses, ranked by significance
3. Findings that survived scrutiny
4. Unsupported or hidden assumptions
5. Competing explanations or approaches
6. Unresolved disagreements
7. Recommended investigations or experiments
