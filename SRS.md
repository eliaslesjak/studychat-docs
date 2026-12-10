# Software Requirements Specification (SRS)
## StudyChat - Messaging & Study Leaderboard App

### 1. Introduction
A real-time messaging application with integrated study tracking and a competitive leaderboard. Users can chat with friends, log study activities, earn points, and compete on a leaderboard.

### 2. Goals
- Build a WhatsApp-like real-time chat app
- Track study activities and award points
- Display a leaderboard ranking users by total points
- Practice full-stack development with WebSockets and database persistence

### 3. Scope
**In scope:**
- User registration/login
- Real-time one-on-one messaging (Socket.io)
- Study activity logging (subject, duration, points)
- Leaderboard showing top users by total points
- User profiles with stats
- Persistent data storage (SQLite)

**Out of scope:**
- Voice/video calls
- File attachments
- Push notifications
- Mobile app (web only)

### 4. Functional Requirements
| ID | Requirement |
|----|-------------|
| FR1 | User can register and log in |
| FR2 | User can send/receive real-time messages |
| FR3 | User can view conversation list |
| FR4 | User can log study activities (subject, minutes) |
| FR5 | System calculates points (1 point per minute) |
| FR6 | Leaderboard displays users ranked by total points |
| FR7 | User can view their own profile and stats |

### 5. API Endpoints (REST)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login user |
| GET | /api/users | List all users |
| GET | /api/users/:id | Get user profile |
| POST | /api/activities | Log a study activity |
| GET | /api/activities | Get user activities |
| GET | /api/leaderboard | Get ranked leaderboard |
| GET | /api/messages/:userId | Get messages with a user |

### 6. WebSocket Events
| Event | Direction | Description |
|-------|-----------|-------------|
| send_message | Client → Server | Send a chat message |
| receive_message | Server → Client | Receive a chat message |
| typing | Client → Server | User is typing |
| activity_logged | Server → Client | Broadcast new activity |

### 7. Database Schema
- **users**: id, username, email, password_hash, total_points, created_at
- **activities**: id, user_id, subject, minutes, points, created_at
- **messages**: id, sender_id, receiver_id, content, created_at, read

### 8. Folder Structure
```
/practice/studychat/
  ├── docs/
  │   └── SRS.md
  ├── backend/
  │   ├── server.js
  │   ├── database.js
  │   └── package.json
  └── webclient/
      ├── index.html (landing)
      ├── chat.html (main app)
      ├── login.html
      ├── register.html
      ├── style.css
      └── app.js
```