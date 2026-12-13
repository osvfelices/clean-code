<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/executor-light.png">
  <img src="assets/executor.png" alt="" width="180">
</picture></p>

<h1 align="center">clean-code</h1>

<p align="center"><strong>Better code. Less noise. Zero overengineering.</strong></p>

<p align="center">Lightweight engineering guardrails for Claude Code and Codex.<br>
Deterministic hooks check only the lines an agent writes, and say so when they cannot tell.<br>
A short skill carries the engineering judgment no hook can check.</p>

```bash
npx github:osvfelices/clean-code install
```

<p align="center">181 tests on six Python configurations · 43 labeled and 48 replayed edits ·
verified in Claude Code and Codex · no model calls, no background processes</p>

> Clean code reads like prose. It feels written by someone who cares.
> Always try to leave code cleaner than you found it.

---

## Why

An agent writes code faster than anyone reviews it, and it leaves things behind a person rarely
would: a comment narrating the edit it just made, a `console.log` from the attempt that failed, an
`as any` that silenced the type error instead of answering it, a suppression above the line it was
meant to fix. None of it breaks a build, so nothing catches it. Each piece is too small to schedule.
It is paid for on every later read.

The cheap moment to remove it is the moment it is written, by the agent that wrote it, while the
edit is still in front of it. That is where this runs.

## After an edit

The hooks check the lines an agent's edits wrote, and the source changes a shell command left in a
Git worktree by the time its tool reported completion. They leave the code that was already there
alone. One of three things happens, and the agent can tell them apart.

Say an agent writes this:

```ts
// Updated the price calculation to use the new multiplier
export const price = (qty: number) => {
  console.log("qty", qty);
  return (qty as any) * 3;
};
```

**A finding.** A short report, by line, of what this edit introduced:

```
Clean up these in the file you are editing (line numbers), keep all types:
price.ts
  debug output: L3
  comment narrates or restates code: delete: L1
  any / loose type: write the real type: L4
```

**Nothing to fix.** No output at all. A clean edit costs no context.

**Cannot tell.** The hook says it did not check, instead of implying it did:

```
clean-code: card.tsx not checked, JSX needs tree-sitter to be read reliably
```

That last one is the point. A checker that falls silent when it is unsure trains everyone to read
silence as approval.

Before an edit lands, a second hook blocks the moves that hide a problem rather than solve it:
removing a type annotation, turning off strict mode or a lint rule, bypassing a commit hook,
deleting a test, editing the checker's own files.

```
Blocked: this edit disables TypeScript strict mode in tsconfig.json. Keep every safeguard and type; if one is wrong, ask the user.
```

Prose is exempt, so documentation can quote a setting it does not change. A shell command cannot be
judged before it runs, so for shell the same safeguards are checked afterwards, and the agent is
told to undo what it weakened.

The ESLint guard compares literal rule severities in `.eslintrc` files, `eslint.config.*` and
`package.json`'s `eslintConfig`. It checks scalar severities and the first array item, leaving
options alone. It reads JSON, common YAML mappings and literal JS/TS objects without executing
configuration. Computed values, YAML aliases and ambiguous edits are outside this check.
Repeated rules are compared in order, so review reordered overrides manually.

## Hooks and the skill

**The hooks are deterministic.** The same edit gets the same answer, with no model call. They
find residue by line and block the moves that weaken a safeguard. They cannot judge whether a
name misleads or a function does two jobs.

**The skill is judgment.** `skills/clean-code/SKILL.md` is 638 tokens of senior engineering
practice: names that reveal intent, one job per function, errors that carry context, validation at
the boundary, nothing speculative, tests named after the behavior, and the function you touch left
cleaner than you found it. Both hosts let the model decide whether to load it; to be sure, name it:
`/clean-code` in Claude Code or `$clean-code` in Codex.

Each covers what the other cannot. A hook cannot read intent, and a skill cannot prove it was
followed.

## How it differs

**From a prompt-only skill.** Instructions are advice the model may skip, or never load. The hooks
run when the host dispatches supported tool events, whatever the model remembered, and they report
what they could not check.

