# SmartAttendance

SmartAttendance is a QR attendance app for courses. Teachers create courses, enroll students, run attendance sessions, and download Excel reports. Students can join eligible courses, scan a live QR code to mark attendance, and view their attendance history.

## Project at a glance

| Folder | What it does |
|---|---|
| [frontend/](frontend/) | The React website that teachers and students see in their browser. |
| [backend/](backend/) | The Python FastAPI server that checks requests and saves or reads data. |

The browser sends requests to the backend through an API. For example, when a student scans a QR code, the frontend sends the code and the student's location to the backend. The backend decides whether to save the attendance and sends the result back to the screen.

## Frontend

Most of the website code is in [frontend/src/](frontend/src/). The browser loads `index.html`, then `main.jsx` starts React and `App.jsx` chooses which screen to show.

| File or folder | What it does |
|---|---|
| [index.html](frontend/index.html) | Provides the page and the place where React displays the app. |
| [src/main.jsx](frontend/src/main.jsx) | Loads the global styles and starts React. |
| [src/App.jsx](frontend/src/App.jsx) | Connects browser paths to screens and sends signed-in users to pages for their role. |
| [src/Login.jsx](frontend/src/Login.jsx) | Shows the login and signup forms and saves login details in the browser after a successful sign-in. |
| [src/Layout.jsx](frontend/src/Layout.jsx) | Shows the shared header, student navigation, and logout button. |
| [src/Teacher.jsx](frontend/src/Teacher.jsx) | Runs the teacher dashboard at `/teacher`. Handles course setup, enrollment, live QR codes, attendance reports, and Excel downloads. |
| [src/Student.jsx](frontend/src/Student.jsx) | Runs the scanner at `/student/attendance` and the course list at `/student/courses`. Handles academic profile updates, enrollment, and attendance submission. |
| [src/StudentAttendanceHistory.jsx](frontend/src/StudentAttendanceHistory.jsx) | Shows attended sessions, conducted sessions, and attendance percentages by course at `/student/history`. |
| [src/api.js](frontend/src/api.js) | Sends requests to the backend, attaches the login token, and helps turn API errors into messages for the user. |
| [src/academic.js](frontend/src/academic.js) | Lists the academic years and branches used in forms. |
| [src/index.css](frontend/src/index.css) | Controls the website's layout, colors, and appearance on different screen sizes. |
| [src/assets/campus-courtyard.webp](frontend/src/assets/campus-courtyard.webp) | Background image for the login screen, loaded by the stylesheet. |
| [src/assets/hero.png](frontend/src/assets/hero.png) | Image asset with no reference in the current frontend. |
| [src/assets/react.svg](frontend/src/assets/react.svg) | React logo from the starter template. |
| [src/assets/vite.svg](frontend/src/assets/vite.svg) | Vite logo from the starter template. |
| [public/favicon.svg](frontend/public/favicon.svg) | App icon shown in the browser tab. |
| [public/icons.svg](frontend/public/icons.svg) | SVG icon sheet in the public assets folder. |
| [package.json](frontend/package.json) | Lists the frontend packages and commands for starting, building, linting, and previewing the site. |
| [package-lock.json](frontend/package-lock.json) | Records exact package versions for repeatable installs with `npm ci`. |
| [vite.config.js](frontend/vite.config.js) | Configures the development server and forwards local `/api` requests to the backend. |
| [.env.example](frontend/.env.example) | Shows how to set `VITE_API_URL`, the address the frontend uses to send API requests. |
| [vercel.json](frontend/vercel.json) | Lets direct links open React pages on Vercel and configures the browser's camera and location permissions policy. |
| [.oxlintrc.json](frontend/.oxlintrc.json) | Sets code-checking rules, including rules for React hooks. |
| [.gitignore](frontend/.gitignore) | Tells Git which frontend files to ignore. |
| [README.md](frontend/README.md) | Includes instructions for opening the development site on a phone. |

## Backend

