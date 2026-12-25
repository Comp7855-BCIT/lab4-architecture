# Lab 4 — Architecture Practices and Sprint 1 Planning (Lecture Notes)

_Adapted from the 2026 Notion Lab 4 page and the printed Lab 4 worksheet
(`Lab-04-Demo-System-Architecture.docx` / `README.md`). The old Notion page had
stale schedule details (SQLite/PostgreSQL) and is superseded by this 2027
version._

## Sprint 1 Goal: Build a "Walking Skeleton"

A walking skeleton is the smallest possible implementation that:

- Connects all major components
- Proves the architecture works
- Demonstrates end-to-end communication

**Example walking skeleton for a chat app:**

- A login page that sends credentials to the server
- The server validates them and returns a success message
- The client displays "Login Successful"

_It doesn't need to be pretty. It needs to be connected._

## What You Will Demo in Week 6 (Sprint 1 Demo)

1. **Working prototype**
   - Client and server communicate.
   - At least one feature works end to end.
2. **Architecture documentation**
   - Context diagram
   - Component diagram
   - Pattern justification
3. **Sprint evidence**
   - Completed tasks in the issue tracker
   - Commit history showing progress

**Success criteria:**

| Criteria | Description |
|---|---|
| Connection | Client can send a request to the server |
| Response | Server returns meaningful data |
| Storage | Data persists in a database (Firestore or an in-memory stand-in for Sprint 1) |
| Diagrams | Architecture is documented |
| Tasks | Work is tracked, with clear ownership |

_Focus on proving your architecture works before adding features._

## From Vague Tasks to SMART Tasks

**The problem with vague tasks:**

- "Work on backend" — what specifically?
- "Fix bugs" — which bugs? How will you know when it is done?
- "Research stuff" — what stuff? For how long?

**The SMART framework:**

| Letter | Meaning | Question to ask |
|---|---|---|
| **S** | Specific | What exactly will you do? |
| **M** | Measurable | How will you know it's done? |
| **A** | Achievable | Can you realistically finish this? |
| **R** | Relevant | Does this support the sprint goal? |
| **T** | Time-bound | When will you finish? |

**Task evolution example:**

| Version | Task description |
|---|---|
| Bad | "Do the backend" |
| Better | "Set up the Python server" |
| Good | "Create a Flask app with a `/health` endpoint" |
| SMART | "Create a Flask app with a `/api/health` endpoint that returns `{'status': 'ok'}`; test with curl. Estimate: 2 hours." |

_A SMART task can be completed by someone who wasn't in the planning meeting._

**Sprint 1 task examples (adapted to the 2027 stack):**

| ID | Task description | Est. |
|---|---|---:|
| T1 | Create the GitHub repo with README, `.gitignore`, and folder structure (`src/`, `docs/`, `tests/`) | 1h |
| T2 | Draw a context diagram in Mermaid and save it to `docs/architecture.md` | 1h |
| T3 | Draw a component diagram in Mermaid and add it to `docs/architecture.md` | 1h |
| T4 | Create a Flask app with `/api/health` returning JSON `{"status": "ok"}` | 2h |
| T5 | Create an HTML page with a button that calls `/api/health` and displays the response | 2h |
| T6 | Configure Firebase/Firestore and store one test document from a Python script (or use an in-memory store for Sprint 1) | 2h |
| T7 | Write the 200–300 word pattern justification for the Lab 4 submission | 1h |

**Estimation guidelines:**

| Size | Hours | Example |
|---|---|---|
| Small | 1–2 | Setup task, simple diagram |
| Medium | 2–4 | Single endpoint, basic UI |
| Large | 4–8 | Complex feature, integration |
| Too big | 8+ | Break it down! |

_If a task takes more than 8 hours, split it into smaller tasks._

**Your task:** transform these vague tasks into SMART tasks.

| Vague task | Your SMART version |
|---|---|
| "Set up the database" | e.g., "Create a Firebase project with Firestore enabled, add a test collection, write one document from a Python script using the Admin SDK, and verify it in the console. Est: 2h" |
| "Work on the UI" | |
| "Do authentication" | |
| "Test the API" | |

**SMART checklist for each task:**

- [ ] Specific action verb (create, implement, write, configure)
- [ ] Clear deliverable (file, endpoint, collection, document)
- [ ] Verification method (how to test it works)
- [ ] Time estimate in hours

## Activity: Create Your Sprint 1 Backlog

1. **Define your Sprint 1 goal** in one sentence, e.g. "Establish the
   client-server architecture and demonstrate a user registration flow."
2. **List 5–7 SMART tasks:**

| ID | Task description | Est. | Owner |
|---|---|---|---:|
| T1 | | | |
| T2 | | | |
| T3 | | | |
| T4 | | | |
| T5 | | | |

**Guidelines:**

- Total hours should be realistic for two weeks (~10–15 hours per person).
- Each team member should own at least two tasks.
- Include at least one architecture documentation task.

## Lab 4 Deliverable (Due end of Week 4)

Submit a PDF document and update your GitHub repository. The document must
include:

1. **Context diagram** (Mermaid or equivalent): your system in the center, all
   external actors/systems, and labeled data flows.
2. **Component diagram**: major components/services, dependencies between them,
   and data stores identified.
3. **Pattern justification** (200–300 words): which pattern you chose, why it
   fits your project, and what trade-offs you accept.
4. **Trade-off analysis table:** at least two alternatives considered, pros and
   cons of each, and the reasoning for your choice.
5. **Sprint 1 plan:** sprint goal, 5–7 SMART tasks with estimates, and an owner
   assigned to each task.

**Repository updates:**

- `README.md` with an architecture overview
- `docs/` folder with diagrams
- Issue/board items created for each task

## Key Takeaway

Good architecture is about making **informed decisions** and **documenting your
reasoning** so others (and future you) can understand why the system is built
this way.

**Next week:** REST APIs and Flask. **Week 6:** Firestore persistence and the
Sprint 1 Demo (show your walking skeleton).
