---
name: review
description: "Review changes across Standards, Spec, Correctness, Regression, and Security. Defaults to uncommitted changes against HEAD. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

## Choose the review scope and baseline

- **Default:** If no other scope or baseline is clear, review current uncommitted changes against `HEAD` in each repo in scope. Use `git diff HEAD` for staged and unstaged changes. Proceed without asking for confirmation.
- **Explicit range or target:** Honor the requested scope. For a review since a ref, use `git diff --merge-base <ref>`. If the user asks for a PR, use its base and head rather than unrelated local changes. Ask only if the requested comparison can't be determined.

Include non-ignored untracked files (`git ls-files --others --exclude-standard`) when reviewing the worktree. For committed changes, list the commits in the review range (e.g. `git log <ref>..HEAD --oneline`). State the scope and baseline used. Resolve the refs and confirm there are changes before launching reviewers. If the default scope is empty, say there are no uncommitted changes to review; don't silently switch to committed changes.

## Standards

Does the code conform to this repo's documented coding standards?

### Standards sources and smell baseline

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### Language and framework idioms

Would a core maintainer write it this way? Think Taylor Otwell writing Laravel PHP or José Valim writing Elixir. The project's own standards for clean, well-organized code come first. Where they leave room and the code is messy, stand on the shoulders of those maintainers: use their code as a reference for clearer, more idiomatic choices. Treat those suggestions as judgement calls, not violations.

### Review brief

Include the standards-source files, **the smell baseline pasted in full**, and the language and framework idioms guidance in the reviewer prompt.

Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); and (b) any baseline smell you spot: name it and quote the hunk. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but baseline smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces.

## Spec

Does the code faithfully implement the originating issue / spec?

### Spec source

Look for the originating spec, in this order:

1. Issue references in the commit messages (`#123`, `Closes #45`, GitLab `!67`, etc.), if you can identify and access the tracker.
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If there isn't one, report "no spec available" and continue with the other axes.

### Review brief

Include the path or fetched contents of the spec in the reviewer prompt.

Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding.

## Correctness

Does the new or changed behavior work, even where the spec is silent? Trace edge cases, failure paths, and domain invariants. Run focused tests when practical and call out what wasn't verified.

## Regression

What existing behavior could this change unintentionally break? Compare against the baseline and check affected callers, domain workflows, and compatibility contracts. Use existing tests and nearby code to distinguish intentional changes from regressions.

## Security

Does the diff introduce a vulnerability or grant access users shouldn't have? Review trust boundaries, server-side authorization (including resource ownership and tenant isolation), untrusted input, and sensitive data handling. Report the affected code, impact, and recommended fix; keep verification defensive.

## Run and report

Run each applicable axis as a **parallel sub-agent** with fresh context. Give each the chosen scope, baseline, commands to inspect the changes, and its review brief. If sub-agents aren't available, do separate passes yourself. Skip only the Spec pass when no spec is available.

### Report findings

Respect the engineer’s time: report only issues worth fixing, and make each finding easy to act on. Omit nits, personal preferences, and optional refactors without a concrete payoff. Sort findings by severity (High, Medium, Low) **within** each axis; a low-severity issue should still be worth fixing.

Keep the five headings: `## Standards`, `## Spec`, `## Correctness`, `## Regression`, and `## Security`. Put each finding under its best-fit heading once. Use one bullet per finding, usually one or two sentences:

- **[Severity] What’s wrong** — `path:line`. State the concrete impact and the smallest useful fix.

Cite the relevant rule or requirement where applicable; quote only what’s needed. Use “No actionable findings” or “Skipped — no spec available” for empty sections. Mention verification gaps only if they materially affect confidence. Skip the review narration, repeated counts, and recap—the findings are the summary.

## Why separate the axes?

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
