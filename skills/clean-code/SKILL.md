---
name: clean-code
description: Apply Clean Code principles when writing, editing, refactoring or reviewing source code. Fix code smells, AI slop, warnings and unsafe changes.
---

After each edit and each shell command in a Git worktree, hooks check changed lines in TS, TSX, JS, JSX and Python, with best-effort coverage elsewhere. Fix findings by line in the file you’re editing. Read `not checked` lines yourself before judging them. Clean edits are silent.

Hooks block structured edits that weaken safeguards. They check shell writes only after the command runs. Undo any weakening they report. Coverage includes tracked and Git-visible untracked files. Git-ignored paths are outside shell coverage unless they are already tracked. Writes after the tool completion event, including detached or background descendants, are outside that observation boundary. Shell coverage excludes writes outside the worktree and writes by other tools. `.clean-code.json` exclusions silence source findings but safeguards may still apply.

Clean code reads like prose and shows care. Leave touched code cleaner through obvious, proportionate local fixes that preserve behavior. Remove dead code, redundant logic and filler. Correct misleading names.

## Comments
Keep intent, consequences, hidden constraints and public contracts. Delete narration and repetition. Rewrite unclear comments plainly. Projects may disable style rules on glyphs, capitals, task or phase labels and headers over four lines.

## Names
Reveal intent so readers can skip the body. Use one project term per concept. Nouns for types, verbs for functions, predicates for booleans. Avoid encodings and Manager, Helper or Utils dumps.

## Functions
One job, one abstraction level, callers above callees. Minimize required parameters and group related ones. A boolean selecting between behaviors usually warrants two functions. Data booleans are fine. Separate queries from commands. Avoid hidden effects and temporal coupling. Extract only when the name reads better. A linear 30-line function can beat six fragments.

## Types and errors
Never remove or loosen types. Validate untrusted input once at boundaries with parameterized queries and allowlists. Give errors context. Prefer empty values, results or exceptions when `null` hides meaning. Handle empty, zero, one, last, maximum and malformed input.

## Scope
Preserve unrelated code and behavior. Avoid speculation, single-use abstractions and unrequested files or configuration. Extract duplicated knowledge, not lookalike code. Follow language idioms and project formatting, lint and test conventions. Never reformat untouched lines.

## Verification
Cover new behavior with tests named for it. Assert observable outcomes rather than implementation details. Keep tests fast, independent and repeatable, one concept each. For bugs, demonstrate failure before and success after when feasible. Test critical invariants, transitions and failures. When warranted, prove sensitivity by reproducing the defect or mutating an isolated copy.

Fix errors, warnings and actionable findings you cause at their source. Never suppress diagnostics or weaken tests. After the last relevant edit, run the smallest checks that could disprove your claims. Mark relevant unrun checks `not checked`. Explain the cost of requested shortcuts in one line. Never compromise safeguards.
