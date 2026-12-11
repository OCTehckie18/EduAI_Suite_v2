# Plan: teacher roster, user editing, restore with edits, exam question bank and resets, calendar sync

Written 10 November 2026 against `development` at `43fceff`. Built from a fresh code-graph index of the repo. Decisions confirmed the same day (section 1).
Seven branches, each cut from `development`, tested, merged and pushed one at a time, the same routine as before.

---

## 0. What the code looks like today (the parts these changes touch)

### Exams (`backend/apps/exams`, about 1,600 lines)
| Piece | Today |
|---|---|
| `Exam` | `course`, `title`, `time_limit`, `attempts_allowed`, `randomize_questions`, `opens_at`, `closes_at`, `status` (draft / published / closed) |
| `ExamQuestion` | `question_text`, `question_type` (always `"mcq"`), `points`, `order` |
| `ExamChoice` | `choice_text`, `is_correct` |
| `ExamAttempt` | `student_id` (plain integer, not a foreign key), `score` (percent), `earned_points`, `total_points`, `status` (`in_progress`, `submitted`, `expired`, `flagged`), `flag_reason`, `expires_at` |
| `ExamAnswer` | `attempt`, `question`, `selected_choice_id` only |
| `views._clean_questions` | rejects anything that is not an MCQ with exactly one correct choice |
| `ExamDetailView.get` | when `randomize_questions` is on, shuffles questions and choices with the seed `"{student}-{exam}"`, so the order is the same on every visit **and after any retake** |
| `ExamDetailView.put` | refuses any change to questions once one attempt exists (409) |
| `ExamAttemptStartView` | blocks the student forever if any earlier attempt is `flagged`; counts all earlier attempts against `attempts_allowed` |
| `ExamAttemptSubmitView` | grades MCQs only; every exam question counts in the total |
| `ExamAttemptViolationView` | ends the attempt: `flagged`, score 0 |
| Import | `import_views`: Excel template and AI extraction from PDF or Word, both MCQ only |

Frontend: `teacherbuddy/src/features/exam/ExamCreator.tsx` (723 lines, MCQ-only editor), `ExamsPage.tsx`, `AnswerSheet.tsx`;
`edugames/src/features/exam/ExamPlayer.tsx` (603 lines; answers are `Record<questionId, choiceId>`, saved as a draft in localStorage),
`StudentExams.tsx`, `AnswerSheet.tsx`.

**Code that reads exam attempts, and must keep working:**
- `analytics/risk.py` (around line 229): skips `in_progress`; `flagged` counts as an integrity flag; uses `score`.
- `analytics/views.py`: line 129 counts `submitted` only and line 131 averages over them; line 444 is the student follow-ups.
- `analytics/engagement_views.py` (line 63).
- `reports/builders.py` (lines 71 and 121).
- `ai_chat/context.py` (line 66).
- `calendar_app/feed.py` (lines 168-184).
- `ExamStatsView`.

### Master Admin (`backend/apps/master_admin`, `apps/eduai/src`)
- **Users:** `UserDirectoryDetailView.patch` already edits names, `register_no`, `emp_no`, role (with the last-admin guard) and campus/department. It does **not** edit email, the student's program, class or section, or a teacher's `teaching_programs`. `UsersPanel.tsx` shows a form with the email locked and no placement fields for students.
- **Teacher approvals:** `TeacherApprovalListView` and `TeacherApprovalDecisionView` work on `User(role=TEACHER, approval_status)`. Google sign-in with `app=teacherbuddy` creates a PENDING teacher for **any** email (`accounts/views.py` around line 136). `ApprovalsPanel.tsx` (91 lines).
- **Student roster** (the model for the teacher roster): `accounts.AdmittedStudent`, `accounts/roster.py` (import, template, `link_existing_account`, `link_account_to_roster`), `master_admin/roster_views.py`, `RosterPanel.tsx`.
- **Recycle bin:** `RecycleBinListView` and `RecycleBinRestoreView` are generic over every `SoftDeleteModel`: User, Classroom, Enrollment, Campus, School, Department, Program, Batch, Section. Restore checks `restore_blockers()` (deleted parents) and turns an `IntegrityError` into a bare 409 "conflicts with an existing active record". Nothing can be changed during a restore.

