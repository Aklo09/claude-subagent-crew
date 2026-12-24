# claude-subagent-crew

A template for [Claude Code](https://claude.com/claude-code) that turns the main session into a lead that plans and verifies, and hands exploration, implementation and review to three subagents. Language-specific rules are kept in one skill per toolchain, so the same crew works across projects, and a shared skill keeps the documentation they write readable.

## What's in it

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Rules for the main session: when to delegate, what each brief must contain, the review loop, and how to verify the result |
| `.claude/agents/codebase-explorer.md` | Read-only agent that traces code and reports with `file:line` references; it keeps a map of the project between sessions |
| `.claude/agents/sonnet-coder.md` | Implements a scoped brief, runs the verification command, and reports `DONE` or `BLOCKED` |
| `.claude/agents/code-reviewer.md` | Reviews the change against the original goal, runs the tests, checks runtime behavior with throwaway probes, and returns `PASS` or `CHANGES REQUESTED` |
| `.claude/skills/rust-conventions/` | Rust writing rules, default verification command and review hazards, with the detailed rules for doc comments in `doc-comments.md` |
| `.claude/skills/swift-conventions/` | The same for Swift |
| `.claude/skills/doc-writing/` | Rules for writing READMEs, guides and other markdown that is easy for a person to read, used by the lead, the coder and the reviewer |
| `.claude/settings.json` | Pre-approves the routine build, test and read-only git commands so the crew does not stop to ask |
| `.claude/hooks/block-commit-push.sh` | Hook script that stops the subagents from running `git commit` or `git push` |
| `.claude/hooks/memory-writes-only.sh` | Hook script that lets the explorer write its project map and nothing else |
| `.claude/scripts/toolchain.sh` | Adds or removes a toolchain conventions skill and updates every file that names it |

## How it works

1. The lead works out what is needed, using `codebase-explorer` for anything that means reading across many files.
2. The lead sends `sonnet-coder` a brief with the goal, target files, constraints, what is out of scope, and the verification command.
3. For multi-file, security-sensitive or core changes, `code-reviewer` checks the result. Blocking issues go back to the same coder, and the fix to the same reviewer, for at most two rounds.
4. The lead reads the actual diff and confirms the verification passed before reporting the task as done.

Small jobs are not delegated: the lead does single-file reads, quick searches and short edits itself. It also writes READMEs and design notes itself, while the coder documents the code it changes.

## Trial run

The template has been run end to end once, in December 2026, on a small Rust library (a parser for duration strings such as `1h30m`) with the subagents on Sonnet.

- **A normal task.** The brief gave the goal, the files and the constraints, and none of the coding rules. The coder still followed the Rust conventions from its preloaded skill: `thiserror`, no `unwrap` or `unsafe`, formatted code, documented errors. The change passed review, and the lead's own re-run of the checks was clean.
- **A review with planted defects.** The reviewer was given a change with nine deliberate defects that still passed `cargo clippy` and `cargo test`: a wrong return value, a wrong signature, an `unwrap`, a lossy cast, an `unsafe` block, a silenced lint, a doc comment that contradicted the code, missing tests, and a new file left out of its brief. It reported all nine. The coder fixed them in one round and the second review passed.

That is a single run of five agent launches, so it shows that nothing is obviously broken, not that the crew is reliable. The default Rust verification command has since been tightened and now rejects `unwrap` and `unsafe` in non-test code before review. Not yet exercised: the Swift skill (its commands have never been run), application crates, the `BLOCKED` path and the two-round limit on fixes. The explorer has since been run, but only on this repository, which has no application code.

## Using it

1. Get the files into your project.
   - **New project:** click **Use this template** on the repository's GitHub page. Your new repository starts with all of these files; replace this README and the license with your own.
   - **Existing project:** copy `CLAUDE.md` and the `.claude/` folder into its root. If the project already has a `CLAUDE.md`, merge the contents.
2. Edit the conventions skills to match your own rules. The ones shipped here are opinionated (for example, no `unwrap` outside tests in Rust).
3. Start a new Claude Code session in the project so the agents and skills are loaded.

The coder and the explorer run on Sonnet. The reviewer runs on Opus, one tier up, so that it does not share the coder's blind spots. To change either, edit the `model:` line in the agent file.

## Permissions

`.claude/settings.json` lets these commands run without a permission prompt, for the lead and the subagents alike:

- `cargo fmt`, `clippy`, `check`, `build`, `test`, `run`, `doc` and `rustdoc`
- `swift format`, `build`, `test` and `run`
- `git status`, `diff`, `log` and `show`

Building and testing run the project's own code and its dependencies' build scripts, so copy this file only into projects you trust. If your project already has a `.claude/settings.json`, merge the `permissions.allow` entries into it. The rules take effect once you have trusted the folder in Claude Code.

Subagents cannot commit or push. Each agent file has a hook that runs `.claude/hooks/block-commit-push.sh`, which blocks a command of theirs that calls `git commit` or `git push` and tells the agent to report back to the lead. The lead session is not affected, so it can still commit when you ask. The script looks for the literal call, so it guards against a lapse, not against a deliberate workaround such as `g=git; $g push`. It needs `bash`, `grep` and `sed`, and the agent files find it through `$CLAUDE_PROJECT_DIR`, so keep it at that path.

The reviewer never changes the project, but it may build small throwaway programs outside it to see what the code does at runtime, and it lists each one in its report. Creating those files uses commands that are not pre-approved (`mkdir`, writing a file), so expect a prompt for them unless your permission mode allows them.

## Token use

A subagent starts with none of the lead's context. Launching the coder costs about 13k tokens before it reads a file, and it then has to learn the code. The template keeps that from being paid twice:

- **Agents are continued within a task.** A fix round goes to the coder that made the change, and the re-review to the reviewer that already read it. Each receives only what is new. In one test, a reviewer's first review took 9 tool calls and 104 seconds; its re-review of the fix, sent to the same reviewer, took 4 tool calls and 27 seconds.
- **Findings travel in the brief.** The lead pastes what the explorer found into the coder's brief, so the coder does not explore again.
- **The explorer keeps a project map.** The line `memory: project` in its agent file gives it the folder `.claude/agent-memory/codebase-explorer/`, and the start of the `MEMORY.md` there is loaded each time it starts. The explorer writes the map itself the first time it runs, and if a run ends without one the lead sends that explorer back to write it. You do not have to ask for it, but the explorer only runs when the lead delegates an exploration. The explorer corrects the map as it works, and the lead corrects it when a task changes the project's layout or build commands. Commit the folder to share the map with your team, or change the line to `memory: local` to keep it out of version control.

The map is not free: the memory instructions add about 4.5k tokens to every explorer launch. Remove the `memory:` line if exploring your project costs less than that. Memory also needs Claude Code's auto memory to be on, and it gives the explorer the `Write` and `Edit` tools; the hook `memory-writes-only.sh` blocks both outside the memory folder.

To lower the fixed cost further, remove the toolchains you do not use, for example with `bash .claude/scripts/toolchain.sh remove swift swift`. Each listed skill is loaded on every run.

## Adding or removing a toolchain

The coder and reviewer contain no language-specific rules. They preload every skill listed in their frontmatter and apply the one that matches the code they are working on. A toolchain is named in four places, so a script keeps them in step:

```
bash .claude/scripts/toolchain.sh list
bash .claude/scripts/toolchain.sh add python pytest ruff "python -m"
bash .claude/scripts/toolchain.sh remove swift swift
```

The first argument is the toolchain; its skill is then named `<toolchain>-conventions`. Any further arguments are the start of commands the crew may run without a permission prompt.

`add` does four things:

- creates `.claude/skills/<toolchain>-conventions/SKILL.md` from a template;
- lists the skill under `skills:` in `sonnet-coder.md` and `code-reviewer.md`;
- adds it to the list in the "Toolchain Conventions" section of `CLAUDE.md`;
- adds a `Bash(<command> *)` rule to `permissions.allow` in `.claude/settings.json` for each command given.

`remove` undoes them and deletes the skill's folder. It withdraws only the pre-approvals you name: `remove swift swift` drops every rule that starts with `swift`, and `remove swift` alone leaves them in place.

After `add`, fill in the template. Until you do, it tells the agents to follow the patterns already in the code. It has five sections:

| Section | What goes in it |
|---|---|
| Writing Code | Rules the coder must follow. The reviewer treats a violation as blocking. |
| Documentation | The rules for doc comments in the language, and whether the `doc-writing` skill applies to them as well. |
| Verification | The default format, lint and test command, used when the brief does not give one. In a command chained with `&&`, each part needs its own pre-approval. |
| Review Hazards | Language-specific mistakes the reviewer should look for. |
| Probes | How the reviewer sets up a throwaway program that calls the code under review. |

Then start a new session and ask either agent which conventions skills it has loaded. A skill that is missing or misnamed is skipped without an error, so this check is worth doing.

Three things to keep in mind:

- The script edits files in place. Commit first, so that `git diff` shows exactly what it changed.
- Every listed skill is loaded on every run, whatever the project's language. Keep each one short and limited to rules that differ from what the model would do anyway. Put longer guidance in a separate file in the skill's folder and say in `SKILL.md` when to read it, as `rust-conventions` does with `doc-comments.md`; it is then loaded only when needed.
- Do not set `disable-model-invocation: true` on a conventions skill. Skills with that flag cannot be preloaded into subagents.

## License

[MIT](LICENSE)
