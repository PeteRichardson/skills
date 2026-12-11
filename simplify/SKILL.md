---
name: simplify
description: Simplify changed code after its tests pass, without changing behavior. Use when a workflow checklist calls for /simplify, when the user says "simplify this" or "review the diff for complexity", or after finishing a fix or feature and before committing.
---

# Simplify

Review the code a change touched, and make it simpler without changing what
it does. A simplify pass runs after the tests pass and before the commit:
the tests are what prove the behavior stayed.

## What it is not

- **Not a redesign.** The change's interface, scope and approach were
  decided before it; simplifying works inside them. A change that needs a
  redesign is a different piece of work — say so, do not start it.
- **Not a second opinion on the whole codebase.** Only the diff is in scope.
  Pre-existing complexity the change did not touch stays; note it if it
  matters, and propose an issue for it.
- **Not a formatting pass.** The formatter already ran.

## The pass

1. Read the diff, complete: `git diff` against the base, or the staged diff
   when the commit is staged. Every changed hunk, production code and tests
   both.
2. For each hunk, ask the questions below in order. Simplify what earns it;
   the rest stays.
3. Re-run the tests after any change — the project's suite command, or the
   one its `/run-tests` skill finds. A simplify pass that breaks a test has
   not simplified anything; revert that edit.
4. Report: what was simplified, and what was deliberately left alone.
   "Nothing to change" is a valid result and worth stating as one.

## The questions

In order of how much they cost when ignored:

- **Dead weight.** Code the change made unreachable, unused, or impossible
  to fail. Delete it. A defensive branch that the types or an earlier check
  already excludes: delete it, or keep it with a comment saying why it
  cannot fire — a silent guess is worse than either.
- **Speculative generality.** Parameters, flags, variants or extension
  points the change does not need today. "A future caller might want it" is
  not a caller. Cut to what the diff's own use requires.
- **Duplication the change introduced.** Two hunks that say the same thing:
  one helper. The same three lines a third time: a helper. But do not
  extract a helper for something that appears once — a premature abstraction
  is a cost with no payer yet.
- **Names that lie or hide.** A name that no longer matches what the code
  does, or that forces the reader into the body to learn what it returns.
  Rename.
- **Comments that narrate.** Comments that restate the diff ("adds a check
  for…"), narrate revision history, or explain what the next line plainly
  does. Keep the comment that states the why, the constraint, or the trap;
  delete the rest.
- **Complexity that earns nothing.** A loop where a fold reads, a nested
  match where two flat ones do, an intermediate collection kept only for
  shape. Flatten — but only where the result is plainly the same behavior.

## Behavior is the contract

Every edit must preserve what the change does, including its errors and its
edge cases. When an edit is not obviously behavior-preserving, it does not
belong in a simplify pass: it belongs in a separate commit, or it does not
happen. Tests green before and after is the floor, not the ceiling — a test
that was already too weak can pass both sides of a wrong simplification, so
read the diff of the diff, not just the result lines.

## When the skill runs inside a workflow

A workflow checklist (for example `/work-issue` Phase 4) counts this item
done when the pass above ran and was reported — by whatever mechanism the
harness has for loading a skill: a tool call, a `/skill:<name>` load, or
reading this file and executing it. The report is the evidence: state what
was simplified and what was left, or state plainly that the diff needed
nothing. A harness hook that gates the commit on this skill (Claude Code's
`require-simplify-before-pr.py`) is enforcement, not a substitute: the pass
still runs.