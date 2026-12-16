# Critical Review

`critical-review` is an instruction-only skill for testing whether a hypothesis, argument, design, or decision holds up under scrutiny. It uses native subagents with role-specific briefs. The review can verify claims against evidence, develop competing explanations independently, and identify what would change the conclusion.

Use it when the strength of the reasoning matters to a decision. For example, you might review whether a study supports a causal claim, whether an architecture meets its operating constraints, whether a product experiment justifies rollout, or whether a business strategy depends on an untested assumption. The assessment can conclude that an argument is sound, needs qualification, or fails on a central point.

## Install and invoke

Clone this repository and run the install commands for your client from the repository root.

```sh
git clone https://github.com/ilikedata/critical-review.git
cd critical-review
```

### Codex

Use a Codex client with native subagents. These commands install the skill for all your local Codex projects.

```sh
mkdir -p "$HOME/.agents/skills/critical-review"
cp critical-review/SKILL.md "$HOME/.agents/skills/critical-review/SKILL.md"
```

In your Codex project, type `$critical-review Deep` followed by your review question. If the skill is missing from the picker, restart Codex.

### Claude Code

These commands install the skill for all your local Claude Code projects.

```sh
mkdir -p "$HOME/.claude/skills/critical-review"
cp critical-review/SKILL.md "$HOME/.claude/skills/critical-review/SKILL.md"
```

