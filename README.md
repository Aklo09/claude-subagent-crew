# claude-subagent-crew

A template for [Claude Code](https://claude.com/claude-code) that turns the main session into a lead that plans and verifies, and hands exploration, implementation and review to three subagents. Language-specific rules are kept in one skill per toolchain, so the same crew works across projects, and a shared skill keeps the documentation they write readable.

## What's in it

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Rules for the main session: when to delegate, what each brief must contain, the review loop, and how to verify the result |
| `.claude/agents/codebase-explorer.md` | Read-only agent that traces code and reports with `file:line` references |
| `.claude/agents/sonnet-coder.md` | Implements a scoped brief, runs the verification command, and reports `DONE` or `BLOCKED` |
| `.claude/agents/code-reviewer.md` | Reviews the change against the original goal, runs the tests, checks runtime behavior with throwaway probes, and returns `PASS` or `CHANGES REQUESTED` |
| `.claude/skills/rust-conventions/` | Rust writing rules, default verification command and review hazards |
| `.claude/skills/swift-conventions/` | The same for Swift |
| `.claude/skills/doc-writing/` | Rules for writing documentation that is easy for a person to read, used by the lead, the coder and the reviewer |
| `.claude/settings.json` | Pre-approves the routine build, test and read-only git commands so the crew does not stop to ask |
| `.claude/hooks/block-commit-push.sh` | Hook script that stops the subagents from running `git commit` or `git push` |

## How it works

1. The lead works out what is needed, using `codebase-explorer` for anything that means reading across many files.
2. The lead sends `sonnet-coder` a brief with the goal, target files, constraints, what is out of scope, and the verification command.
3. For multi-file, security-sensitive or core changes, `code-reviewer` checks the result. Blocking issues go back to the coder, for at most two rounds.
4. The lead reads the actual diff and confirms the verification passed before reporting the task as done.

Small jobs are not delegated: the lead does single-file reads, quick searches and short edits itself. It also writes READMEs and design notes itself, while the coder documents the code it changes.

## Trial run

The template has been run end to end once, in December 2026, on a small Rust library (a parser for duration strings such as `1h30m`) with the subagents on Sonnet.

- **A normal task.** The brief gave the goal, the files and the constraints, and none of the coding rules. The coder still followed the Rust conventions from its preloaded skill: `thiserror`, no `unwrap` or `unsafe`, formatted code, documented errors. The change passed review, and the lead's own re-run of the checks was clean.
- **A review with planted defects.** The reviewer was given a change with nine deliberate defects that still passed `cargo clippy` and `cargo test`: a wrong return value, a wrong signature, an `unwrap`, a lossy cast, an `unsafe` block, a silenced lint, a doc comment that contradicted the code, missing tests, and a new file left out of its brief. It reported all nine. The coder fixed them in one round and the second review passed.

That is a single run of five agent launches, so it shows that nothing is obviously broken, not that the crew is reliable. The default Rust verification command has since been tightened and now rejects `unwrap` and `unsafe` in non-test code before review. Not yet exercised: the Swift skill (its commands have never been run), application crates, the `BLOCKED` path, the two-round limit on fixes, and `codebase-explorer`.

## Using it

1. Copy `CLAUDE.md` and the `.claude/` folder into the root of your project. If the project already has a `CLAUDE.md`, merge the contents.
2. Edit the conventions skills to match your own rules. The ones shipped here are opinionated (for example, no `unwrap` outside tests in Rust).
3. Start a new Claude Code session in the project so the agents and skills are loaded.

The coder and the explorer run on Sonnet. The reviewer runs on Opus, one tier up, so that it does not share the coder's blind spots. To change either, edit the `model:` line in the agent file.

## Permissions

`.claude/settings.json` lets these commands run without a permission prompt, for the lead and the subagents alike:

- `cargo fmt`, `clippy`, `check`, `build`, `test`, `run` and `doc`
- `swift format`, `build`, `test` and `run`
- `git status`, `diff`, `log` and `show`

Building and testing run the project's own code and its dependencies' build scripts, so copy this file only into projects you trust. If your project already has a `.claude/settings.json`, merge the `permissions.allow` entries into it. The rules take effect once you have trusted the folder in Claude Code.

Subagents cannot commit or push. Each agent file has a hook that runs `.claude/hooks/block-commit-push.sh`, which blocks a command of theirs that calls `git commit` or `git push` and tells the agent to report back to the lead. The lead session is not affected, so it can still commit when you ask. The script looks for the literal call, so it guards against a lapse, not against a deliberate workaround such as `g=git; $g push`. It needs `bash`, `grep` and `sed`, and the agent files find it through `$CLAUDE_PROJECT_DIR`, so keep it at that path.

The reviewer never changes the project, but it may build small throwaway programs outside it to see what the code does at runtime, and it lists each one in its report. Creating those files uses commands that are not pre-approved (`mkdir`, writing a file), so expect a prompt for them unless your permission mode allows them.

## Adding a toolchain

The coder and reviewer contain no language-specific rules. They preload every skill listed in their frontmatter and apply the one that matches the code they are working on.

1. Create `.claude/skills/<toolchain>-conventions/SKILL.md` with these five sections:

   ```markdown
   ---
   name: python-conventions
   description: Python conventions, default verification command and review hazards for this workflow. Use when writing, changing or reviewing Python code.
   ---

   # Python Conventions

   ## Writing Code
   Rules the coder must follow. The reviewer treats a violation as blocking.

   ## Documentation
   The doc comment format for the language. Readability rules are in the `doc-writing` skill.

   ## Verification
   The default lint and test command, used when the brief does not give one.

   ## Review Hazards
   Language-specific mistakes the reviewer should look for.

   ## Probes
   How the reviewer sets up a throwaway program that calls the code under review.
   ```

2. Add the skill's name under `skills:` in both `.claude/agents/sonnet-coder.md` and `.claude/agents/code-reviewer.md`.
3. Add it to the list in the "Toolchain Conventions" section of `CLAUDE.md`.
4. Add the toolchain's format, lint, build and test commands to `permissions.allow` in `.claude/settings.json`, for example `"Bash(pytest *)"`. In a command chained with `&&`, each part needs its own rule.
5. Start a new session, then ask either agent which conventions skills it has loaded. A skill that is missing or misnamed is skipped without an error, so this check is worth doing.

Two things to keep in mind:

- Every listed skill is loaded on every run, whatever the project's language. Keep each one short and limited to rules that differ from what the model would do anyway.
- Do not set `disable-model-invocation: true` on a conventions skill. Skills with that flag cannot be preloaded into subagents.

## License

[MIT](LICENSE)
