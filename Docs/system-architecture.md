# Meetora — System Architecture

## High-Level Overview

Meetora follows a decoupled client-server architecture:

1. **React SPA (`frontend/`)** serves the landing page, authentication, home dashboard, meeting history, and WebRTC video room UI.
2. **Express + Socket.IO Server (`backend/`)** exposes REST endpoints under `/api/v1/users` for authentication and meeting history, and handles real-time WebRTC signaling and room chat over WebSockets.
3. **MongoDB (`mongoose`)** persists `User` and `Meeting` documents.

```text
+-----------------------+       HTTP (Axios)        +------------------------+
|   React Frontend      | ------------------------> |   Express REST API     |
|   (port 3000)         |   /api/v1/users/*         |   (port 8000)          |
|                       |                           +------------------------+
|   - LandingPage       |                                       |
|   - Authentication    |       WebSocket (Socket.IO)           v
|   - Home / History    | ------------------------> +------------------------+
|   - VideoMeet (WebRTC)|   join-call / signal /    |   Socket.IO Server     |
+-----------------------+   chat-message            |   (socketManager.js)   |
          ^                                         +------------------------+
          |  Peer-to-Peer Media (WebRTC)                        |
          +-----------------------------------------------------+
                                                                v
                                                    +------------------------+
                                                    |   MongoDB (Mongoose)   |
                                                    |   User & Meeting docs  |
                                                    +------------------------+
```

## Frontend Architecture

### Routing (`frontend/src/App.js`)
| Route | Component | Access |
| --- | --- | --- |
| `/` | `LandingPage` (`pages/landing.jsx`) | Public |
| `/auth` | `Authentication` (`pages/authentication.jsx`) | Public |
| `/home` | `HomeComponent` (`pages/home.jsx`) | Authenticated (`withAuth`) |
| `/history` | `History` (`pages/history.jsx`) | Authenticated (`withAuth`) |
| `/:url` | `VideoMeetComponent` (`pages/VideoMeet.jsx`) | Public / Guest-capable |

### State & Auth (`frontend/src/contexts/AuthContext.jsx`)
- Configures an Axios client targeting `http://localhost:8000/api/v1/users`.
- Restores sessions on mount using `localStorage` (`token`, `username`) and validates the token against `GET /get_all_activity` (clearing storage on `404`).
- Exposes `handleRegister`, `handleLogin`, `handleLogout`, `getHistoryOfUser`, and `addToUserHistory`.

### Landing Page (`frontend/src/components/LandingPage/`)
Organized into 14 modular section components (`Navbar`, `HeroSection`, `SocialProof`, `FeaturesSection`, `AIIntelligenceSection`, `VideoShowcase`, `MeetingMemorySection`, `AIWorkflow`, `IntegrationsSection`, `TestimonialsSection`, `PricingSection`, `FAQSection`, `FinalCTA`, `Footer`) styled via `landing.css` and `LandingIcons.jsx`. Uses `IntersectionObserver` for scroll-triggered reveals and active section highlighting.

## Backend Architecture

### Server Entrypoint (`backend/src/app.js`)
- Loads `backend/.env` via Node's `process.loadEnvFile` if present.
- Configures `cors()`, JSON/URL-encoded body limits (`40kb`), and mounts `userRoutes` at `/api/v1/users`.
- Connects to MongoDB using `process.env.MONGODB_URI || process.env.MONGODB_URL` (falling back to `mongodb://127.0.0.1:27017/meetora`).
- Listens on `process.env.PORT || 8000`.

### REST API (`backend/src/routes/usersroutes.js` & `usercontroller.js`)
| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/users/register` | Hashes password with `bcrypt` (10 rounds) and creates a `User`. |
| `POST` | `/api/v1/users/login` | Verifies password, generates a 20-byte hex token, saves it on `User`, and returns `{ token }`. |
| `POST` | `/api/v1/users/add_to_activity` | Validates `token` and saves a `Meeting` record (`user_id`, `meetingCode`). |
| `GET` | `/api/v1/users/get_all_activity` | Validates `token` query param and returns the user's `Meeting` records. |
| `GET` | `/home` | Health/smoke endpoint returning `{ "hello": "world" }`. |

### Real-Time Signaling (`backend/src/controllers/socketManager.js`)
Maintains in-memory room maps (`connections`, `messages`, `timeOnline`) and handles:
- `join-call(path)`: Registers the socket in room `path`, broadcasts `user-joined` to room participants, and replays prior room chat messages to the newly joined socket.
- `signal(toId, message)`: Relays WebRTC SDP/ICE signaling payloads to a specific peer socket.
- `chat-message(data, sender)`: Appends chat messages to the room buffer and broadcasts to all sockets in the room.
- `disconnect`: Removes the socket from its room, notifies peers via `user-left`, and cleans up empty rooms.

### Data Models (`backend/src/models/`)
- **`User` (`usermodel.js`)**: `name` (String, required), `username` (String, required, unique), `password` (String, required), `token` (String).
- **`Meeting` (`meetingmodel.js`)**: `user_id` (String), `meetingCode` (String, required), `date` (Date, default `Date.now`, required).