In Claude Code, type `/critical-review Deep` followed by your review question. The workflow calls for the `Agent` tool with non-forked subagents so that each reviewer starts with a fresh context and receives only its brief. [Claude Code skills](https://code.claude.com/docs/en/skills) · [Claude Code subagents](https://code.claude.com/docs/en/sub-agents)

To update either installation, copy the latest `SKILL.md` to the same directory.

## Choose a mode

Omit the mode to use **Deep**. Include `Quick` or `Research` in your prompt to select either of those modes.

| Mode | Use it for | What runs |
| --- | --- | --- |
| **Quick** | A first pass on a focused claim or decision, such as finding a counterexample before a design review. | One isolated adversarial critic. The main agent summarises the important weaknesses and flags claims that need verification. |
| **Deep** | A consequential decision or an argument that depends on several assumptions or lines of evidence. | Four initial reviewers work independently. A fresh adjudicator evaluates their findings. The evidence auditor checks pivotal claims against available primary material or data. |
| **Research** | A decision that turns on empirical claims, conflicting evidence, or experiments that have yet to be designed. | The same five roles, with active primary-source verification for material empirical claims in scope, explicit comparisons of competing predictions, and proposed tests with controls and decision criteria where feasible. |

## Prepare a review

Give the reviewer the question you need answered, the proposed conclusion or decision, and the evidence behind it. Include the original reasoning when available. For empirical claims, point to original data, experimental results, or primary sources the reviewer can access. Specify practical constraints and what would count as success if those details affect the decision.

Use this template when the context is spread across several documents or datasets. In Claude Code, start with `/critical-review Deep`. The same command substitution applies to the examples below.

```text
$critical-review Deep

Question or decision:
Proposed conclusion and why we believe it:
Observations or measurements:
Primary sources, data, or relevant files:
Constraints and decision criteria:
Known gaps in the evidence:
```

Label measured observations separately from your interpretation. If a single document mixes evidence with the proposed explanation, the coordinator can extract the relevant observations for the blinded theorist. For Research mode, state which claims matter most and identify any sources the reviewer cannot access.

## How the review works

In Deep and Research, each initial reviewer starts without the parent conversation and receives only the material needed for its role. Initial reviewers work in parallel when capacity permits and in independent batches otherwise. They return their findings to the main agent without seeing one another’s work. The adjudicator starts after those reviews are complete.

| Role | Brief | What it contributes |
| --- | --- | --- |
| **Adversarial critic** | Original argument and relevant observations or constraints. | Challenges the premise and its weakest logical steps. Builds counterexamples, distinguishes flaws that defeat the conclusion from narrower weaknesses, and leaves repairs to later work. |
| **Evidence auditor** | Material claims, cited sources, available data, and the context needed to interpret them. | Checks what the evidence actually supports. Flags unsupported assertions, selective use, and misinterpretation. Distinguishes missing evidence from a result that weighs against a claim. |
| **Independent theorist** | The underlying problem, relevant observations and constraints. The proposed hypothesis, solution, and preferred outcome are withheld. | Develops competing explanations or approaches and identifies conditions under which they predict different results. |
| **Methodologist** | The proposal, design, measurements, constraints, and evaluation criteria. | Identifies confounding, selection effects, and metric weaknesses. Checks whether the claim can be falsified and proposes tests that could distinguish alternatives. |
| **Adjudicator** | Original argument, completed independent reviews, and any supporting evidence needed to resolve conflicts. | Weighs criticisms by their logic and evidence, preserves material disagreements, and ranks investigations by whether they could change the decision. |

Agreement between agents adds no evidentiary weight by itself. For example, two agents citing the same study still rely on one study. Context isolation controls what appears in each brief. It does not change filesystem permissions. The report identifies any material limits on blinding, subagent availability, or source access.

A targeted follow-up can investigate a disputed claim when resolving it could change the assessment. The review ends once the evidence supports a decision at the required level or the remaining uncertainty needs additional evidence, an experiment, or approval to implement changes.

## What the report contains

1. **Overall assessment** — what the evidence warrants and what that means for the decision.
2. **Critical weaknesses, ranked by significance** — flaws ordered by their impact on the conclusion.
3. **Findings that survived scrutiny** — observations or arguments that still hold after review.
4. **Unsupported or hidden assumptions** — premises the conclusion depends on and the evidence for them.
5. **Competing explanations or approaches** — plausible alternatives and, where relevant, how their predictions differ.
6. **Unresolved disagreements** — substantive differences in interpretation or judgement and what could resolve them.
7. **Recommended investigations or experiments** — the next checks ranked by their ability to reduce uncertainty or change the decision.

A Quick report may keep some sections brief. A Research report should cite inspected primary material near the relevant findings and spell out what to measure, what comparison to make, and what result would change the assessment. The review is read-only. Code changes, document rewrites, and implementation require explicit approval.

## Worked example

```text
$critical-review Deep

We think enabling in-process caching reduced API p95 latency by 25%.
In one region, aggregate p95 fell from 400 ms to 300 ms across two
consecutive one-hour windows, with caching off and then on.
The slower reporting endpoint's share of requests fell from 40% to 10%.
We have no endpoint-level latency distributions and no concurrent control.
Does this justify rolling out caching to every region?
```

The synthetic data establish a 25% decline in aggregate p95. The shift away from reporting requests could produce that decline with unchanged endpoint latencies, so the causal effect of caching remains unresolved. The blinded theorist can reach a traffic-mix explanation from the observations alone. A useful next test would randomise comparable serving pools to caching on and off, run them concurrently, and compare p95 at a common endpoint mix while tracking errors and timeouts. Repeating the comparison in representative regions would address whether the effect generalises.

Two other ways to frame a request:

- **Quick, architecture.** “`$critical-review Quick` Review the claim that replacing our queue with direct calls simplifies the system without weakening reliability. Requests must survive a downstream outage and clients retry on timeout. Identify the most consequential counterexample.”
- **Research, scientific evidence.** “`$critical-review Research` We attribute higher seed germination to a change in light exposure. Audit the linked trial records and primary studies for that claim, consider differences in moisture and seed batches, and design a test that would distinguish the leading explanations.”

## Validation

The skill consists of [one instruction file](critical-review/SKILL.md) and passed Codex’s skill structure validator. A live Deep test used the caching example above and exercised all five roles, including a theorist brief that withheld the caching hypothesis. A separate Quick test verified that Codex launched a single isolated critic. These tests covered structure and delegation. They did not exercise Research mode’s external primary-source verification.

The Claude Code instructions follow its documented skills and subagent interfaces. The review workflow has only been tested live in Codex.
