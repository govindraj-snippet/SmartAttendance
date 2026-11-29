# SmartAttendance backend guide

The backend is the Python server that receives requests from the frontend. It checks who is making the request, applies rules such as course eligibility and attendance range, and reads or saves records.

| File | Purpose |
|---|---|
| [main.py](main.py) | Defines the FastAPI app, validates requests, and runs the attendance and course workflows. |
| [security.py](security.py) | Handles passwords, teacher signup codes, login tokens, QR tokens, and role checks. |
| [models.py](models.py) | Describes the tables and how their records connect. |
| [database.py](database.py) | Configures the database connection and opens a database session for each request that needs one. |
| [requirements.txt](requirements.txt) | Lists the Python packages and versions to install. |
| [.env.example](.env.example) | Lists the settings the backend reads from its environment. |

`.venv/` and `venv/` are local Python environments. `__pycache__/` holds generated Python files. The default local database file, `attendance.db`, is created when you run the backend from this folder.

## main.py

### Imports to remember

| Import | Why it matters |
|---|---|
| `FastAPI, Depends, HTTPException, Query, Request` | Create the app, inject common checks and resources, return HTTP errors, and validate URL query parameters. |
| `CORSMiddleware` | Allows the configured frontend origins to call the API from a browser. |
| `JSONResponse, StreamingResponse` | Return structured errors and send the Excel file. |
| `BaseModel, EmailStr, Field` | Define request bodies, validate input, and map JSON names such as `courseId` to Python attributes such as `course_id`. |
| `Session, and_, func, inspect` | Type database sessions, combine SQL conditions, count records, and inspect the existing database schema. |
| `IntegrityError, SQLAlchemyError` | Handle database constraint violations and readiness failures. |
| `Workbook, io.BytesIO, timedelta` | Build an Excel workbook in memory and adjust exported times by the browser's UTC offset. |
| `jwt, math, os, urlsplit, asynccontextmanager, Literal` | Catch token errors, calculate distance, read settings, validate origins, manage app startup and shutdown, and restrict role values. |
| Imports from `database`, `models`, and `security` | Connect API routes to the database tables and security checks. |

### App setup and helper functions

| Function | What it does |
|---|---|
| `auto_migrate(conn)` | Checks existing tables and adds missing columns and indexes for academic details, session location, course links, and recorded distance. |
| `lifespan(app)` | Creates missing tables and runs schema updates before the app serves requests. On PostgreSQL it takes a transaction lock to coordinate overlapping startups. It disposes of the database engine on shutdown. |
| `http_error(request, exc)` | Turns an HTTP exception into a JSON body such as `{"error": "Session closed"}` and preserves the status code. |
| `distance_m(lat1, lng1, lat2, lng2)` | Uses the Haversine formula to calculate the distance in metres between two GPS points. |
| `owned_session(db, session_id, teacher)` | Loads a session and checks that the signed-in teacher owns it. |
| `session_rows(db, session_id)` | Fetches the saved attendance marks for one session. |
| `owned_course(db, course_id, teacher)` | Loads a course and checks that the signed-in teacher owns it. |
| `teacher_branch(teacher)` | Normalizes the branch and requires the teacher to have a valid branch before using course operations that need it. |

`BRANCHES` defines the accepted branch codes. The app reads `FRONTEND_ORIGIN` for browser access and requires configured HTTPS origins in production.

### Request models

| Model | What the frontend sends |
|---|---|
| `RegisterReq` | Name, email, password, and role. Students supply `year` and `branch`. Teachers supply `branch` and a `teacherCode` when the signup code is configured. |
| `LoginReq` | Email and password. |
| `StudentProfileReq` | Academic `year` from 1 to 4 and `branch`. |
| `TeacherProfileReq` | `branch`. |
| `CourseReq` | Course name, subject, `year`, and optional section and term. The handler gets the branch from the teacher's profile. |
| `EnrollmentReq` | The student's `studentEmail` and `rollNumber`. |
| `SelfEnrollmentReq` | `rollNumber`. The backend gets the student identity from the login token. |
| `SessionReq` | Title, `courseId`, latitude, longitude, accuracy, and radius. Starting a session requires both coordinates. The request defaults to a 200 m radius and accepts 10–10,000 m. |
| `UpdateSessionReq` | The new radius in metres, from 10 to 10,000. |
| `MarkReq` | `qrToken` and the student's latitude, longitude, and reported location accuracy in metres. |

### Public routes

| Function and route | What it does |
|---|---|
| `health` · `GET /` | Returns a basic server status. |
| `readiness` · `GET /healthz` | Runs `SELECT 1` to check database access and returns 503 if the database check fails. |
| `register` · `POST /api/auth/register` | Normalizes the email and branch, checks profile fields and duplicate email, hashes the password, and saves the user. |
| `login` · `POST /api/auth/login` | Checks the email and password, then returns a login token, role, and name. |

