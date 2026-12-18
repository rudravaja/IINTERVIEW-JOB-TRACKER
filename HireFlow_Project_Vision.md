# Project Vision: HireFlow (Mini Applicant Tracking System)

> A lightweight, role-based hiring workspace built on the **MERN stack** that helps small and mid-sized companies manage their hiring pipeline—from publishing a job opening to collecting resumes, running structured interviews, and extending offers.

---

## 1. Problem Statement
Growing teams often manage hiring across scattered emails, WhatsApp threads, and spreadsheets. As a result:
- Candidate resumes get lost or duplicated across inboxes.
- Recruiters lack a clear view of which stage each candidate is in.
- Interviewers arrive at calls without context, and feedback is inconsistent or delayed.
- Candidates rarely receive timely status updates.

## 2. Product Vision & Scope (15-Day MVP)
**HireFlow** centralizes the company-side hiring workflow into a single, fast web application with two distinct experiences:
1. **Public Careers Portal (`/jobs/:slug`)**: Unauthenticated pages where external candidates view open roles and submit applications with a PDF resume.
2. **Internal Hiring Dashboard (`/app/*`)**: Protected workspace where HR/Recruiters manage pipelines and Interviewers submit structured feedback.

### Explicitly Out of Scope (v1)
To ensure completion within **15 days**, the following are intentionally excluded from v1:
- Multi-company / SaaS billing (v1 is a single-company workspace)
- AI resume parsing or automated candidate ranking
- Calendar OAuth syncing (Google/Outlook)
- In-app video conferencing (uses external meeting links like Google Meet/Zoom)

---

## 3. Target Users & Roles (RBAC)

| Role | Access Level & Responsibilities |
| :--- | :--- |
| **Admin** | Full access: manage team members, create/edit/close jobs, move candidates across stages, schedule interviews, view all feedback, and view analytics. |
| **Recruiter** | Hiring access: create/edit jobs, view all candidates, move pipeline stages, schedule interviews, and send status emails. Cannot manage Admin users. |
| **Interviewer** | Restricted access: view *only* candidates assigned to them, preview resumes, and submit structured interview scorecards. Cannot change pipeline stages or create jobs. |
| **Candidate (External)** | Unauthenticated access to public job listings and the application submission form (`/jobs/:slug`). |

---

## 4. Tech Stack (MERN)

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React (Vite) + Tailwind CSS | Fast, responsive SPA with utility-first styling |
| **Routing & State** | React Router v6 + TanStack Query | Client routing, API caching, optimistic UI updates |
| **Drag & Drop** | `@dnd-kit/core` | Accessible Kanban board stage transitions |
| **Backend** | Node.js + Express.js | REST API, RBAC middleware, validation |
| **Database** | MongoDB + Mongoose | Document storage with indexed queries |
| **Auth** | JWT (HTTP-only cookies) + `bcryptjs` | Secure authentication & password hashing |
| **File Storage** | Multer + Cloudinary (or S3/local dev) | Secure PDF resume upload & inline preview |
| **Validation** | Zod | Strict request payload validation on backend & frontend |

| **Deployment** | Vercel (Frontend) + Render/Coolify (API) + MongoDB Atlas | Live production hosting |

---

## 5. Core Features (MVP Breakdown)

### A. Job Management
- Create, edit, archive, and publish job openings (`title`, `department`, `location`, `employmentType`, `salaryRange`, `description`, `status`).
- Auto-generated unique `slug` for shareable public application links.

### B. Public Application Form
- Clean public page displaying job details and an application form (`fullName`, `email`, `phone`, `linkedIn/portfolio`, `coverNote`, `resume PDF`).
- Server-side validation for PDF-only MIME type and max file size (e.g., 5 MB).
- Duplicate prevention (same email cannot apply twice to the same job).

### C. Candidate Pipeline (Kanban Board)
- Stages: `Applied` → `Screening` → `Interview` → `Offer` → `Hired` / `Rejected`.
- Drag-and-drop stage updates with persisted state in MongoDB.
- Search by name/email and filter by job role, stage, or date applied.
- **Candidate Detail Drawer**: View contact info, inline PDF resume preview, activity timeline, and interview feedback.

### D. Interview Scheduling & Scorecards
- Assign an internal `interviewer` to a candidate with `roundName`, `scheduledAt`, and `meetingLink`.
- Interviewers see an **"Assigned to Me"** queue.
- Structured scorecard form: rating (`1–5`), recommendation (`Strong Hire`, `Hire`, `Hold`, `No Hire`), and written notes.


### F. Dashboard Metrics
- Top-level KPI cards: *Open Roles*, *Total Candidates*, *Interviews This Week*, and *Offers Extended*.
- Simple breakdown chart of candidates per stage.

---

## 6. MongoDB Schema Design (Mongoose Collections)

