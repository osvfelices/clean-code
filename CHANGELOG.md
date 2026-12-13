# Changelog

## 3.1.0

No new checker rules. This release makes the existing checks more precise, more portable and more
honest about what they could not see, and strengthens how their behavior is verified.

### Checks
- The lint-rule guard no longer blocks any `"key": 0` or `"key": "off"` in any file. It now compares
  literal rule severities in `.eslintrc` files, `eslint.config.*` and `package.json`'s
  `eslintConfig`, without executing them and ignoring rule options.
- A shell command that turns a lint rule off in one of those files is now caught by the same guard.
- On early Python 3.9 builds, including the macOS system Python 3.9.6, f-string fields are located
  per token, so a repeated field is read where it really is.
- Malformed edit hunks covered by the regression tests are reported as not checked without
  crashing.
- When two shell commands may overlap in one worktree, the message now says another command "may
  have changed" it, because a denied command looks the same to the hook as a running one. The
  command is still reported as not checked.

### Installer
- Existing settings must be regular UTF-8 files. Links, directories and undecodable files are
  rejected without being replaced.

### Skill
- The shared skill is 638 tokens (o200k_base), down from 684, with an explicit verification section.
  This is instruction size only; lower total token use per task has not been shown.
- The description now leads with the tasks it covers. Across 45 Codex sessions testing three skill
  descriptions, each description was evaluated on 12 coding tasks and three non-coding controls.
  The final description loaded the skill in 11 of 12 coding tasks, compared with 6 of 12 for each
  alternative. No non-coding control loaded it. The sample is small, and implicit activation
  remains the model's decision.

### Verification
- 181 tests, up from 164, passing on Python 3.9.6, 3.9.22 and 3.14.6, each with and without the
  pinned grammars.
- The benchmark gate now fails when a labeled edit errors or comes out as the wrong kind of result,
  not only when its rules differ. The original labeled benchmark results were preserved. Four
  previously unchecked Apple Python 3.9.6 replay edits became checked and silent in each parser
  configuration. Other replay outcomes remained unchanged.
- Checked in authenticated Claude Code 2.1.319 and Codex 0.177.1 sessions.

### Documentation
- The README opens with what the project does, how the hooks and the skill divide the work, and
  how it differs from prompt-only skills and linters. Limitations, configuration and observation
  boundaries are unchanged.