**From a general-purpose linter.** A linter reads whole files and reports what was already wrong
with them. clean-code holds only the new lines to account, looks for what agents leave behind
rather than general style, and blocks an agent from switching the checks off. Keep your linter;
this runs beside it.

## Why it is lightweight

- No model call in any hook, no daemon, no automatic agent. The checker is the Python standard
  library; the tree-sitter grammars for TSX and JSX are optional and pinned in a private
  environment, so a hook never downloads anything.
- A clean edit prints nothing. Of 48 real edits replayed from this repository, 96 to 98% were
  silent, and the agent read 2.4 to 6.0 bytes per edit on average.
- The shared skill is 638 tokens (o200k_base), 6.7% fewer than the 684 in 3.0.0. That measures
  instructions only. Lower total token use per task has not been shown, and loading the skill adds
  its text to the context.

## What it checks

```
residue        debug-output  todo-marker  commented-code
comments       narration-comment  banner-comment  closing-brace-comment  redundant-docstring
               comment-typography  comment-shouting  phase-label  header-essay  comment-density
safety         suppressed-check  weak-type  non-null-assertion  swallowed-error
               skipped-test  hardcoded-secret
structure      too-many-arguments  flag-argument        (with tree-sitter)
boundaries     client-bundles-server-code
```

`clean-code rules` lists where each applies; `clean-code explain <rule>` says what it means. The
comment rules encode a house style; switch any of them off per project.

Code rules read code. A string, a template's text, a regex body and JSX text are data, so
`"console.log('example')"` is not a debug call and `SQL = """..."""` is not a docstring, while
`${console.log(x)}` and `{console.log(x)}` in JSX are code and are found.

The structure rules make narrow claims, because a syntax tree shows the shape of a signature, not
the design behind it. `too-many-arguments` counts what every caller must pass, and leaves alone a
signature someone else chose: an inline callback, a JSX prop, an `override`. `flag-argument` fires
only where a boolean decides a branch, and asks you to check for two behaviors rather than telling
you to split.

### The boundary rule

One rule reads past its file. A `"use client"` module that gains a runtime import path to code
that cannot run in a browser fails the Next.js build after types, tests and lint have all passed.
This rule catches that at the edit.

It follows static, side-effect, re-export, `import()` and `require()` edges to any depth, through
relative paths and the `paths` and `baseUrl` of the nearest `tsconfig.json` or `jsconfig.json`.
`import type` is erased and is not an edge; a `"use server"` module ends a path, because a client
reaches it by RPC. Server-only means a Node builtin Next.js does not replace in a client build
(`fs`, `net`, `child_process`; not `path`, `crypto` or `http`, which it does), `server-only`,
`next/headers`, or a short list of packages with no browser build unless their `package.json`
names one. The finding lands on the import that opens the path. An import it cannot resolve, or a
graph past 2,000 modules, is reported as not checked.

It is deliberately narrow: one boundary, stated precisely, not a general architecture checker.

## Evidence

`core/tests/bench.py` reproduces the counts and output bytes here from fixed inputs in
`core/tests/bench_cases.json`, under equivalent configurations. The hook times are historical
measurements, not guaranteed or exactly reproducible timings.

| | without tree-sitter | with it |
| --- | --- | --- |
| 43 labeled edits: defects found / missed / invented | 22 / 0 / 0 | 25 / 0 / 0 |
| clean edits reported clean | 16 | 17 |
| not checked, each one expected | 5 | 1 |
| 48 real edits replayed from this repository: silent | 47 (98%) | 46 (96%) |
| bytes the agent reads, total and per edit | 113, 2.4 | 287, 6.0 |
| hook time per edit, median | 50 to 65 ms | 55 to 80 ms |

Read these for what they are. The labeled edits were written to exercise each rule, so 0 missed
and 0 invented says the rules do what they claim on those cases, not that they catch everything.
The replayed edits are mostly Python, so their silence says little about a React codebase, where
the comment rules speak up far more often. Times depend on the machine. None of this is a formal
verification of an application, a promise of zero false positives on other code, or a guarantee
that the skill is loaded.

