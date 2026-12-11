# What it does

[Overview](../../README.md) · [Why EduAI](01-why.md) · [Who it's for](02-who.md) · **▸ What it does** · [How it's designed](04-design.md) · [Data & trust](05-trust.md) · [For developers](06-developers.md)

---

EduAI has three portals plus a front door, all running on the same platform.

```
                  ┌─────────────── Front door (landing) ───────────────┐
                  │   sends each person to the right portal            │
                  └──────┬──────────────────┬──────────────────┬───────┘
                         │                  │                  │
               TeacherBuddy           EduGames            EduAI Admin
               (teachers)             (students)          (university admins)
```

## 🧑‍🏫 TeacherBuddy — the teacher portal

| Area | What a teacher can do |
|---|---|
| **Dashboard** | See today's classes, pending marking and students who need attention |
| **Classrooms** | Create classes, enrol students, share resources and announcements |
| **Assignments** | Set work with instructions and due dates; track every student's status; review and return submissions |
| **Exams** | Build exams by hand or import questions from a PDF or Word paper; publish results |
| **Evaluation** | Mark answers, with AI-suggested marks for long answers that the teacher confirms or changes |
| **OMR** | Scan printed multiple-choice answer sheets and mark a whole class in minutes |
| **Reports** | Generate class and student reports on the university's own letterhead |
| **Analytics** | Spot at-risk students and trends across a class |
| **Mail** | Email a whole class or selected students from inside the portal |
| **Calendar** | One academic calendar, optionally synced to Google Calendar |
| **Appointments** | Offer slots that students can book |
| **Live activities** | Run PIN-based live quizzes, word clouds and word-chain games in class |
| **Forms and boards** | Collect forms from students; manage group projects on Trello-style boards |
| **AI assistant** | Chat about your classes; get help planning lessons and materials |

## 🎓 EduGames — the student portal

| Area | What a student can do |
|---|---|
| **Dashboard** | See what's due, what's new and what's coming up |
| **Classrooms** | Open each class, its resources and announcements |
| **Assignments and exams** | Submit work, take exams, see results and feedback |
| **Games and live quizzes** | Join a live quiz with a PIN, add to word clouds, play word-chain games |
| **Progress** | Track grades and completion over time |
| **Wellbeing** | A space for check-ins on how they are doing |
| **Appointments** | Book a meeting with a teacher |
| **Calendar, forms, boards** | Keep up with deadlines, fill in forms, collaborate on projects |
| **AI assistant** | Ask questions about their classes |

## 🏛️ EduAI Admin — the university's control panel

| Panel | What it controls |
|---|---|
| **University** | Name, profile and contact details |
| **Structure** | Campuses, schools, departments and programmes |
| **Academic** | Terms, sessions and the academic calendar |
| **Rules** | Grading scale, pass marks, attendance and assessment rules |
| **Roster / Staff roster** | Load and manage students and staff |
| **Fields** | Extra information the university wants to record about people |
| **Look** | Logo, colours and theme for every portal |
| **Words** | Rename things to match the university's own vocabulary |
| **Documents** | Letterhead and templates used in reports |
| **Notice** | University-wide notices |
| **Modules** | Switch whole features on or off (below) |

## 🔌 Module switches

A university can turn any of these on or off for everyone. When a module is off, it disappears from every portal and its server endpoints stop answering.

| Module | Used by | What it is |
|---|---|---|
| Live quizzes | Teachers and students | Teachers host live quizzes; students join with a PIN |
| Chain answer game | Teachers and students | A word-chain classroom game |
| Word cloud | Teachers and students | Students send words that build a live word cloud |
| Project boards | Teachers and students | Trello-style boards for group projects |
| Appointments | Teachers and students | Students book meetings with teachers |
| Forms | Teachers and students | Forms that students fill in and teachers collect |
| Mail students | Teachers | Email classes from TeacherBuddy |
| Reports | Teachers | Downloadable class and student reports |
| OMR answer sheets | Teachers | Scan printed answer sheets and mark them |
| AI assistant | Teachers and students | Chat with an AI about your classes |
| AI exam tools | Teachers | Read questions from a paper; suggest marks for long answers |
| Slido polls and Q&A | Teachers and students | Live polls and Q&A *(under construction)* |
| Google Calendar sync | Everyone | Copy each person's calendar into Google Calendar |

Core features (accounts, classrooms, assignments, exams, calendar and analytics) are always on.

---

← [Who it's for](02-who.md) · Next tab → [How it's designed](04-design.md)
