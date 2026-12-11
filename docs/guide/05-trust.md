# Data & trust

[Overview](../../README.md) · [Why EduAI](01-why.md) · [Who it's for](02-who.md) · [What it does](03-features.md) · [How it's designed](04-design.md) · **▸ Data & trust** · [For developers](06-developers.md)

---

EduAI holds identities, class memberships, submissions, marks, uploaded files and AI conversations. Security is treated as part of getting the product right, not a later add-on. This page summarises the approach; the full standard, including known gaps, is in [SECURITY.md](../SECURITY.md).

## Where the data lives

- **In the university's own installation.** Each university has its own database. No data is shared between institutions.
- **The server is the gatekeeper.** Portals never talk to the database directly. Every request is checked on the server: who is asking, what role they have, and whether that record is within their scope.
- **Outside services only see what they must.** AI features, Google sign-in and Calendar, and email are called by the server. Keys for those services are never sent to the browser.

## Who can see what

| Role | Can see |
|---|---|
| Student | Their own classes, work, results and progress |
| Teacher | Their own classrooms and the students in them |
| Campus administrator | Users and aggregate data within their campus or department |
| Master administrator | The whole university, with actions recorded |
| Support | Operational diagnostics, not academic content |

## Protecting accounts

- Sign-in with the university's Google account, or a password as a fallback.
- Short-lived access tokens, renewed in the background.
- Sign-in and token renewal are rate-limited to slow down password guessing.
- Production servers refuse to start without proper secret keys.
- Cookies are secure-only, and connections are HTTPS-only (HSTS) in production.

## Mistakes are recoverable

- Deleting records is a **soft delete**, so an administrator can restore them.
- Administrative actions are recorded, so changes can be traced.
- Backups are scripted as part of the production setup.

## Responsible AI

- **AI suggests, people decide.** Suggested marks for long answers must be confirmed or changed by a teacher before they count.
- **No invented facts.** AI is positioned as assistance for planning and reading papers, not as an authority on academic content.
- **Switchable.** The AI assistant and AI exam tools are separate modules that a university can turn off entirely.
- AI requests go through the server to the configured provider (currently Groq). Universities should review the provider's data terms as part of procurement.

## Honest about what's next

The security standard separates what is **in place today** from what is **planned**. Priorities on the roadmap include:

- Enforcing campus-level boundaries consistently in every module, with automated tests that prove one campus can't read another's data.
- Rate limits on more public endpoints, such as live-quiz PIN entry.
- Monitoring and alerting for production installations, and a rehearsed backup restore.
- A short data-handling summary for university procurement teams.

---

← [How it's designed](04-design.md) · Next tab → [For developers](06-developers.md)