The suite has 181 tests and passes on six Python configurations: 3.9.6 (the macOS system
Python), 3.9.22 and 3.14.6, each with and without the pinned grammars. Install, edit, shell and
skill behavior were also checked in authenticated sessions of Claude Code 2.1.319 and Codex
0.177.1, with existing hooks and user settings left in place.

The comment reader was checked against tree-sitter on every JS-family file both accept in VS
Code's `src` at `dd35b1a` (9,416 files) with no mismatch, and Python comments against tree-sitter
on the CPython standard library.

## Languages

| | with tree-sitter | without it |
| --- | --- | --- |
| `.ts` | parsed; scanned where the grammar rejects valid code | scanned |
| `.tsx` `.jsx` | parsed; not checked where rejected | not checked |
| `.js` `.mjs` `.cjs` | parsed; scanned where rejected and JSX is impossible | scanned until a `<` could open JSX, then not checked |
| `.py` | the running Python's own parser; newer syntax than it knows is not checked | same |

React and Next.js are covered through TSX, JSX and the boundary rule. Go, Rust, PHP, Java, Kotlin,
Swift, C#, Scala, Ruby and shell are read by the same lexical scanner on a best-effort basis;
nothing here verifies how it reads them.

## Install

```bash
npx github:osvfelices/clean-code install              # every agent found
npx github:osvfelices/clean-code install --claude     # or --codex
npx github:osvfelices/clean-code install --no-parser  # skip tree-sitter
npx github:osvfelices/clean-code uninstall
```

The installer builds a private Python environment in `~/.clean-code/venv` with pinned tree-sitter
grammars, so a hook never downloads anything, and it ends with one line saying whether React, TSX
and JSX checking is on. With `--no-parser`, or without network access, it is off, and every `.tsx`
and `.jsx` edit is reported as not checked, even if the Python running the hook has a parser of
its own.

The installer merges settings. Existing settings must be regular UTF-8 files. It rejects links
and directories without replacing them. Settings are validated before installation. The
new files are staged beside the old ones and swapped in by rename, and any failure swaps the old
ones back. Earlier clean-code hooks are recognized by the command they run and removed; anything
else, including a hook that merely mentions the checker, stays. Installing twice leaves one hook.

| | Claude Code | Codex |
| --- | --- | --- |
| hooks | `~/.claude/settings.json` | `~/.codex/hooks.json` |
| skill | `~/.claude/skills/clean-code` | `~/.agents/skills/clean-code` |
| sweep | `/clean [path]` | `$clean-sweep` |
| design options | `/options <task>` | `$clean-options` |
| review | agent `clean-reviewer` | not available |

Codex asks you to review and trust new hooks once: run `/hooks` in it after installing.

Hooks run automatically when the host dispatches supported tool events, provided they are
installed, enabled and trusted where required. Both hosts let the model decide whether to load
the skill implicitly. To load it explicitly, use `/clean-code` in Claude Code or `$clean-code`
in Codex.

Requires Python 3.9 or newer, and Node 18 or newer for `npx` only.

### As a Claude Code plugin

```bash
claude plugin install clean-code --marketplace osvfelices/clean-code   # Claude Code 2.1.292 or newer
```

The plugin runs the same checker from its own folder with `python3` and registers the same hooks,
the `/clean-code:clean-code` skill, the `clean-code:clean-reviewer` agent and the
`/clean-code:clean-config` and `/clean-code:options` commands. It has no tree-sitter environment, so
`.tsx` and `.jsx` edits are reported as not checked unless that `python3` has a parser of its own,
and `/clean` comes with the installer only. Use the plugin or the installer for Claude Code, not
both: with both, every hook runs twice. Remove it with
`claude plugin uninstall clean-code@osvfelices-clean-code`.

## Configuration

`.clean-code.json` at the project root, the directory the agent names or the top of the git
repository. One file per project, no inheritance.

