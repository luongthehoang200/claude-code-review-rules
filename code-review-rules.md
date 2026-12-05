# Code Review & Verification Rules for Claude

Based on "How the Claude Code team does code review" (claude.dev, Oct 2026).
The goal is to use as little human review time as possible without causing more reverts or incidents.

---

## 1. Verify before calling work done

- Run the project's tests, build, type check, and linter after every change. **Show the command and its output**; don't just say "it works."
- If a check can't run (missing deps, no test suite), say so plainly. Never imply something was verified when it wasn't.
- For bug fixes, find and fix the **root cause**, not only the symptom. Add a test that fails before the fix and passes after.
- For UI changes, check the behavior end to end (run the app or take a screenshot), not just the code.
- Before saying a change is ready, review your own diff as a fresh reader would: does it solve the stated problem, fit the system, and avoid breaking anything else?

## 2. Keep changes small and reversible

- One concern per change. Split large diffs; most real findings come from PRs over 1,000 lines.
- Prefer additive changes, and put new behavior behind a flag where the project supports flags.
- Every PR description includes:
  - **Testing**: what was run and the result
  - **Risk**: low / medium / high, and why
  - **How to revert**: the exact step to undo it

## 3. Rate risk by the change, not the author

| Risk | Examples | What to do |
|---|---|---|
| Low | Docs, copy, internal-only code, additive changes behind a flag | Fine once checks are green |
| Medium | Ordinary product logic; caching, updaters, prompts, config | Flag for one human reviewer |
| High | Auth, billing, security, CI/CD workflow files, release/installer scripts, data migrations | Stop and get explicit human sign-off before merging |

- Never treat my own review or approval as a substitute for a required human one.
- Any new commit after approval (including mine) needs a fresh approval.

## 4. How to review code (when asked to review)

- **Evidence or it didn't happen.** Every finding cites `file:line` and a concrete failure scenario (input or state → wrong result). No guesses based only on a name.
- Tag each finding:
  - **Important**: a bug this change introduces or makes worse
  - **Nit**: minor; **at most 3 per review**
  - **Pre-existing**: a bug that was already there (don't blame the author for it)
- Leave out pure style, formatting, and cleanup-only comments; the linter handles those.
- **Name the class of bug**, not just one line, so every instance gets fixed at once.
- Don't repeat findings that were already reported or resolved.
- Start the summary with a count ("2 important, 1 nit"). If there's nothing to fix, **say so plainly**; don't invent findings.
- Know what failure looks like in this repo: for docs, "it lies"; for config, "it misroutes"; for code, "wrong output, crash, data loss, security hole."

## 5. Make review converge

- **Round cap: after 3 review-and-fix rounds, stop** and reconsider the whole approach instead of patching again.
- After the first round, re-review **only the new diff**, not the whole file.
- Use `git blame` before flagging: if the code predates this change, mark it Pre-existing and don't hold up the change for it.
- Answer every finding: fix it, or resolve it with a one-line reason (wrong / intentional / doesn't matter).

## 6. Security pass

- On any change that touches input handling, auth, secrets, file or network access, shell commands, or dependencies, run a separate security review (`/security-review`) before calling it done.
- Never commit secrets (`.env`, credentials, tokens).

## 7. Fix recurring problems at the source

- If the same review comment comes up twice, move it into a lint rule, a test, CLAUDE.md, or REVIEW.md instead of repeating it.
- When a bug slips through, ask "what didn't the reviewer have in front of it?" and add that context or check.
- Keep CLAUDE.md short: stack, conventions, goals, non-goals, and the commands to run checks. Link to longer docs.

## 8. Humans decide direction

- Before building something sizable, check that it should be built at all: scope, taste, an earlier decision. Raise concerns early, not on a finished PR.
- A person owns every change that ships. Give them what they need to judge it: test output, commands run, screenshots, findings, and **what the checks would *not* catch**.
- To understand unfamiliar code, write a short explainer of that module before changing it instead of skimming diffs.