### Teacher routes

All paths in this table start with `/api/teacher`.

| Function and route | What it does |
|---|---|
| `teacher_profile` · `GET /profile` | Returns the current branch, available branches, and profile completion status. |
| `update_teacher_profile` · `PUT /profile` | Validates and saves the teacher's branch. |
| `my_courses` · `GET /courses` | Lists the teacher's courses with enrollment counts. |
| `create_course` · `POST /courses` | Creates a course under the signed-in teacher and uses their branch. |
| `update_course` · `PATCH /courses/{course_id}` | Updates course details after checking ownership. |
| `course_report` · `GET /courses/{course_id}` | Returns the roster, each eligible session, and present, absent, and percentage totals. It includes sessions that are still active. |
| `attendance_performance` · `GET /attendance-performance` | Returns attendance totals and session records across the teacher's courses using closed sessions. |
| `enroll_student` · `POST /courses/{course_id}/enrollments` | Finds a student by email, checks year and branch eligibility, and saves their roll number for the course. |
| `start_session` · `POST /sessions` | Confirms course ownership, closes the teacher's existing active sessions as part of starting a new one, and saves the new session's location and radius. |
| `update_session` · `PATCH /sessions/{session_id}` | Changes the session radius. |
| `my_sessions` · `GET /sessions` | Lists up to 50 recent sessions with their attendance counts. |
| `get_qr` · `GET /sessions/{session_id}/qr` | Issues a short-lived token for an active session. The frontend displays it as a QR code. |
| `end_session` · `POST /sessions/{session_id}/end` | Sets `active` to false so further scans cannot mark attendance. |
| `list_attendance` · `GET /sessions/{session_id}/attendance` | Returns students with saved marks, including names, emails, times, distances, and roll numbers where available. |
| `export_excel` · `GET /sessions/{session_id}/export` | Downloads an Excel sheet. Course sessions include eligible students with Present or Absent status. Older sessions without a course include saved marks. The optional `tz` parameter shifts times by minutes east of UTC. |

### Student routes

All paths in this table start with `/api/student`.

| Function and route | What it does |
|---|---|
| `student_course_options` · `GET /courses/options` | Lists year and branch combinations that have courses. |
| `student_profile` · `GET /profile` | Returns the student's academic details, available branches, and profile completion status. |
| `update_student_profile` · `PUT /profile` | Validates and saves the student's academic year and branch. |
| `student_courses` · `GET /courses` | Lists courses matching the student's registered year and branch, with teacher names and enrollment status. |
| `student_attendance_history` · `GET /attendance/history` | Shows conducted and attended session counts per enrolled course. It uses closed sessions from the student's enrollment date onward and returns a null percentage if none qualify. |
| `self_enroll_student` · `POST /courses/{course_id}/enrollments` | Checks year and branch, then saves the student's roll number if both the enrollment and the roll number are available for the course. |
| `mark_attendance` · `POST /attendance` | Checks the QR, active session, course eligibility, duplicate attendance, and location. Saves the mark and returns a message and distance. |

### Important code to remember

Dependencies run before the route logic. This route requires a teacher and checks the teacher owns the session.

```python
@app.get("/api/teacher/sessions/{session_id}/qr")
def get_qr(session_id: int, db: Session = Depends(get_db),
           teacher: User = Depends(require_role("TEACHER"))):
    s = owned_session(db, session_id, teacher)
    if not s.active:
        raise HTTPException(410, "Session ended")
    return {"token": qr_token(session_id)}
```

The location check adds an allowance for reported device accuracy. For a 200 m configured radius and a 200 m allowance, the distance limit is 400 m.

```python
device_tolerance = max(min(teacher_acc + student_acc, 1200.0), 200.0)
allowed = s.radius + device_tolerance
```

The course report and teacher performance views count sessions that started on or after each student's enrollment time. They calculate `present × 100 / eligible sessions` and round to one decimal place. These reports return zero when no sessions qualify.

## security.py

| Function | What it does |
|---|---|
| `valid_teacher_signup_code(candidate)` | Uses `hmac.compare_digest` to compare codes when one is configured. Production requires a configured code. |
| `hash_password(p)` | Uses bcrypt with a generated salt and returns a hash to store in the database. |
| `verify_password(p, h)` | Checks a submitted password against the saved hash. Values longer than 72 UTF-8 bytes fail verification. |
| `_now()` | Gets the current UTC time for token expiry. |
| `auth_token(user)` | Creates an HS256-signed JWT with the user's email, role, and a 24-hour expiry. |
| `qr_token(session_id)` | Creates an HS256-signed JWT with the session ID, `type: "qr"`, and a 20-second expiry. |
| `decode(token)` | Verifies the token signature and expiry and returns its contents. |
| `current_user(cred, db)` | Reads the bearer token, rejects invalid, expired, or QR tokens, and looks up the user by email. |
| `require_role(role)` | Returns an inner dependency that uses `current_user` and returns 403 if the stored role differs from the required role. |