### `users`
- `_id`, `name`, `email` (unique), `passwordHash`, `role` (`admin` | `recruiter` | `interviewer`), `isActive`, `createdAt`, `updatedAt`

### `jobs`
- `_id`, `title`, `slug` (unique, indexed), `department`, `location`, `employmentType`, `salaryRange`, `description`, `status` (`open` | `closed`), `createdBy` (ref: `User`), `createdAt`, `updatedAt`

### `candidates`
- `_id`, `jobId` (ref: `Job`, indexed), `fullName`, `email` (indexed), `phone`, `portfolioUrl`, `resumeUrl`, `resumePublicId`, `stage` (`applied` | `screening` | `interview` | `offer` | `hired` | `rejected`), `coverNote`, `appliedAt`, `updatedAt`
- Compound unique index: `{ jobId: 1, email: 1 }`

### `interviews`
- `_id`, `candidateId` (ref: `Candidate`), `jobId` (ref: `Job`), `interviewerId` (ref: `User`), `roundName`, `scheduledAt`, `meetingLink`, `status` (`scheduled` | `completed` | `cancelled`), `createdBy` (ref: `User`)

### `feedback`
- `_id`, `interviewId` (ref: `Interview`, unique), `candidateId` (ref: `Candidate`), `interviewerId` (ref: `User`), `rating` (1–5), `recommendation` (`strong_hire` | `hire` | `hold` | `no_hire`), `notes`, `submittedAt`

### `activity_logs`
- `_id`, `candidateId` (ref: `Candidate`, indexed), `actorId` (ref: `User`), `action` (e.g., `STAGE_CHANGED`, `INTERVIEW_SCHEDULED`), `metadata` (Mixed: `{ from, to }`), `createdAt`

---

## 7. Key API Endpoints (REST)

### Auth
- `POST /api/auth/login` — Authenticate user & set HTTP-only JWT cookie
- `POST /api/auth/logout` — Clear auth cookie
- `GET /api/auth/me` — Return current authenticated user
- `POST /api/users` — *(Admin)* Invite/create recruiter or interviewer

### Public
- `GET /api/public/jobs` — List all open roles
- `GET /api/public/jobs/:slug` — Fetch single open role details
- `POST /api/public/jobs/:slug/apply` — Submit application (`multipart/form-data`)

### Jobs (Protected: Admin/Recruiter)
- `GET /api/jobs` — List all jobs with candidate counts
- `POST /api/jobs` — Create job
- `PATCH /api/jobs/:id` — Update job or toggle open/closed
- `DELETE /api/jobs/:id` — Archive/delete job

### Candidates (Protected)
- `GET /api/candidates` — List/filter candidates (scoped to assigned roles for `interviewer`)
- `GET /api/candidates/:id` — Candidate details, resume URL, interviews, feedback, and activity log
- `PATCH /api/candidates/:id/stage` — *(Admin/Recruiter)* Move stage & log activity

### Interviews & Feedback
- `GET /api/interviews` — List scheduled interviews
- `POST /api/interviews` — *(Admin/Recruiter)* Schedule interview & send email
- `POST /api/interviews/:id/feedback` — *(Assigned Interviewer)* Submit scorecard

### Dashboard
- `GET /api/dashboard/stats` — KPI counts & pipeline breakdown

---

## 8. 15-Day Execution Plan

| Days | Milestone | Key Deliverables |
| :--- | :--- | :--- |
| **1–2** | Foundation & Auth | Monorepo/folder setup, MongoDB connection, Mongoose schemas, auth endpoints, RBAC middleware, seed script. |
| **3–5** | Jobs & Public Portal | Admin job CRUD API & UI, public `/jobs/:slug` page, Multer + Cloudinary PDF upload, duplicate application check. |
| **6–9** | Kanban Pipeline | `@dnd-kit` Kanban board, stage update API, candidate detail drawer, inline PDF preview, search/filter bar. |
| **10–12** | Interviews & Feedback | Schedule interview modal, interviewer assignment, "Assigned to Me" view, feedback scorecard form. |
| **13–14** | Emails, Logs & Metrics | Activity timeline, Nodemailer/Resend email triggers, top KPI dashboard cards, responsive polish. |
| **15** | Deploy & Portfolio | Deploy backend & frontend, configure env vars, add demo login buttons (`Admin`, `Recruiter`, `Interviewer`), finalize README. |

---

## 9. Success Criteria & Definition of Done
- [ ] All 3 internal roles (`admin`, `recruiter`, `interviewer`) enforce proper backend RBAC (tested via Postman/API).
- [ ] An external user can apply via a public link and upload a PDF resume.
- [ ] Moving a candidate on the Kanban board persists across reloads and records an `activity_logs` entry.
- [ ] Interviewers can submit a scorecard that becomes immediately visible to Admins/Recruiters.
- [ ] Live deployment works with zero critical console/API errors and includes seeded demo accounts.