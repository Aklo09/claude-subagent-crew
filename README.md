# claude-subagent-crew

A template for [Claude Code](https://claude.com/claude-code) that turns the main session into a lead that plans and verifies, and hands exploration, implementation and review to three subagents. Language-specific rules are kept in one skill per toolchain, so the same crew works across projects, and a shared skill keeps the documentation they write readable.

## What's in it

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Rules for the main session: when to delegate, what each brief must contain, the review loop, and how to verify the result |
| `.claude/agents/codebase-explorer.md` | Read-only agent that traces code and reports with `file:line` references |
| `.claude/agents/sonnet-coder.md` | Implements a scoped brief, runs the verification command, and reports `DONE` or `BLOCKED` |
| `.claude/agents/code-reviewer.md` | Reviews the change against the original goal, runs the tests, and returns `PASS` or `CHANGES REQUESTED` |
| `.claude/skills/rust-conventions/` | Rust writing rules, default verification command and review hazards |
| `.claude/skills/swift-conventions/` | The same for Swift |
| `.claude/skills/doc-writing/` | Rules for writing documentation that is easy for a person to read, used by the lead, the coder and the reviewer |

## How it works

1. The lead works out what is needed, using `codebase-explorer` for anything that means reading across many files.
2. The lead sends `sonnet-coder` a brief with the goal, target files, constraints, what is out of scope, and the verification command.
3. For multi-file, security-sensitive or core changes, `code-reviewer` checks the result. Blocking issues go back to the coder, for at most two rounds.
4. The lead reads the actual diff and confirms the verification passed before reporting the task as done.

Small jobs are not delegated: the lead does single-file reads, quick searches and short edits itself. It also writes READMEs and design notes itself, while the coder documents the code it changes.

## Using it

1. Copy `CLAUDE.md` and the `.claude/` folder into the root of your project. If the project already has a `CLAUDE.md`, merge the contents.
2. Edit the conventions skills to match your own rules. The ones shipped here are opinionated (for example, no `unwrap` outside tests in Rust).
3. Start a new Claude Code session in the project so the agents and skills are loaded.

The subagents run on Sonnet. To change that, edit the `model:` line in each agent file.

## Adding a toolchain

The coder and reviewer contain no language-specific rules. They preload every skill listed in their frontmatter and apply the one that matches the code they are working on.

1. Create `.claude/skills/<toolchain>-conventions/SKILL.md` with these four sections:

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
   ```

2. Add the skill's name under `skills:` in both `.claude/agents/sonnet-coder.md` and `.claude/agents/code-reviewer.md`.
3. Add it to the list in the "Toolchain Conventions" section of `CLAUDE.md`.
4. Start a new session, then ask either agent which conventions skills it has loaded. A skill that is missing or misnamed is skipped without an error, so this check is worth doing.

Two things to keep in mind:

- Every listed skill is loaded on every run, whatever the project's language. Keep each one short and limited to rules that differ from what the model would do anyway.
- Do not set `disable-model-invocation: true` on a conventions skill. Skills with that flag cannot be preloaded into subagents.

## License

[MIT](LICENSE)
