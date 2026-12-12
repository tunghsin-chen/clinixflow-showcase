# ClinixFlow

**A clinical results-notification system, so clinicians stop chasing pathology and radiology results.**

> **Status: in development.** Final-year project, BEng Software Engineering, Queen's University Belfast (2026/27). Interim demo January 2027. The source code is private until the project is assessed. This repo shows the design and progress. Code is available to recruiters on request.

## The problem
On the wards, I saw doctors chasing test results by phone or by refreshing patient records again and again. Interviews with NHS doctors confirmed the same thing. ClinixFlow follows a test from request to result, and tells every doctor involved the moment the result is ready.

## How it works
**Request lifecycle:** Requested → In progress → Completed (or Cancelled)

1. **Clinician** finds the patient by NHS number and creates a request (Blood tests or Imaging, urgent or routine), optionally linking other doctors.
2. **Lab technician** sees it on a live worklist, urgent first, accepts it, fills in the result form and marks it complete.
3. **Every linked doctor** is notified in the app and by email. Doctors who are offline find it waiting as unread when they're back on duty.

## Built so far
- **Sign-up checked against a staff register.** Clinicians sign up with a GMC number and lab technicians with a lab ID, matched to their role. The name comes from the register, not from the user, and each ID can only be used once.
- **Email verification.** A 6-digit code that lasts 10 minutes and allows 5 attempts, with a 1-minute wait before a new code can be sent, and a welcome email on success.
- **Roles.** Clinician, lab technician and administrator, each with their own home page. The administrator can see every account. Deactivated accounts can't sign in, and their email and ID can't be used to sign up again.
- **Security.** bcrypt password hashing, JWT sign-in and a password policy.
- **Testing and CI.** 38 pytest tests on a separate test database. GitLab CI runs the backend tests against PostgreSQL and builds the frontend on every push.

## Designed, being built next
Flowcharts and wireframes are complete for:
- Patient lookup by NHS number and test requests from templates
- Live lab worklist with Blood and Imaging tabs
- Real-time result notifications (WebSockets), plus email
- Patient-safety rules: if a doctor edits a request after the lab has accepted it, the request stays locked until the lab technician acknowledges the change. Only doctors can remove themselves from a request, and completed requests become a permanent record.
- Admin deactivation and reactivation, with open requests handled safely
- Password reset

## Tech
React 18, TypeScript, Vite, Tailwind CSS, React Router · Python, FastAPI, SQLAlchemy, Alembic · PostgreSQL · Docker Compose (database, and Mailpit for local email) · pytest, GitLab CI · Figma (flowcharts and wireframes)

## Screenshots
*(Coming soon.)*

## About me
I'm Tung-Hsin Chen, a medically qualified (MBBS) software engineer. [LinkedIn](https://www.linkedin.com/in/chen-tung-hsin-231919264)
