# How it's designed

[Overview](../../README.md) · [Why EduAI](01-why.md) · [Who it's for](02-who.md) · [What it does](03-features.md) · **▸ How it's designed** · [Data & trust](05-trust.md) · [For developers](06-developers.md)

---

## Product principles

These rules guide every feature decision:

1. **Trust over convenience.** A status shown for academic work reflects what the server has confirmed, not what the browser hopes.
2. **Clear ownership.** Every assignment, submission and record has an identifiable owner and scope.
3. **Human-readable state.** People can always tell whether something is saved, pending, failed, deleted or awaiting review.
4. **The server decides.** The browser asks; the server checks permission and records the result.
5. **Recoverable work.** A dropped connection shouldn't silently discard someone's work.
6. **Minimum necessary visibility.** People see what their role needs, not the whole institution.
7. **Accessible by default.** Keyboard use, focus, contrast and mobile layouts are part of every feature.
8. **Academic integrity.** Marking something complete isn't a grade, and AI output isn't automatically true.
9. **Consistent everywhere.** The same word and the same status mean the same thing in every portal.

## The user experience

EduAI should feel like **a capable academic operations desk: focused, warm and trustworthy.** It aims to be more human than an enterprise admin console and more structured than a consumer notes app.

- **Show the work first.** A signed-in portal opens on current academic work, not a decorative welcome banner.
- **One main action per screen.** The next important step is always obvious.
- **State is content.** Loading, empty, failed and completed states are designed, not left blank.
- **Scope is visible.** Campus, class and role are always shown near the title.
- **Colour is never the only signal.** Every status pairs colour with text or an icon.
- **Deleting is reversible.** Deletes are soft; restoring is an explicit action.
- **Motion has a purpose.** Animation shows a change of state or place, never decoration.
- **The university's brand, not ours.** Every portal takes the university's colours, logo and vocabulary. EduAI's navy, orange and teal are only the defaults.

Typography uses **Inter** for reading and **Poppins** for headings. Light and dark themes are both supported. The full visual system is in [DESIGN.md](../DESIGN.md).

## The system, in plain language

```
   Teacher portal      Student portal      Admin portal
         │                   │                   │
         └──────── secure web requests and live connections ────────┐
                                                                    ▼
                                    ┌───────────────────────────────────────┐
                                    │  EduAI server (one per university)    │
                                    │  • checks who you are and what you    │
                                    │    may do                             │
                                    │  • holds all academic rules           │
                                    │  • runs live quizzes and games        │
                                    │  • does slow work in the background   │
                                    └──────────────────┬────────────────────┘
                                                       │
                ┌──────────────────────┬───────────────┴───────────┬──────────────────────┐
                ▼                      ▼                           ▼                      ▼
        University database     Fast cache and live       File storage           Outside services
        (the official record)   messaging                 (uploads, reports)     (AI, Google, email)
```

- **The portals** are the faces of the system. They show information and collect actions, but they never hold the official truth.
- **The server** is the single source of truth. Every permission check and academic rule lives here, so a rule can't be bypassed by using a different portal.
- **The database** is the official academic record for that university alone.
- **Live features** (quizzes, word clouds, games) use a real-time connection, so a whole classroom sees updates instantly.
- **Background workers** handle slow jobs such as report generation, calendar sync and email, so screens stay fast.
- **Outside services** (the AI provider, Google sign-in and Calendar, email) are reached only by the server, never directly from a student's browser.

## One installation per university

Each university runs its own complete copy of EduAI: its own server, database and settings. A separate, secure vendor channel lets the EduAI team support and update every installation, and each university can switch that channel off.

**Why this design**
- No risk of one university's data being mixed with another's.
- Each university can be configured, upgraded and backed up on its own schedule.
- It suits institutions that must keep data in a particular country or on their own infrastructure.

## Built to be configured, not rewritten

Everything that differs between universities is a **setting** in the admin portal rather than a change to the code: structure, rules, grading, branding, vocabulary, documents and modules. The automated checks even fail if a specific university's name is ever written into the product code.

---

← [What it does](03-features.md) · Next tab → [Data & trust](05-trust.md)
