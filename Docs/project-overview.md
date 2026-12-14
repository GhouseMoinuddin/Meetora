# Meetora — Project Overview

Meetora is a full-stack real-time video conferencing and collaboration web application built with a React frontend and a Node.js/Express + Socket.IO + MongoDB backend.

## Core Capabilities (Currently Implemented)

- **Landing Experience (`/`)**: A modular 14-section landing page (`frontend/src/pages/landing.jsx` and `frontend/src/components/LandingPage/*`) introducing Meetora's video conferencing and AI collaboration vision, interactive product previews, pricing toggle, FAQ accordion, and navigation into authentication.
- **User Authentication (`/auth`)**: Registration and login backed by `bcrypt` password hashing and per-user session tokens stored in MongoDB (`User` model) and `localStorage`.
- **Meeting Hub (`/home`)**: Authenticated dashboard for entering or launching a meeting room by meeting code, plus quick access to meeting history and logout.
- **Meeting History (`/history`)**: Displays a user's recorded meeting codes and timestamps retrieved from MongoDB (`Meeting` model).
- **Real-Time Video Conferencing (`/:url`)**: Browser-based peer-to-peer WebRTC audio/video calls, screen sharing, and real-time room chat coordinated through Socket.IO (`VideoMeet.jsx` + `socketManager.js`).

## Repository Structure

```text
Meetora/
├── Docs/                        # Project documentation
├── README.md                    # Root project README
├── backend/                     # Express + Socket.IO + Mongoose API server
│   ├── .env                     # Backend environment configuration (local, git-ignored/untracked)
│   ├── package.json             # Backend dependencies & scripts (ESM)
│   └── src/
│       ├── app.js               # Express server, CORS, env loading, MongoDB connection
│       ├── controllers/
│       │   ├── socketManager.js # Socket.IO room, WebRTC signaling, and chat relay
│       │   └── usercontroller.js# Auth & meeting history handlers
│       ├── models/
│       │   ├── meetingmodel.js  # Meeting history Mongoose schema
│       │   └── usermodel.js     # User Mongoose schema
│       └── routes/
│           └── usersroutes.js   # /api/v1/users/* route definitions
└── frontend/                    # Create React App (React 19) client
    ├── package.json             # Frontend dependencies & scripts
    ├── public/                  # Static assets (index.html, background.png, mobile.png, logo3.svg)
    └── src/
        ├── App.js               # React Router routes & ToastContainer
        ├── components/
        │   └── LandingPage/     # Modular landing page sections & landing.css
        ├── contexts/
        │   └── AuthContext.jsx  # Auth & history API client + session restoration
        ├── pages/               # landing.jsx, authentication.jsx, home.jsx, history.jsx, VideoMeet.jsx
        ├── styles/              # home.css, videoComponent.module.css
        └── utils/
            └── withAuth.jsx     # Auth route guard HOC
```

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19.2.8, React Router DOM 7.18.3, Material UI 9.4.0, Emotion, Axios, Socket.IO Client 4.8.3, React Toastify |
| **Backend** | Node.js (ES Modules), Express 5.2.1, Socket.IO 4.8.3, Mongoose 9.9.4, bcrypt 6.0.0, http-status 2.1.0, CORS |
| **Database** | MongoDB (via Mongoose; supports `MONGODB_URI` / `MONGODB_URL` with local fallback) |
| **Testing** | Jest + React Testing Library (`react-scripts test`) |
