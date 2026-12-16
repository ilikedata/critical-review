# Critical Review

`critical-review` is a Codex skill for stress-testing a hypothesis, argument, design, or decision. It uses native Codex subagents to challenge reasoning, verify evidence, generate competing explanations, and identify tests that could change the conclusion. It applies to scientific research, engineering, architecture, strategy, and business decisions.

## Install

Use a Codex client with native subagents. From this repository’s root, copy the skill into your user-wide skills directory:

```sh
mkdir -p "$HOME/.agents/skills/critical-review"
cp critical-review/SKILL.md "$HOME/.agents/skills/critical-review/SKILL.md"
```

Invoke `$critical-review` in any Codex project. If it does not appear in the skill picker, restart Codex.

## Use

Give Codex the claim or proposal, the observations behind it, and any relevant data, sources, or constraints. Specify a mode when you want to override the default.

```text
$critical-review Deep
We think enabling in-process caching reduced API p95 latency by 25%.
In one region, p95 fell from 400 ms to 300 ms across two consecutive hours.
The slower reporting endpoint's share of requests fell from 40% to 10%.
Does this justify rolling out caching to every region?
```

| Mode | What it does |
| --- | --- |
| Quick | Runs one isolated adversarial critic and summarises the main weaknesses. |
| Deep (default) | Runs independent critic, evidence auditor, theorist, and methodologist reviews, followed by a fresh adjudicator. |
| Research | Uses all five roles, actively checks primary evidence for material empirical claims, and designs tests that can distinguish competing explanations. |

In Deep and Research modes, the theorist receives the observations and constraints with the proposed explanation withheld. The adjudicator receives the original argument and completed reviews, weighs criticisms on their merits, and preserves unresolved disagreements. The report ranks weaknesses, identifies what survives scrutiny, and prioritises investigations that could change the assessment.

The review is read-only. Code changes, document rewrites, and implementation require explicit approval.