Remember `bcrypt` for passwords, `jwt` for tokens, `HTTPBearer` for the authorization header, and `Depends` for putting checks in front of a route.

```text
Authorization: Bearer <login token>
```

The student still sends the QR token in the request body as `qrToken`. The bearer token identifies the student. The QR token identifies the attendance session.

## models.py

| Class | Table | What it stores |
|---|---|---|
| `User` | `users` | Name, unique email, password hash, teacher or student role, academic year, and branch. |
| `Course` | `courses` | Owning teacher, course name, subject, academic year, branch, section, term, and creation time. |
| `Enrollment` | `enrollments` | Which student joined which course, the roll number for that course, and when they joined. |
| `AttendanceSession` | `sessions` | Teacher, course, session title, start time, active status, classroom coordinates, location accuracy, and radius. |
| `Attendance` | `attendance` | Session ID, student ID, marking time, and measured distance. Each row represents a present mark. |

Remember `Column` for stored fields, `ForeignKey` for links between tables, `relationship` for accessing linked objects in Python, and `UniqueConstraint` for preventing duplicate records.

```python
# Enrollment.__table_args__
UniqueConstraint("course_id", "student_id")
UniqueConstraint("course_id", "roll_number")

# Attendance.__table_args__
UniqueConstraint("session_id", "student_id")
```

The enrollment constraints allow one enrollment per student per course and one use of a roll number per course. The attendance constraint allows one mark per student per session, including when two requests arrive close together.

## database.py

- `APP_ENV` determines whether production rules apply.
- `DATABASE_URL` defaults to local SQLite. PostgreSQL is required in production. URLs starting with `postgres://` are normalized to `postgresql://`.
- `engine` manages database connections. `SessionLocal` creates SQLAlchemy sessions.
- `Base` is the parent class used by the models so SQLAlchemy can collect their table definitions.
- `get_db()` gives a SQLAlchemy session to a route or dependency and closes it afterward.

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

Routes use `db.query(...)` or `db.get(...)` to read rows, `db.add(...)` to stage a new record, `db.commit()` to save changes, and `db.rollback()` to clear a failed transaction.

## requirements.txt

| Package | Purpose |
|---|---|
| `fastapi` | API routes, dependencies, and request handling. |
| `uvicorn[standard]` | Runs the FastAPI server. |
| `sqlalchemy` | Connects Python models and queries to the database. |
| `pyjwt` | Signs and validates tokens. |
| `bcrypt` | Hashes and checks passwords. |
| `pydantic[email]` | Validates request data, including email addresses. |
| `psycopg2-binary` | PostgreSQL database driver. |
| `openpyxl` | Builds the Excel export. |

## .env.example

| Variable | Purpose |
|---|---|
| `APP_ENV` | Defaults to development. Set to `production` to enable production startup requirements. |
| `SECRET_KEY` | Signs login and QR tokens. Production requires at least 32 characters after trimming. |
| `TEACHER_SIGNUP_CODE` | Code for teacher registration. It is required in production and can be blank during local development. |
| `DATABASE_URL` | Database address. Defaults to `sqlite:///./attendance.db` for local use. |
| `FRONTEND_ORIGIN` | Allowed browser frontend origins. Multiple origins can be comma-separated. Production requires HTTPS origins. |

The backend reads values through `os.getenv()`. For local defaults, you can start it without creating an environment file.

## Run locally

From the repository root, using Python 3.14:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

In `main:app`, `main` refers to `main.py` and `app` is the FastAPI object in that file. Visit [API docs](http://127.0.0.1:8000/docs) to see and try the routes, or [health check](http://127.0.0.1:8000/healthz) to check database access.

## Follow one attendance request

1. The teacher logs in and starts a session for one of their courses. The backend saves the class location and radius.
2. The frontend asks for a QR token. The backend checks the teacher owns the active session and signs a token valid for 20 seconds.
3. The student scans the QR. The frontend sends the QR token and location in the request body and the student's login token in the authorization header.
4. The backend verifies both tokens, checks that the session is open, checks enrollment and academic eligibility, checks distance where configured, and saves the mark once.
5. Once sessions are closed, their eligible marks count toward the student history and the teacher's attendance performance view.