| File | What it does |
|---|---|
| [main.py](backend/main.py) | Starts the FastAPI app and handles API requests. It contains the rules for registration, courses, enrollment, QR sessions, location checks, attendance history, and Excel exports. |
| [security.py](backend/security.py) | Hashes passwords, checks teacher signup codes, creates login and QR tokens, and checks whether a request comes from the correct role. |
| [models.py](backend/models.py) | Defines the tables for users, courses, enrollments, sessions, and attendance marks. |
| [database.py](backend/database.py) | Connects the API to the database. Local development uses SQLite by default, and production uses PostgreSQL. |
| [requirements.txt](backend/requirements.txt) | Lists the Python packages needed to run the backend. |
| [.env.example](backend/.env.example) | Shows settings such as the database address and the website address that can call the API. |
| [README.md](backend/README.md) | Explains the backend routes, helper functions, database models, and settings in more detail. |

### Features in main.py

| Feature | What the server does |
|---|---|
| Accounts | Registers users, checks passwords at login, and returns the saved role. The `users.role` column holds `TEACHER` or `STUDENT`. |
| Courses and enrollment | Checks course ownership for teachers and matches students to courses by academic year and branch. Saves each student's roll number when they enroll. |
| Live attendance | Saves the classroom location, gives the teacher a short-lived QR token, and closes the session when the teacher ends it. |
| Attendance checks | Verifies the QR and student role, checks the session and enrollment, applies the location limit with an allowance for device accuracy, and saves one mark per student per session. |
| Reports and export | Builds course reports, teacher performance summaries, and student attendance history. Generates an Excel download for an individual session. |
| Startup and health | Creates missing tables, applies schema updates, and checks database connectivity at `/healthz`. |

### Tables in models.py

The app uses one database at a time with five tables. The `id` column identifies each row.

| Table | Columns | Purpose |
|---|---|---|
| `users` | `id`, `name`, `email`, `password`, `role`, `academic_year`, `branch` | Stores teacher and student accounts. `password` holds a hash. |
| `courses` | `id`, `teacher_id`, `name`, `subject`, `academic_year`, `branch`, `section`, `term`, `created_at` | Stores courses and links each course to its teacher. |
| `enrollments` | `id`, `course_id`, `student_id`, `roll_number`, `enrolled_at` | Links students to the courses they join and stores their course roll numbers. |
| `sessions` | `id`, `teacher_id`, `course_id`, `title`, `started_at`, `active`, `lat`, `lng`, `accuracy`, `radius` | Stores each attendance session, its open status, classroom coordinates, and radius. |
| `attendance` | `id`, `session_id`, `student_id`, `marked_at`, `distance` | Stores each successful attendance mark, its time, and the recorded distance. |

## Follow one attendance request

1. A teacher starts a course session in `Teacher.jsx`. The backend saves the session's location and radius. The teacher's screen requests short-lived tokens and displays them as QR codes.
2. A student scans the code in `Student.jsx` and shares their location. The page uses `api.js` to send the QR token and location to `POST /api/student/attendance`.
3. The `mark_attendance` function in `main.py` checks the student's login, QR token, open session, course eligibility, distance, and whether the student already marked attendance.
4. If the checks pass, the backend saves the mark and the student sees a confirmation. The teacher can view the saved mark or download the session's Excel report.

## Run locally

Use Python 3.14 and Node.js 22. From the repository root, open one terminal for the FastAPI backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

The API runs at `http://127.0.0.1:8000`. Open `/healthz` to check database connectivity. Local development creates `backend/attendance.db` on first start if the file is missing.

In a second terminal, start the Vite frontend:

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. Vite proxies API calls to the local backend. For camera and location testing on a phone, use the deployed HTTPS site.

## Deploy

Follow the [deployment guide](DEPLOYMENT.md) to deploy the frontend to Vercel, the backend to Render, and the database to Supabase. The guide covers environment variables, database setup, and testing the full attendance flow.
