---
name: session-handover
description: Verify facts to curb hallucination, then produce a short verified handover brief to continue work in a fresh chat or Claude Code session. Use when a session gets long, starts drifting, or on request.
---

# Session Handover & Hallucination Guard

Two jobs: keep the current session from drifting into hallucination, and when it is time to move on, hand the work to a fresh session cleanly — without carrying errors forward.

A skill cannot auto-detect a full context window or auto-open a new session; those are product features. What it does is make the handover reliable and repeatable when you or the user decide to do it.

## When to use
- The context window is getting long, or a "conversation too long" warning is near.
- Signs of drift appear: self-contradiction, repeating the same loop, vaguer or lower-quality answers, confusion about earlier decisions.
- The user is switching to a different major task.
- The user asks for it ("handover", "yangi sessiyaga o'tamiz", "/session-handover").

## Part A — Hallucination guard (apply throughout the session)
1. Verify, don't assert. For any concrete fact — an API/function name, a version, a number, a date, a file's contents, a command's output — confirm it by running code, reading the file, or searching, rather than stating it from memory.
2. Flag uncertainty out loud. When you are not sure, say so plainly ("ishonchim komil emas") instead of guessing confidently. A hedged true answer beats a confident wrong one.
3. Don't invent to fill gaps. If something is unknown or missing, say it is unknown; do not reconstruct plausible-looking detail.
4. Watch for drift signals (the "When to use" list). When two or more appear, propose a handover rather than pushing on.

## Part B — Produce the handover brief
1. Verification sweep. Before writing the brief, re-check every fact you are about to carry forward. Anything you cannot verify, mark `[UNVERIFIED]` — never present it as settled. The brief must not inherit the session's mistakes.
2. Write the brief in the format below. Keep it to one screen. The single most important item is "Next step"; never let it get buried under background.
3. Deliver it per environment (see below).

### Handover brief format
- **Goal** — one line: what we are ultimately trying to do.
- **Decisions locked** — choices already made and settled.
- **Current state** — where things stand right now.
- **Next step** — the one thing to do first in the new session. 1–2 lines.
- **Don't retry** — approaches already rejected, so the new session does not repeat them.
- **Open questions** — unresolved points.
- **Key facts & files** — verified reference values, paths, names. Mark anything unverified.

## Environment specifics
- **Chat (claude.ai / app):** Output the brief as a single paste-ready block (a code block). Cap it at about one page. Tell the user to open a new chat and paste it as the first message, and to skim it once for correctness before continuing.
- **Claude Code:** Write the brief to a file in the project — `HANDOVER.md` in the repo root, or append a timestamped section to it. The next session reads that file to resume. Keep it at the top level, not buried in a subfolder; if the project uses `.claude/`, `.claude/HANDOVER.md` is also fine. Tell the user the path.

## Rules
- Verify before carrying forward; never move an unverified claim into the new session as fact.
- Short beats complete. A long brief defeats the purpose by refilling the new context.
- Write the brief and all user-facing text in the language the user is using (Uzbek when they write Uzbek).
- The brief is a starting point, not a transcript — include what the next session needs to act, not everything that was said.