```json
{
  "ignore": ["**/legacy/**"],
  "allowConsole": ["**/scripts/**", "**/bin/**", "**/cli/**"],
  "allowTodo": false,
  "disableRules": [],
  "maxCommentRatio": 0.25,
  "maxArguments": 5
}
```

An unknown key, an unknown rule, a value of the wrong type or range, or JSON that does not parse
stops the check, and the agent is told why. A misconfigured checker does not quietly fall back to
defaults.

## Design decisions

**Only the edit is accountable.** Editing one line of a legacy module used to report everything
already wrong with it; on one real working tree, 167 of 169 findings were inherited. The lines come
from the edit's own coordinates, Claude Code's `structuredPatch` or each Codex hunk located by its
context, never from matching text. Identical text elsewhere is not the edit, and a deletion
introduces nothing. When the lines cannot be established, the file is not checked; it is never
billed whole.

**Shell commands are compared, not parsed.** No reading of a command says what `sed -i`, a Python
script or a formatter will write. Before a shell command runs, the hook records the Git worktree:
Git already holds every clean tracked file, so only dirty and untracked files are copied. Afterwards
it compares, and each changed file's added lines go through the same rules as an edit. Work that was
already dirty, staged or untracked is never charged to the command. A rename is only ever proven, by
the file keeping its inode and birth time or by identical content. An unproven move is reported as
not checked.

The hook observes the worktree at two moments, the tool's pre hook and its completion hook, and does
not know when every process the command started has finished. Writes that occur after the tool completion event, including detached or background descendants, are outside that observation boundary. Tracked and Git-visible untracked files are covered; Git-ignored paths are outside shell coverage unless they are already tracked, and `.clean-code.json` exclusions stay unchecked as before.

**Read-only.** The hook reports and never writes to the file it checks. An automatic fixer that
cannot tell a comment from a string corrupts code, and no amount of convenience is worth that.

**Precision is earned on other people's code.** A rule that fires heavily on VS Code or the Python
standard library is wrong, not them. That test removed a function-length rule (9% of real React
components), turned an acronym allowlist into a closed set of emphasis words, and taught the
test-skip rule that a conditional skip is a platform guard.

## Limitations

- TSX and JSX need the installer's tree-sitter environment; without it they are not checked.
- Checked writers: Claude Code Edit, Write, Bash and PowerShell (failed runs included), Codex
  `apply_patch` and shell. MCP and other tools' writes are not seen.
- A shell command is not checked, and the hook says so, outside a Git worktree, when another shell
  command changes the same worktree at the same time, when its tool runs it in the background, when
  its completion hook arrives after its lease (its timeout plus five minutes; 35 minutes on Codex),
  and for changed files over 2 MB, links out of the worktree, nested repositories, submodules and
  renames that cannot be proven. Writes outside the worktree, to untracked Git-ignored paths, or after the
  completion hook, by a detached process or anything else, are not seen.
- The boundary rule follows webpack's Node substitutions for client builds; Turbopack's are not
  verified. Package `imports` fields and package-based `extends` in tsconfig are not resolved, so
  those edges are reported as not checked. An import used only as a type but written without
  `type` counts as a runtime edge. Finding the clients above an edited server module can take a
  few seconds on a large app.
- The installer is POSIX only and needs network access for the grammars.

## Development

```bash
python3 core/tests/test_clean_check.py   # the suite, a plain script; unittest discovery finds nothing
python3 core/tests/bench.py --gate       # fails when a labeled edit comes out other than expected
python3 core/clean_check.py files core/clean_code/*.py   # the checker on its own source
```

CI runs all three on Python 3.9 and 3.14, with and without the pinned grammars. `BASELINE.md`
keeps the measurements and the corpora they come from.

```
core/clean_code/
  source.py      what is a comment, what is data, and which reader owns each language
  hooks.py       which lines an edit introduced; what to block before it
  rules.py       the rules and their registry
  ast_rules.py   the rules that need a syntax tree
  boundary.py    the client/server boundary
  config.py      .clean-code.json and where the project starts
  install.py     staged, all-or-nothing install and uninstall
  cli.py         entry point
```
