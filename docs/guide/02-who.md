# Who it's for

[Overview](../../README.md) · [Why EduAI](01-why.md) · **▸ Who it's for** · [What it does](03-features.md) · [How it's designed](04-design.md) · [Data & trust](05-trust.md) · [For developers](06-developers.md)

---

EduAI is built around five kinds of people. Each gets only what their role needs. Seeing more than that is a risk, not a feature.

## 🎓 Student — *EduGames portal*

**Needs**
- Sign in with the university's account (Google) or a fallback password.
- See enrolled classes and everything that is due.
- Submit work and *know* it was saved.
- Take exams and quizzes, play learning games, and track their own progress.
- Book time with a teacher.

**Realities designed for:** phones, shared computers, slow or unstable connections.

**Success:** finds the work, completes it and trusts the status, without needing technical help.

## 🧑‍🏫 Teacher — *TeacherBuddy portal*

**Needs**
- Manage their own classrooms and students.
- Create assignments and exams quickly, with clear instructions and due dates.
- Mark efficiently: OMR scanning for objective papers, AI-suggested marks for long answers.
- See who is behind or at risk, and produce reports for the department.
- Communicate with classes and run live activities in the room.

**Boundaries:** sees only their own classes and students, and can't edit another teacher's work.

**Success:** creates meaningful work fast and trusts the status shown for every student.

## 🏫 Campus administrator

**Needs**
- Oversee users and the academic structure within their campus, school or department.
- Resolve account and access problems.
- See aggregate information without reading private student content.

**Boundaries:** scope is limited to the campus or department they administer.

## 🏛️ Master administrator — *EduAI admin portal*

**Needs**
- Set up the university: profile, campuses, schools, departments and programmes.
- Load student and staff rosters.
- Define academic rules: grading scale, terms, attendance and pass rules.
- Brand every portal: name, logo, colours, letterhead, and the words the university uses.
- Switch modules on or off for the whole institution.
- Restore records that were deleted by mistake.

**Boundaries:** high privilege, so high accountability. Admin actions are recorded.

## 🛠️ Support and operations

**Needs:** diagnose sign-in, server, queue, storage and real-time problems without browsing academic content.

**Boundaries:** operational access is not academic access. Logs must not expose secrets or student content.

---

## Design priorities by user

| User | Main screens | What the design optimises for |
|---|---|---|
| Student | Dashboard, classes, assignments, games | Clarity, mobile touch, slow networks, confidence that work was saved |
| Teacher | Dashboard, classroom, authoring, marking | Fast scanning and comparison, efficient authoring |
| Campus admin | Users, campus views, support | Dense data, filters, safe privileged actions |
| Master admin | Institution setup, modules, recycle bin | Scope switching, visible risk, reversible actions |
| Operations | Diagnostics | Request IDs, safe error context, no sensitive data |

---

← [Why EduAI](01-why.md) · Next tab → [What it does](03-features.md)
