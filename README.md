# CampusConnect

A full-stack academic portal project for R. C. Patel College of Engineering and Polytechnic, Shirpur.

The project source includes a React + Vite frontend and an Express + MongoDB backend, with role-based workspaces for Admin, HOD, Teacher and Student; notices, searchable/downloadable learning resources, events, a fixed FAQ chatbot, and timetable planning.

## Local setup
1. Install Node.js 20+ and MongoDB.
2. Open a terminal in the project root.
3. Run `npm run install:all`.
4. Copy `backend/.env.example` to `backend/.env` and set `MONGO_URI` and a strong `JWT_SECRET`.
5. Run `npm run seed` to add demo records.
6. Run `npm run dev` and open `http://localhost:5173`.

## Demo accounts
Password for all seeded accounts: `Campus@123`
- Admin: `admin@campusconnect.demo`
- HOD: `hod@campusconnect.demo`
- Teacher: `teacher@campusconnect.demo`
- Student: `student@campusconnect.demo`

## Notes
This is an academic-project MVP, not a production-ready or security-audited system. Change demo credentials, use a private JWT secret, configure HTTPS/CORS/rate limiting, secure uploaded files, and review privacy requirements before using real student information.