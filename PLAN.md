# English Progress Tracker — Plan & Spec

**For:** A teacher tracking young learners' progress in English
**Users:** Teacher (full access) + Students (log in, see their own progress)
**Audience:** Kids / young learners — simple scale, motivating, gamified
**Status:** Planning (no code yet)

---

## 1. Goals

1. Make **logging a lesson fast** for the teacher (the thing done most often).
2. Give each student a **clear, motivating picture** of their own progress.
3. Keep the whole thing **simple enough for a child** to understand at a glance.

Non-goals (for v1): payments, scheduling/calendar sync, video lessons, messaging.

---

## 2. The two experiences

### Teacher view
- **Dashboard** — all students at a glance: who's improving, who's behind on homework, recent activity.
- **Student roster** — add/edit students, set their level and goals.
- **Log a lesson** — the core daily action. Fast form: pick student(s), date, topic, skill ratings, homework, note.
- **Assessments** — record quiz/test scores and mark milestones.
- **Reports** — per-student progress over time (charts), exportable/shareable.

### Student view (kid-friendly)
- **My progress** — big, colorful: my level, my stars/points, my streak.
- **Badges** — what I've earned (e.g. "5 lessons in a row", "Vocabulary Star").
- **My homework** — what's due, mark as done.
- **My lessons** — simple history of what we did.

---

## 3. What we track (the data model)

A simple level scale fit for kids — e.g. **🌱 Beginner → 🌿 Growing → 🌳 Confident → ⭐ Star** (or map to Cambridge Young Learners: Starters / Movers / Flyers). Configurable.

Six skill strands, each rated **1–5 stars**:
- Reading 📖
- Writing ✏️
- Listening 👂
- Speaking 🗣️
- Vocabulary 🔤
- Grammar 🧩

### Entities
| Entity | Key fields |
|---|---|
| **Teacher** | name, email, password (login) |
| **Student** | name, login (username/PIN), level, start date, goals, avatar |
| **Lesson** | date, student(s), topic, per-skill star ratings (optional), note, fun-rating |
| **Homework** | description, assigned date, due date, status (todo/done) |
| **Assessment** | name, date, score, max score, type (quiz/test/milestone) |
| **Badge** | name, icon, rule (e.g. "attend 5 lessons"), earned date |
| **Points/Streak** | running total, current streak — drives gamification |
| **Resource** | title, type (file/link/quiz), skill tag, level tag, the file or URL or quiz content |
| **Assignment** | resource → who (student / group / level), assigned date, due date, status per student |
| **Quiz** | questions (multiple-choice / fill-in / matching), answers, auto-scored |

---

## 4. Gamification (key for kids)

- **Points/Stars** awarded per lesson, completed homework, good assessment.
- **Streaks** — consecutive lessons/weeks attended.
- **Badges** — automatic milestones (first lesson, 10 lessons, vocab milestone, perfect homework week).
- **Level-up moments** — a celebratory screen when a student moves up a level.
- Keep it positive: progress shown as growth, never as "failing".

---

## 4b. Practice resources (how you hand out material)

A reusable **Resource Library** so you build material once and assign it many times. Three resource types:

- **Links** 🔗 — YouTube, online games, Quizlet, Google Docs. Just stores a URL. (Simplest; ship first.)
- **Files** 📄 — PDF worksheets, images you upload. Kids download/view. (Needs file storage — Supabase Storage handles this.)
- **Built-in quizzes/flashcards** 🧠 — practice happens inside the app, auto-scored, feeds points/badges. (Most engaging for kids; biggest to build — later phase.)

**Tagging:** every resource is tagged by **skill** (Reading…Grammar) and **level** (🌱→⭐), so the library stays browsable as it grows.

**Assignment is flexible (you said you do a mix):**
- To **one student** — tailored practice, often attached right from the lesson-log/homework form.
- To a **whole group or level** — hand the same worksheet to a class in one action.
- Each student gets their own **status** (todo / done) and, for quizzes, their own **score**.

**Student side:** assigned resources show up under "My homework / My practice" — kid clicks the link, opens the file, or plays the quiz; completing it can award points.

### Adaptive curriculum from uploaded resources (planned)
Once you've uploaded/tagged a body of resources, the app can **auto-assemble a curriculum view** instead of a flat list:
- Group resources into a **learning path** by level (🌱→⭐) and skill, so each student sees an ordered set of "units."
- Drive the curriculum UI **off your tags** — the units, ordering, and what shows for a given student adapt to which resources exist and which the student has completed.
- Surface "next up" suggestions: the next untouched resource at the student's level/weak skill.

