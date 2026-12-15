---
name: lean-ladder-help
description: "Quick reference for lean-ladder levels, skills and triggers. One-shot display. Use for \"lean-ladder help\", \"lean help\", \"how do I use lean-ladder\"."
---

# Lean Ladder Help

Display this reference card when invoked. One-shot: do NOT change mode or
persist anything.

## Levels

| Level | Trigger | What changes |
|-------|---------|-------------|
| **Lite** | "lean lite" | Build what was asked, name the smaller option in one line. |
| **Full** | "lean full", "be lazy", "yagni" | The smallest complete change, a check where the logic needs one, and a reply that names what was skipped and any risk. Default. |
| **Ultra** | "lean ultra" | Also questions the request and pushes back before building. |

Level sticks until changed or session end.

## Skills

| Skill | Trigger | What it does |
|-------|---------|--------------|
| **lean-ladder** | "be lazy", "yagni", "minimal solution" | Lazy mode itself: least new code, clear replies that name skipped work and risks. |
| **lean-ladder-review** | "review this", "review my PR" | Quality review of a change: bugs, security, load, missing tests, speed, what to cut. Each finding says what goes wrong and how to fix it. |
| **lean-ladder-audit** | "audit this codebase", "find bloat" | The same quality review for the whole repo, ranked. |
| **lean-ladder-debt** | "lean debt", "list the shortcuts" | Collects `lean:` (and `shortcut:` / `ponytail:`) comments into a debt ledger. |
| **lean-ladder-task-to-pr** | "lean-ladder task to PR" | A task in, a reviewed GitHub PR out: code, PR, then review rounds until nothing is left. Runs only when you ask for it by name. |
| **lean-ladder-help** | "lean-ladder help" | This card. |

## Shortcut comments

A deliberate shortcut with a known limit gets a comment naming the limit and
when to upgrade: `# lean: global lock, per-account locks if throughput matters`.
lean-ladder-debt lists them; review and audit treat them as decisions, not findings.

## Deactivate

Say "stop lean mode" or "normal mode". Resume anytime with "be lazy" or "lean full".

## More

Based on Ponytail: https://github.com/DietrichGebert/ponytail