### Calendar (`backend/apps/calendar_app`)
- `feed.build_feed(user)` already builds every event a user should see (custom events, deadlines, exams, appointments, classes, quiz sessions), scoped to the user.
- `GoogleCalendarStatusView` reads `google_refresh_token` and `google_calendar_synced`, **which do not exist on User**. TeacherBuddy shows a disabled "Google Calendar (coming soon)" button.
- `google-auth` and `google-auth-oauthlib` are installed. `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` and `GOOGLE_CALENDAR_REDIRECT_URI` settings exist.
- Bug found while mapping: `feed.py` line 173 dates exams by `created_at`, not `opens_at`/`closes_at`.

---

## 1. Decisions (confirmed 10 November 2026)

| # | Question | Decision |
|---|---|---|
| D1 | Teacher sign-up | **On the staff roster → approved automatically**, with department and employee number from the roster. **Not on the roster → can still apply and waits for manual approval**, as today. |
| D2 | Question bank scope | **Pool per exam** (upload X, draw Y per student). A reusable course bank stays an optional extra (section 5). |
| D3 | Long answers | **Teacher marks**, with an optional AI suggestion the teacher must accept or change. |
| D4 | Who can be reset | **Any finished attempt** (flagged, expired, submitted), by the class teacher, **with a reason**. |
| D5 | Google Calendar | **Direct sync now**: users connect their Google account and events appear in a separate EduAI calendar in it, within about a minute of a change. |
| D6 | Marks and question type | **Set per question in the Excel sheet.** Its columns decide the type and the marks of each row. Only MCQ rows have options; long-answer and fill-in-the-blank rows have none. The paper pattern draws by **type and mark value** (e.g. "4 of the 1-mark MCQs + 1 of the 6-mark long answers"), so every student's paper has the same total. |
| D7 | Adding to a roster | **The download contains everyone already on the roster**, so you append new rows and upload the same file. Uploading only adds and updates; a person missing from the file is never removed (removal stays the row's delete button). Applies to the student roster and the teacher roster. |

---

## 2. Branch order

| # | Branch | Size | Depends on |
|---|---|---|---|
| B0 | `feat/roster-download-existing` | S | – (do first; B3 reuses it) |
| B1 | `feat/master-admin-user-editing` | S | – |
| B2 | `feat/recycle-bin-restore-with-edits` | M | – |
| B3 | `feat/teacher-roster` | M | – |
| B4 | `feat/exam-question-types` | L | – |
| B5 | `feat/exam-question-pool-and-pattern` | L | B4 |
| B6 | `feat/exam-reset` | M | B5 |
| B7 | `feat/google-calendar-sync` | L | – (needs the Google Cloud setup listed in B7 to test with a real account) |

B1–B3 and B7 are independent and could run in parallel sessions. B4→B5→B6 must go in order because they change the same exam files.

---

## B0. Roster download contains the existing students (D7)

**Today** (`accounts/roster.py`, `RosterPanel.tsx`):
- Uploading already merges: `_import_row` creates new rows, updates unchanged-account rows and never deletes anyone missing from the file.
- The problem is the download: `template_workbook()` returns only the header and a sample row (`2641001, Asha Rao …`). There is no way to get the current roster back as a sheet, so adding students means starting a new file. If the sample row is left in, it is uploaded as a real student or fails as row 2.

**Backend**
1. `roster.roster_workbook()`: sheet "Admitted students" with the same `TEMPLATE_COLUMNS`, one row per `AdmittedStudent` in register-number order. Codes are taken from the entry's section path (campus, school, department, program codes, class and section names), so a downloaded file re-uploads as all "unchanged".
2. A second sheet **"How to fill this in"**: add new students below the last row; editing a row updates that student (except students who already signed up, whose identity and placement are locked, as today); deleting a row from the sheet does **not** remove the student; valid campus/school/department/program codes and class/section names listed from the hierarchy. Only the first sheet is read on upload (`rows_from_file` already uses `.active`; make it read the sheet by title, falling back to the first sheet).
3. The sample row moves to the instructions sheet. An empty roster downloads the header only.
4. `RosterTemplateView` returns the filled workbook, named `admitted_students_<YYYY-MM-DD>.xlsx`. Same Master Admin permission as now; recorded in the audit log ("downloaded the roster", with the row count), since it is a list of student emails.
5. Large rosters: build with `openpyxl` write-only mode and `iterator()` over `select_related("section__batch__program__department__school__campus")`, so 20,000 rows don't load at once.

**Frontend** (`RosterPanel.tsx`)
- The "Template" button becomes **"Download roster"** (or "Download template" while the roster is empty).
- One line under the buttons: "Download, add new students at the bottom and upload the same file. Students not in the file are kept."
- The upload result toast keeps its created / updated / unchanged / errors counts, so re-uploading a file shows "0 new, 0 changed, 1,240 unchanged".

**Tests:**
- the download lists every entry with codes that resolve back to the same section;
- downloading and uploading the file unchanged gives all "unchanged" and no errors;
- adding two rows to the downloaded file creates exactly two;
- removing a row from the file keeps that student;
- the instructions sheet is ignored on upload, and the sample row is never imported;
- non-admins get 403.

The teacher roster (B3) uses the same download and the same rules.

---

## B1. Master Admin: edit users properly

**Backend** (`master_admin/views.py`, `UserDirectoryDetailView.patch`)
1. **Email:** allow changing it. Lower-case it, check it's unique across `all_objects` (409 if taken), record old → new in the audit log. Block changing your own email while signed in, to avoid locking yourself out.
2. **Students:** accept a `section` id. Derive `batch`, `program`, `department`, `school` and `campus` from it with the same `hierarchy_for()` the roster uses (`accounts/roster.py`). If the student has an `AdmittedStudent` entry, update it in the same transaction, so the roster and the account never disagree.
3. **Teachers:** accept `teaching_programs` (ids), limited to programs in the teacher's department.
4. **Validation:** register and employee numbers are trimmed and unique (409 with the field named), and the role change keeps the current last-admin guard.
5. `_user_payload` adds `section` / `batch` / `program` labels and `teaching_programs`, so the form can show them.

**Frontend** (`apps/eduai/src/panels/UsersPanel.tsx`)
- The edit form unlocks email (with a warning that the person signs in with it).
- For students: a cascading Campus → School → Department → Program → Class → Section picker (reuse the lazy loaders from `StructurePanel.tsx`).
- For teachers: department plus a multi-select of programs taught.
- Inline field errors from the 400/409 response.

**Don't break:** the roster's register number and email checks; `tokenIsFresh` and session handling (an email change must not invalidate the JWT, since `sub` is the user id).
**Tests:**
- email change: unique, audited;
- section change also updates the roster entry;
- teaching programs outside the department are refused;
- the last-admin guard still holds;
- a non-admin gets 403.

---

## B2. Recycle bin: change data while restoring

**Backend**
1. New `GET /master-admin/recycle-bin/<ct>/<pk>/` returns:
   - `fields`: the editable fields with their current values and types. This is a per-model allow-list in `master_admin/services.py`: names and codes for institution models; name and subject code for Classroom; name, email and numbers for User.
   - `blockers`: deleted parents, from the existing `restore_blockers()`.
   - `conflicts`: for each unique field or `unique_together` set, the active record that currently holds the same value. Each conflict gives its id, label and values, and whether the master admin may edit it.
2. `POST .../restore/` accepts an optional body:
   ```json
   { "changes": {"code": "CSE2"}, "existing_changes": {"<ct>:<id>": {"code": "CSE-OLD"}} }
   ```
   In one transaction it:
   - applies `existing_changes` first (frees the value);
   - then applies `changes` to the restored record;
   - runs `full_clean()` on both;
   - restores;
   - records one audit entry with the before and after values.

   Without a body it behaves exactly as today, so the current client keeps working.
3. Conflict detection walks `model._meta.unique_together`, `constraints` (`UniqueConstraint`) and `field.unique`, comparing against `model.objects` (active rows only).

**Frontend** (`RecycleBinPanel.tsx`, 87 lines)
- "Restore" opens a dialog with the record's editable fields prefilled.
- If there are conflicts, a two-column view: "Restored record" | "Existing record", each with editable fields, plus a hint ("Change the code on one of them").
- Blockers are listed with a link to restore the parent first.

**Don't break:** `restore_blockers` behaviour; the plain one-click restore; soft-delete managers (`objects` = active only).
**Tests:**
- restore unchanged;
- restore with a renamed code;
- a clash resolved by renaming the existing record;
- a clash left unresolved → 409 with both records named;
- invalid field → 400;
- a field not on the allow-list is ignored.

---

## B3. Teacher roster (replaces "Teacher approvals")

**Backend** (mirror the student roster; share code where it's identical)
1. Model `accounts.AdmittedStaff`: `emp_no` (unique), `email` (unique, lower-cased), `name`, `department` (FK), `designation` (optional), `user` (one-to-one, null), timestamps.
2. `accounts/staff_roster.py`, a copy of `roster.py` adapted to staff:
   - template columns: `Employee No, Name, Email, Campus Code, School Code, Department Code, Designation`;
   - import that creates, updates or leaves rows unchanged and never changes a signed-up person; teachers missing from the file are kept (D7);
   - download contains every listed teacher plus the instructions sheet, exactly like B0;
   - `link_existing_account` and `link_account_to_roster` with the same rules as students (never link a STUDENT account; never when the numbers differ).
3. **Sign-in** (`accounts/views.py`, Google branch with `app=teacherbuddy`), per D1:
   - **Email on the staff roster:** create the TEACHER with department, `emp_no` and name from the roster, `approval_status=APPROVED`, and link the roster row.
   - **Email not on the roster:** unchanged from today. A PENDING teacher application is created and appears under "Pending applications" for manual approval.
   - **A pending applicant who is added to the roster later** is approved automatically by the import (and on their next sign-in), with the roster's department filled in.
   - **Existing teachers are unaffected:** accounts already approved keep working.
   - Password login: same `link_account_to_roster` call as students.
4. **Profile setup for teachers:** for listed teachers, department and employee number come from the roster and are locked (like students' placement), and they only pick the programs they teach. Unlisted applicants fill in the form as today.
5. **Endpoints:** `master-admin/staff-roster/` (list with status filter: not signed up / signed up / deactivated), `import/`, `template/`, `<id>/` delete (only while unlinked). `teacher-approvals/` stays for the left-over pending cases.
6. **Migration:** creates the table, then links existing TEACHER accounts to nothing (there are no rows yet). After the first upload, the import itself links existing teachers by email.

**Frontend** (`apps/eduai`)
- The sidebar item "Teacher approvals" becomes **"Teacher roster"**: a `StaffRosterPanel.tsx` built on `RosterPanel.tsx`, with upload, template, search and status chips.
- A **"Pending applications (n)"** section at the top lists teachers who applied without being on the roster, with the current approve and reject buttons. Approving one offers "Also add to the staff roster".
- The overview widget's "teacher applications" counter points at the new panel.
- TeacherBuddy waiting page: for unlisted applicants the text stays "waiting for approval"; listed teachers go straight to their dashboard.

**Don't break:**
- `TeacherApprovalDecisionView` and its tests;
- `IsTeacher` checks (`approval_status == APPROVED`);
- teachers created by an admin in Users, which stay approved;
- the student roster.

**Tests:**
- listed email → approved teacher with the roster's department;
- unlisted email → pending application, exactly as today;
- a pending applicant later added to the roster is approved by the import;
- existing approved teacher still signs in;
- import links an existing teacher;
- a STUDENT account with a listed email is not converted;
- delete is blocked once linked;
- download, add a row, upload: one new teacher, everyone else unchanged.

---

## B4. Exam question types: MCQ, fill in the blanks, long answer

**Backend**
1. Migration on `ExamQuestion`:
   - `question_type` gets choices `mcq` | `fill_blank` | `long_answer` (existing rows stay `mcq`);
   - add `accepted_answers` (JSON list of strings, for fill in the blanks);
   - add `answer_guide` (text, the model answer or marking notes for long answers, never sent to students);
   - add `word_limit` (optional, long answers).
2. Migration on `ExamAnswer`:
   - add `text_answer` (text);
   - add `awarded_points` (float, null = not marked yet);
   - add `feedback` (text);
   - add `marked_by` (FK to User, null) and `marked_at`.
3. `_clean_questions` validates by type:
   - **MCQ:** as today.
   - **Fill in the blanks:** text containing one `___` blank (or several `___1`, `___2`), and 1–10 accepted answers per blank.
   - **Long answer:** text, optional word limit.
4. Marking in `ExamAttemptSubmitView`:
   - **MCQ:** as today.
   - **Fill in the blanks:** compare after trimming, lower-casing and collapsing spaces; any accepted answer matches. Several blanks score all-or-nothing by default.
   - **Long answer:** saved, not marked.
   - If any long answer exists, the attempt's status becomes **`pending_review`** with `score=None`. Otherwise it is `submitted` as now.
5. New teacher endpoint `POST /exams/<id>/attempts/<aid>/mark` with `[{question_id, awarded_points, feedback}]`.
   - Each value must be between 0 and the question's points.
   - When every long answer is marked, it recomputes `earned_points` and `score`, sets `submitted`, calls `record_student_activity` (so risk, progress and reports update) and `notify`s the student.
   - Optional `POST .../suggest-mark` uses the same AI client as `import_views`, returns a suggestion only and never saves it.
6. Serializers:
   - students never receive `accepted_answers` or `answer_guide`;
   - the review returns each answer's text, its marks and the feedback.

**Make every reader of attempts handle `pending_review`:**
| File | Change |
|---|---|
| `analytics/risk.py` ~229 | already skips `score is None`; add a "marks pending" count so teachers see it |
| `analytics/views.py` 129/131 | "finished" = `submitted` + `pending_review`; average over `submitted` only |
| `analytics/views.py` 444 | follow-up text "Waiting for your teacher to mark" |
| `engagement_views.py` 63 | treat `pending_review` as handed in |
| `reports/builders.py` 71/121 | show "Awaiting marking" instead of a score |
| `ai_chat/context.py` 66 | same |
| `calendar_app/feed.py` 178-184 | status label only |
| `ExamStatsView` | completion counts `pending_review` as handed in |

**Frontend**
- **TeacherBuddy `ExamCreator.tsx`:** a type picker per question with three editors (the existing MCQ editor; a blank editor with an accepted-answers chip list; a long-answer editor with points, word limit and answer guide).
- **Import (D6): the Excel sheet decides each question's type and marks.** New template columns:

  | Column | MCQ | Fill in the blanks | Long answer |
  |---|---|---|---|
  | `Type` (`MCQ` / `Fill in the blanks` / `Long answer`) | required | required | required |
  | `Question` | required | required, with `___` for each blank | required |
  | `Option A`–`Option D` (up to F) | at least 2 | **must be empty** | **must be empty** |
  | `Correct Option` (A–F) | required | empty | empty |
  | `Accepted Answers` (separated by `|`; `;` between blanks) | empty | required | empty |
  | `Marks` | required | required | required |
  | `Answer Guide` (optional, never shown to students) | – | – | optional |
  | `Word Limit` (optional) | – | – | optional |

  Each row is checked on upload. The error names the row and the problem (e.g. "Row 7: a long-answer question cannot have options"), and valid rows still import. Old templates without a `Type` column are read as MCQ, with `Marks` defaulting to 1. AI extraction from PDF or Word is asked for the same fields, and the teacher reviews them before saving.
- **`ExamsPage.tsx` attempts list:** a "Needs marking (n)" badge and a **Mark answers** screen: the question, the student's answer, the answer guide, a points box, feedback and an AI suggestion button. It reuses the Evaluation split layout.
- **EduGames `ExamPlayer.tsx`:**
  - answers become `Record<id, {choiceId?: number, text?: string}>`;
  - fill in the blanks renders inline inputs;
  - long answers get a textarea with a live word count;
  - the localStorage draft covers text too;
  - the submit payload sends `text_answer`.
- **Both answer sheets:** show typed answers, marks and feedback; "Awaiting marking" while pending.
- **The student's exam list:** "Submitted, awaiting marking".

**Don't break:**
- old exams and attempts (all MCQ) score exactly as before;
- the violation flow;
- time limits;
- the `selected_choice_id` validation;
- the 409 lock on editing questions after attempts (relaxed in B5).

**Tests:**
- each type validated;
- fill in the blanks: case and space insensitive;
- a long answer puts the attempt in `pending_review` with no score;
- marking finishes it and updates `StudentActivity`;
- out-of-range marks → 400;
- a student can't call mark;
- students never see accepted answers or the answer guide;
- every consumer listed above gives a sensible result for a pending attempt.

---

## B5. Question pool, paper pattern, per-student draw and shuffling

**Backend**
1. `Exam` gets `pattern`, a JSON list such as `[{"type": "mcq", "marks": 1, "count": 4}, {"type": "long_answer", "marks": 6, "count": 1}]`.
   - Each section draws from the pool questions of **that type with that mark value**, set per question from the Excel sheet (D6). So the total (here 4 × 1 + 1 × 6 = 10) is the same for every student, even though marks are set per question.
   - The pattern editor offers only the (type, marks) groups that exist in the pool, with how many questions each group has.
   - Empty means today's behaviour: every question, with its own marks.
   - Total marks are shown and validated (a positive integer or decimal, at most 1,000).
   - `randomize_questions` defaults to **True** for new exams (existing exams keep their setting).
2. New model `AttemptQuestion`: `attempt` FK, `question` FK, `position`, `points` (copied from the question when drawn, so later edits never change a finished paper) and `choice_order` (JSON list of choice ids). Unique per (attempt, question).
3. **Drawing** at `ExamAttemptStartView`, in the existing `select_for_update` transaction:
   - for each pattern section, pick `count` questions at random from that (type, marks) group;
   - **prefer questions this student has never been given** (see B6), then the least-used questions overall;
   - shuffle positions and MCQ choices **per attempt**, with the seed being the attempt id, so a reset changes the order;
   - store everything in `AttemptQuestion`.
4. **Per-attempt questions everywhere:**
   - The exam detail for students returns the attempt's questions in its order. This replaces the user+exam seed in `ExamDetailView.get`.
   - Submit grades only the attempt's questions, with their drawn marks; answers to questions outside the draw → 400.
   - Review and `AnswerSheet` use the attempt's questions.
   - **Old attempts with no `AttemptQuestion` rows fall back to "all exam questions"**, so history displays unchanged.
5. **Pool edits after attempts** (relaxes the B4 lock):
   - adding questions to the pool is allowed at any time (needed to top up for resets);
   - editing or deleting a question that has ever been drawn → 409 naming it;
   - changing the pattern after the first attempt → 409.
6. **Checks when publishing:**
   - each section's (type, marks) group must have at least `count` questions;
   - a warning (not an error) when the pool can't give a reset student a completely fresh set, e.g. "MCQ pool: 6 questions, a paper uses 4, so only 2 fresh questions remain for a reset".

**Frontend** (`ExamCreator.tsx`)
- The questions area is titled "Question pool (X questions)", with counts by type.
- A new **Paper pattern** card. Each row picks a group from the pool ("MCQ · 1 mark · 8 in pool") and how many to draw. It shows a live total ("10 marks") and pool health per row (green when there are enough, amber when resets would repeat questions).
- Per-student shuffling is on by default.
- Excel and AI import add to the pool.
- **EduGames:** no change beyond B4. The player already renders whatever list the API returns, and the question count and total marks come from the attempt.

**Don't break:**
- exams without a pattern;
- attempts created before this branch;
- `attempts_allowed`;
- the expiry and violation paths (they use the attempt's total);
- `risk.py`, which still reads `score`.

**Tests:**
- the draw matches the pattern exactly;
- two students get different sets or orders;
- the same student sees the same order on reload;
- the publish check fails when the pool is too small;
- editing a drawn question → 409, while adding a new one works;
- an old attempt still reviews correctly;
- every drawn paper totals the same marks;
- editing a question's marks after it was drawn does not change finished papers.

---

## B6. Teacher resets an attempt (system glitches)

**Backend**
1. New model `ExamReset`:
   - `exam`, `student` (FK), `reset_by`, `reason` (required);
   - `allowed_until` (optional personal deadline, for when the exam window has closed);
   - `snapshot` (JSON: the old attempt's status, score, flag reason, times, answers and the question ids drawn);
   - `created_at`.
2. `POST /exams/<id>/attempts/<aid>/reset` with `{reason, allowed_until?}`, for the class teacher or an admin. In one transaction it:
   - snapshots the attempt into `ExamReset`;
   - **deletes** the attempt, its answers and its `AttemptQuestion` rows;
   - removes that attempt's `StudentActivity` row;
   - notifies the student ("Your teacher reset your attempt at {exam}. You can take it again until …").

   Deleting (rather than adding a new status) means **none of the readers in B4's table need another change**: the flag, the zero and the attempt count all disappear together. The evidence stays in `ExamReset`.
3. `ExamAttemptStartView`:
   - the "flagged, cannot retake" rule is unchanged, because the flagged attempt is gone after a reset;
   - when the window has closed, a still-valid `allowed_until` from the student's latest reset permits a start, and `expires_at` is capped by it;
   - when drawing (B5), exclude the question ids in all of this student's reset snapshots for this exam, falling back to the least-seen questions if the pool runs short.
4. `GET /exams/<id>/resets` lists the reset history for the teacher.

**Frontend**
- **TeacherBuddy attempts list:** a "Reset attempt" action on each finished attempt opens a dialog with a required reason, an optional "allow until" date and time, and a note: "The student gets a new set of questions." The exam page gets a "Reset history" tab.
- **EduGames:** the exam card shows "Your attempt was reset by your teacher. You can start again."
- **Exam rules text** in `ExamPlayer.tsx` and `StudentExams.tsx`: keep the strict rules as they are and add one line: "If something goes wrong on your computer, such as a power cut or crash, tell your teacher: they can reset your attempt."

**Don't break:** students still can't retake a flagged attempt by themselves; `attempts_allowed` still applies to normal retakes; the risk and integrity history for teachers (show the reset count beside the student in `RiskIntelligencePage`'s integrity reason: "1 flag cleared by reset").
**Tests:**
- a reset clears the block on a flagged student;
- the new attempt's questions avoid the earlier ones when the pool allows;
- a reset after the window closes works only with `allowed_until`;
- another teacher → 403; a student → 403;
- the snapshot keeps the old data;
- risk and progress drop the old zero.

---

## B7. Direct sync to the user's Google Calendar (D5)

**How it works for the user:** on the Calendar page, **Connect Google Calendar** asks Google for permission once. EduAI then creates a calendar called "EduAI · {University}" in their Google account and keeps it up to date. Their own personal events are never read or touched. **Disconnect** removes that calendar and the stored permission.

**Backend**
1. **Google permission (OAuth web flow, server side)**
   - `GET /calendar/google/connect` returns Google's consent URL. It asks for `access_type=offline` and `prompt=consent`, with a signed `state` carrying the user id and portal (CSRF-safe, 10-minute expiry).
   - `GET /calendar/google/callback` exchanges the code at `GOOGLE_CALENDAR_REDIRECT_URI` (setting already present), stores the refresh token and redirects back to the portal's calendar page with `?google=connected` or an error.
   - Scope: `https://www.googleapis.com/auth/calendar.app.created`, the narrowest one. It only lets EduAI manage calendars it created itself (fall back to `calendar.events` only if that scope proves unavailable).
   - Built on the installed `google-auth` / `google-auth-oauthlib`, calling the Calendar REST API through `google.auth.transport.requests.AuthorizedSession`, so no new API client library is needed.
2. **Models** (`calendar_app`)
   - `GoogleCalendarLink`: `user` (one-to-one), `refresh_token` **encrypted** (Fernet; key from a new `CALENDAR_TOKEN_KEY` env setting, refuses to run without it in production), `calendar_id` (the EduAI calendar), `status` (connected / error / revoked), `last_synced_at`, `last_error`.
   - `GoogleCalendarItem`: `link` FK, `uid` (the stable feed id, e.g. `exam-12`), `google_event_id`, `content_hash`. Unique (link, uid).
   - `CalendarSyncRequest` (outbox): `user` FK, `requested_at`, `attempts`. Unique per user, so many changes queue a single sync.
3. **What gets synced:** exactly what the in-app calendar shows, from the existing `feed.build_feed(user)`, for 30 days back to 365 days ahead:
   - custom events, assignment deadlines, exams (by their open and close times; this also fixes the `created_at` bug in `feed.py` line 173), approved appointments, classes and live quiz sessions;
   - each item becomes a Google event with title, time (or all day), description and a link back to the portal page.
4. **Reconcile, not replay:** `sync_user(link)` builds the feed, hashes each item and compares with `GoogleCalendarItem`:
   - new → insert;
   - hash changed → patch;
   - gone from the feed → delete from Google;
   - unchanged → skip.

   This is idempotent, so a retry or a missed signal can never create duplicates.
5. **Triggers (changes reach Google within about a minute)**
   - `post_save`/`post_delete` signals on `CalendarEvent`, `Exam`, `Assignment`, `Appointment` and `Enrollment`, plus a quiz session starting, work out which users are affected (the course's students and teacher, or the appointment's two people). `transaction.on_commit` then adds them to `CalendarSyncRequest`.
   - The worker is the management command `python manage.py sync_google_calendars`:
     - `--watch` processes the outbox every 15 seconds (run as one extra process locally and in `docker-compose`);
     - without flags it does one pass for hosted cron;
     - `--all` is a nightly full reconcile for every connected user, as a safety net.
   - Failures back off. A 401 or `invalid_grant` marks the link `revoked` and shows "Reconnect Google Calendar" to the user.
   - Google limits are respected: batch requests per user, and at most N users per pass.
6. **Endpoints:** `GET /calendar/google-status` (replaces the dead view; returns connected, status, last sync and error), `POST /calendar/google/sync-now`, and `DELETE /calendar/google` (deletes the EduAI calendar in Google, revokes the token and removes the link).
7. **Privacy and safety:** tokens never go to the frontend, the logs or ActionHistory, and are encrypted at rest. Each user syncs only their own feed (the same scoping as the in-app calendar). Deactivating a user disconnects their sync.

**Frontend** (TeacherBuddy and EduGames calendar pages; Master Admin has no calendar)
- Replace the disabled "Google Calendar (coming soon)" button with **Connect Google Calendar**. When connected, it shows "Synced to Google · last updated 2 min ago" with **Sync now** and **Disconnect**.
- After the redirect back, show a success or error message.
- If the link is revoked, show a banner: "Google stopped accepting updates. Reconnect to keep your calendar in sync."

**Needs from you (setup, not code)**
1. In the Google Cloud project that owns `GOOGLE_CLIENT_ID`:
   - enable the **Google Calendar API**;
   - add the calendar scope to the OAuth consent screen;
   - add the callback URL for each environment as an authorised redirect URI.
2. Set `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALENDAR_REDIRECT_URI` and the new `CALENDAR_TOKEN_KEY` on the server.
3. While the app is in Google's "Testing" mode only listed test users can connect (up to 100). Opening it to the whole university needs Google's app verification for the calendar scope, which can take days to weeks.
4. Production needs the worker process (`sync_google_calendars --watch`) running next to the web server, plus a nightly `--all`.

**Tests** (Google is mocked; nothing calls Google in tests)
- connect builds a consent URL with the right scope and a signed state; a tampered or expired state is refused;
- the callback stores an encrypted token and creates the EduAI calendar once;
- reconcile inserts, patches and deletes correctly, and running it twice changes nothing;
- signals queue the right users only (another class's students are not queued);
- revoked or invalid tokens mark the link and stop retrying;
- disconnect deletes the calendar and the link;
- a user never receives another user's events;
- exams are dated by their open and close times.

## 3. Cross-cutting safety rules for every branch

- **Migrations are additive.** New fields are nullable or have defaults, and old rows keep working with no backfill except where noted (B4 sets existing questions to `mcq`, already the default).
- **History reads the same.** Old attempts (no `AttemptQuestion` rows, MCQ only) are tested explicitly in B4, B5 and B6.
- **Answer keys never reach students.** Every exam serializer change gets a test asserting that `is_correct`, `accepted_answers` and `answer_guide` are absent from student responses.
- **Ownership stays the same.** Teacher actions check `_can_manage(user, exam.course)`; Master Admin actions use `IsMasterAdmin`; identity always comes from `request.user`.
- **Audit:** every Master Admin write calls `_record_admin_action`. Exam resets are recorded in `ExamReset`.
- **Secrets:** Google refresh tokens are encrypted at rest and never logged or returned by any endpoint.
- **Dark mode:** new screens use the existing tokens and classes; afterwards run `python scripts/build_dark_css.py` to pick up any new light colour classes.
- **Per branch:**
  - full backend suite (582 tests today) plus the new tests;
  - `makemigrations --check`;
  - `npm run build` in each touched app;
  - vitest in TeacherBuddy and EduGames;
  - a browser run on the local test stack (ports 8010 / 5273-5275, test accounts only).

## 4. What gets tested end to end in the browser

| Branch | Flow |
|---|---|
| B0 | Download the roster, see every existing student in it, add two rows, upload: "2 new", everyone else unchanged and still listed |
| B1 | Edit a student's section, check the roster row and the student's EduGames placement change together |
| B2 | Delete a department, create another with the same code, restore the first while renaming it |
| B3 | Upload a staff roster; a listed teacher is approved at once; an unlisted one lands in Pending applications |
| B4 | Create an exam with all three types; student sits it; teacher marks the long answer; the score appears for the student and in Risk |
| B5 | Upload a sheet with mixed types and marks; pattern 4 × (MCQ, 1 mark) + 1 × (long answer, 6 marks); two students get different papers, both totalling 10 marks |
| B6 | Student leaves full screen (flagged), teacher resets, student gets fresh questions and a new score |
| B7 | With a test Google account on the consent screen: connect, see the EduAI calendar appear with exams and deadlines, change an exam time and see it update, disconnect |

Not testable here without your setup: the real Google connection in B7. It needs the Calendar API enabled, the redirect URI registered and a test user on the consent screen. Until then B7 is verified with mocked Google responses. Exam full screen on phones is also not testable here.

## 5. Optional extra after B5: a reusable course question bank
A `BankQuestion` per classroom (same fields as `ExamQuestion`, plus topic and difficulty). "Add from bank" in the exam creator copies picked or random questions into the exam's pool. Copying keeps old attempts stable when the bank is edited later.
