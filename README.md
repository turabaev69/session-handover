# session-handover

A [Claude](https://claude.ai) skill that does two things when a session gets long or starts to drift:

1. **Guards against hallucination** — pushes the assistant to verify facts instead of asserting them from memory, and to flag uncertainty out loud.
2. **Hands the work over cleanly** — produces a short, *verified* handover brief you can paste into a fresh chat, or that Claude Code writes to `HANDOVER.md`, so the next session continues without inheriting the old one's mistakes.

Works in both **claude.ai / the Claude app** and **Claude Code**.

---

## Why

Long AI sessions degrade. As the context window fills, models start to contradict themselves, loop, and hallucinate. The usual fix — "summarize this chat and paste it into a new one" — works, but a plain summary **carries every uncorrected error forward**. This skill makes the summary a *verified* one, and gives it a tight, action-first structure so the new session knows what to do next instead of drowning in background.

> A skill can't auto-detect a full context window or auto-open a new session — those are product features. What it *can* do is make the handover reliable and repeatable whenever you trigger it.

---

## The handover brief

When invoked, the skill produces a brief in this shape (kept to about one screen):

- **Goal** — one line: what we're ultimately trying to do
- **Decisions locked** — choices already settled
- **Current state** — where things stand now
- **Next step** — the one thing to do first (1–2 lines)
- **Don't retry** — approaches already rejected
- **Open questions** — unresolved points
- **Key facts & files** — verified references; anything unverified is marked `[UNVERIFIED]`

---

## Install

### Claude Code
Drop the skill folder into your skills directory:

```bash
# user-level (available in every project)
git clone https://github.com/turabaev69/session-handover.git ~/.claude/skills/session-handover

# or project-level (just this repo)
git clone https://github.com/turabaev69/session-handover.git .claude/skills/session-handover
```

Claude Code picks up `SKILL.md` automatically. Invoke it by asking for a handover, or when a session starts drifting.

### claude.ai / Claude app
If your account supports custom skills, add `SKILL.md` as a skill. Otherwise you can use it as a prompt: paste the body of `SKILL.md` and ask Claude to follow it.

---

## Usage

Trigger it by:
- asking directly — *"do a handover"*, *"let's move to a new session"*, *"yangi sessiyaga o'tamiz"*
- or when you notice the session degrading (contradictions, loops, weaker answers)

**Chat:** you get a paste-ready block → open a new chat → paste it as the first message. Skim it once before continuing.

**Claude Code:** the brief is written to `HANDOVER.md` in the repo root → the next session reads it to resume.

---

## O'zbekcha qisqacha

Bu — uzoq davom etgan AI sessiyasi uchun **Claude skill**i. Ikki ish qiladi:

1. **Gallyutsinatsiyaning oldini oladi** — faktlarni xotiradan aytib yubormay, ishga tushirib yoki qidirib tasdiqlaydi; ishonch bo'lmasa ochiq aytadi.
2. **Yangi sessiyaga toza o'tkazadi** — tasdiqlangan, qisqa "handover" brif tayyorlaydi (Maqsad / Qarorlar / Hozirgi holat / Keyingi qadam / Qaytarmaslik kerak / Ochiq savollar / Muhim faktlar). Chatda — tayyor "paste" bloki; Claude Code'da — `HANDOVER.md` fayli.

Muhimi: oddiy xulosa eski xatolarni ham ko'chiradi; bu skill avval tekshiradi, keyin ko'chiradi.

Ham **claude.ai**, ham **Claude Code**'da ishlaydi.

---

## License

[MIT](LICENSE) © Azizbek Turabaev
