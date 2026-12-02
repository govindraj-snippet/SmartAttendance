# SmartAttendance Presentation Script

Use this script as speaker notes for the eight-slide presentation. Allow about six minutes, including a short demo.

## Slide 1 — Title

Good morning, everyone. I’m Govindraj Pravinrao Wattamwar, registration number 2023BIT035, from the Department of Information Technology. My project guide is G.K.Pakle. Today I’m presenting SmartAttendance, a web application that uses QR codes and location checks to record classroom attendance.

## Slide 2 — Problem Statement and Objectives

Taking attendance by calling each student’s name uses class time. Keeping paper records also means someone has to count the entries and prepare reports. A QR code can speed up check-in, but a student can also forward it to someone outside the classroom. I built SmartAttendance to check both the QR code and the student’s reported location, prevent duplicate entries, and make attendance reports easier to access.

## Slide 3 — System Architecture and Technology Stack

The teacher and student use the app through a web browser. I used React for the dashboards and Python with FastAPI for the server. When a student scans a code, the browser sends the check-in request to the server, which validates it and saves the attendance record in the database. The project uses SQLite locally and supports PostgreSQL for hosted deployment. I used openpyxl to create the Excel reports.

*Point to the architecture diagram as you follow the request from the browser to the database.*

## Slide 4 — Teacher and Student Workflow

The teacher creates a course, manages the list of enrolled students, and starts an attendance session. The student signs in, scans the QR code, and allows the browser to share their location. Once the server accepts the check-in, the student is marked present. The teacher can close the session and download an Excel report that shows who was present and absent. Students can view their own attendance history and percentage.

## Slide 5 — QR Validation and Geofencing

Think of the QR code as a temporary pass for one class session. It contains a code that the server signs and can verify. Each code is valid for 20 seconds. If it expires, the student can scan the latest code on the teacher’s screen.

When a student scans the QR code, their browser sends the code and their reported location to the server. The server checks that the code is valid, the session is still open, and the student is enrolled. It uses a calculation called the Haversine formula to find the distance between the teacher’s and student’s locations. It compares that distance with the teacher’s chosen radius plus an allowance for location accuracy. If the checks pass, the server saves one attendance record. Scanning a second time cannot create another entry for that session.

## Slide 6 — Live Demonstration

1. *On the teacher dashboard, pick a course and start a session.* “I’m starting attendance for this course. Here is the QR code that the class can scan.”
2. *On the student dashboard, scan the QR code and allow location access.* “I’m signed in as an enrolled student. When I scan this code and share my location, the server checks my submission.”
3. *Show the student confirmation and the teacher’s attendance record.* “The check-in has been accepted. You can see the same attendance entry on the teacher’s dashboard.”
4. *Close the session and open the Excel report.* “After closing the session, the teacher can download this report and see who was present and who was absent.”

## Slide 7 — Testing and Results

Eleven grouped API test scenarios passed locally using simulated locations. They covered login, permissions, course enrollment, and successful attendance. I also checked that the server rejected expired codes, locations outside the allowed range, repeat check-ins, and check-ins after the teacher closed the session. The Excel report showed both present and absent students, and the frontend production build completed successfully.

## Slide 8 — Conclusion and Future Scope

SmartAttendance brings course enrollment, attendance, and reporting into one application. The core workflow worked in local tests. The next step is a classroom pilot to see how phone scanning and indoor location work across different devices. I would also verify that records persist in the hosted database and add a way for teachers to review disputed attendance. Thank you for listening. I’m happy to take questions.