This is a later phase (needs the resource library populated first), but the data model above (Resource tags + per-student Assignment status) is designed so it can be layered on without rework.

### Built-in quizzing system (in prototype)
A dedicated **Quizzes hub** (own nav): create a quiz, build its questions, set options, assign it to the student. Question types: **multiple-choice, true/false, multi-select, fill-in-the-blank, matching pairs, reorder-the-words**. Per-quiz **settings**: pass mark, shuffle order, optional countdown timer, and how many tries before the answer is revealed. A quiz can also be set to **Flashcards format** (front = word, back = meaning) — a flip-card study deck instead of the Q&A player; vocabulary quizzes default to flashcards. The student answers in the browser with instant feedback + explanation-after-misses; scores auto-save and an assigned quiz ticks its homework done. Teacher sees results on the student page.

**Authoring speed:**
- **⚡ Quick add (built)** — paste many questions at once, one per line (`Prompt | option | *correct` for MC, `Prompt = answer` for fill-in).
- **🤖 AI generate (planned, real build)** — give a topic or paste a text/worksheet and Claude writes the questions. Needs the hosted build (server-side Anthropic API call so the key isn't exposed in the browser). Could also auto-tag by skill/level.

### Student login + progress tracker (in prototype)
Students log in with a **special ID + PIN** (set/auto-generated per student, shown to the teacher). The login **persists** (saved session) so they stay logged in and their progress is kept. A **progress-over-time tracker** charts average skill level across lessons (line chart) plus a per-skill then→now comparison, on both the teacher's student page and the student's "My Progress". *(Note: real cross-device login still needs the hosted build — this session is per-browser.)*

### Goal tracker (in prototype)
Each student has **goals** with auto-filling progress bars — motivating targets like "Earn 100 points", "Reach ⭐ speaking", "Complete 10 lessons", or a custom goal the teacher ticks up manually. Lives in the student's Homework & Practice Zone; teacher manages them from the student page.

---

## 5. Screens (v1)

**Teacher**
1. Login
2. Dashboard
3. Student list → Add/Edit student
4. Log lesson (fast form)
5. Student detail (progress charts, lesson history, homework, assessments)
6. Reports / export

6b. Resource Library (browse/add/tag resources; assign to student/group/level)

**Student**
7. Login (simple — username + PIN)
8. My progress home (level, points, streak, badges)
9. My homework / My practice (assigned resources — links, files, quizzes)
10. My lessons history

---

## 6. Suggested tech (when we build)

Optimized for: solo maintainer, persistent data, accessible from anywhere, low cost.

- **Frontend:** React + Vite, with a component library (e.g. shadcn/ui or Mantine) for fast, clean kid-friendly UI. Charts via Recharts.
- **Backend + DB + Auth:** **Supabase** (Postgres + built-in auth + row-level security) — minimizes backend code, handles student/teacher logins, and scales free for small use.
- **Hosting:** Vercel (frontend) + Supabase (data). Both have free tiers.
- **Why this stack:** almost no server code to maintain, real logins out of the box, data persists and is reachable from any device, near-zero cost at your scale.

> Alternative if you'd rather avoid any external service: a single Next.js app with SQLite — fully self-contained, but you'd manage hosting/auth yourself.

---

## 7. Build phases

**Phase 1 — Foundation**
- Project setup, database schema, teacher login.
- Student roster (add/edit/list).

**Phase 2 — Core loop (most value)**
- Log-a-lesson form.
- Student detail page with lesson history + progress charts.

**Phase 3 — Students log in + resources (links & files)**
- Simple student login (username + PIN).
- Kid-friendly "My progress" page.
- Homework: assign (teacher) + mark done (student).
- **Resource Library:** add link/file resources, tag by skill/level, assign to student/group/level.

**Phase 4 — Gamification + built-in quizzes**
- Points, streaks, badges, level-up celebration.
- Built-in quizzes/flashcards (auto-scored, feed points/badges).

**Phase 5 — Reports & polish**
- Assessments, exportable/shareable progress report, dashboard insights.

---

## 8. Open questions to refine later

1. Login style for kids — username + PIN (simple) vs. parent-managed email?
2. Level scale — your own (🌱→⭐) or a standard like Cambridge Starters/Movers/Flyers?
3. Should parents get a read-only view or PDF report? (Could add in Phase 5.)
4. Group lessons — do you log one lesson for many students at once?
5. Language of the interface — English only, or also your students' first language?
