# Scoville Code

All the tests pass. The checkout still charges the wrong amount when you
combine a coupon with free shipping. Both statements can be true.

Scoville Code helps an agent find the cause, fix it in the right place and
check the case that failed. It also helps you review someone else's patch.

Scoville measures chili heat. Code aims for sharper reasoning before a small
fix acquires its own framework.

## How it works

- The agent starts with your project rules and the code that already does
  related work. Before adding a function, it checks whether you have one
  that does the job.
- It chooses the simplest solution that meets your requirements. A safeguard,
  an abstraction or an extra test needs a reason in this project. A local
  script and a payment service rarely need the same precautions.
- For a bug, the agent confirms the problem before fixing it and runs a test
  that covers the fix. If a failure could charge the wrong amount, grant
  access, lose data or compromise security, the agent must first see that
  test fail.
- If the host can start another agent, a fresh reviewer reads each change
  in behavior without seeing the author's reasoning.
- The agent names the test it ran, reports what it observed and tells you
  what it couldn't verify.

When you ask for a review, the agent applies the same checks to the patch.
For each finding, it shows you where the problem is, why it matters and
what to change.

## What it costs

Reading the relevant code and checking behavior takes tokens and time. The
independent reading of a change adds one agent run.

## How to use

```text
Use Scoville Code to analyze this codebase for correctness, ownership and missing validation. Report prioritized findings.
```

```text
Use Scoville Code to fix the failing checkout total when a coupon and free shipping combine. Find the cause, change the responsible code and verify the corrected case.
```

```text
Use Scoville Code to add CSV export to the orders page. Follow the existing structure and verify the exported fields and values against a representative local test order.
```

## Install

Works in Codex and Claude Code. It needs a shell for the project's checks and
Python 3.11+ for its bundled helper.

Use `gpt-6.2-sol` or Claude Opus 5.5 at medium reasoning effort or higher. Below
that, steps get skipped more often.

Ask your agent host:

```text
Install this Skill for all my projects from this exact package directory:
https://github.com/benjaminstelzer/scoville-code/tree/main/scoville-code
Preserve personal settings and unrelated Skills. Report the installed location
and whether the host discovers the Skill.
```

The host needs write access to its Skills directory. The
[Codex](https://learn.chatgpt.com/docs/build-skills) and
[Claude Code](https://code.claude.com/docs/en/skills) Skills guides say where
that is. This Skill works on its own. The other Scoville Skills are in the
[Scoville Suite](https://github.com/benjaminstelzer/scoville-suite).

## Configuration

In a brand-new project, Code falls back on its bundled [project conventions](scoville-code/references/project-conventions.md)
for anything your instructions leave open. Existing projects keep their
organization. You can edit these conventions, but the next update may
overwrite them. To keep your own:

1. Create a Markdown file outside the Skill installation.
2. Reference it from your global or project
`AGENTS.md` (Codex) or `CLAUDE.md` (Claude Code), for example:

```markdown
### Greenfield project conventions

For the initial organization of a wholly new project, first follow this
project's explicit requirements, then read `docs/project-conventions.md`
for my additional folder and filename conventions. Use Scoville Code's
defaults only for choices neither source settles. Do not apply this
fallback to additions or refactors in an existing project.
```

Relative paths resolve from the file that references them. The agent reads
the referenced file and tells you if it can't find it.

## Background

With early versions of Code, a small fix could take an impressive amount
of work. The agent would add safeguards, run similar checks several times
and document the lot. It could still miss the case that failed.

I tested Code on 18 changes from real projects. Each contained a bug that
was fixed later. Claude Opus 5.5 found 15 of the 18 with Code and 11 without
it. `gpt-6.2-sol` found 11 to 12 with Code and 10 without it.

Read the [instructions the agent follows](https://github.com/benjaminstelzer/scoville-code/blob/main/scoville-code/SKILL.md).
The [development notes](https://github.com/benjaminstelzer/scoville-suite/blob/main/members/scoville-code/development/README.md)
have the test tables and the sources.

## License

MIT. See [LICENSE](LICENSE).
