# Architecture Overview (In Progress)

> ⚠️ Subject to change as development progresses. Additional components (e.g., AI services) may be integrated in future milestones.

---

## 1. System Overview

GymSync follows a **full-stack web application architecture** with three primary layers:

- **Front-End (Client)**
- **Back-End (Server / API)**
- **Database (Relational Storage)**

The system is designed to be **modular and scalable**, allowing future integration of features such as AI recommendations and real-time updates.

---

## 2. High-Level Architecture

<img width="1157" height="601" alt="High Level Architecture Diagram" src="https://github.com/user-attachments/assets/d086616f-dbbc-41db-b956-4eb78bbbd2b3" />

**File Structure:**
```
GymSync/
├── src/
│   ├── frontend/     (Client-side HTML/CSS/JS)
│   └── backend/      (Node.js server, routes, controllers)
├── database/         (SQL scripts and design diagrams)
├── .gitignore        (Global git ignore rules (/node_modules, .env, etc)
├── README.md         (Project description)
└── links.txt         (Required submission links)
```
---

## 3. Front-End Architecture

**Technologies:**
- HTML5
- CSS3 
- JavaScript

**File Structure:**
```
frontend/
├── index.html      (Screen 1: Landing/Login)
├── dashboard.html  (Screen 2: User Dashboard)
├── planner.html    (Screen 3: Weekly Planner)
├── social.html     (Screen 4: Social Feed)
├── css/            (CSS3 styling) 
└── js/             (client-side DOM manipulation)
```
**Responsibilities:**
- Render UI screens (Login, Dashboard, Planner, Social)
- Handle user interactions (forms, buttons, navigation)
- Send requests to backend API
- Display dynamic data (workouts, logs, spotter requests)

**Design Approach:**
- Simple and modular structure
- Focus on usability over complexity
- Figma used for initial UI planning

---

## 4. Back-End Architecture

**Technologies:**
- Node.js
- Express.js

**File Structure:**
```
backend/
├── config/       (Setup such as Database url)
├── models/       (Handles the raw SQL queries for each entity)
├── controllers/  (Contains the business logic, connects routes to models)
├── routes/       (Maps URL endpoints to specific controller functions)
├── middleware/   (Functions that run before controllers [validation, authentication])
├── .env          (Stores secret DB credentials and ports; NEVER commit to GitHub)
├── package.json  (Node.js dependencies like Express, PSQL, JWT, OAuth2)
└── server.js     (The main entry point)
```

**Responsibilities:**
- Handle API requests and responses
- Implement business logic
- Validate user input
- Connect to database
- Manage authentication (login/register, password hashing, session handling)

**API Style:**
- RESTful endpoints (GET, POST, PUT, DELETE)

---

## 5. Database Architecture

**Technology:**
- PostgreSQL (relational database)

**Design Principles:**
- Normalized schema (reduce redundancy)
- Strong use of primary and foreign keys
- Clear relationships between entities

**Core Tables:**
- Users
- Workouts
- Logs
- Social
- SpotterRequests

**Responsibilities:**
- Persist user data securely
- Store workout schedules and logs
- Maintain social relationships
- Track spotter requests and statuses

---

## 6. Data Flow Example

### Example: Logging a Workout

1. User clicks "Complete" on a workout (Front-End)
2. Front-End sends request → `PUT /logs/:id`
3. Back-End processes request and updates database
4. Database stores completion record
5. Back-End sends response
6. Front-End updates UI (visual indicator)

---

## 7. Key Design Decisions

- **Relational Database (PostgreSQL)** chosen for structured data and relationships
- **Separation of concerns** between front-end, back-end, and database
- **REST API** for clear and scalable communication
- **Modular backend structure** to support future expansion

---

## 8. Future Enhancements (Planned)

- AI-based exercise recommendations
- AI chat assistant for fitness questions
- Real-time features (e.g., live spotter requests via WebSockets)
- Improved authentication (JWT-based sessions)
- Cloud deployment (AWS or similar)

---

## 9. Scalability Considerations

- Backend can be extended into services (e.g., AI service, notification service)
- Database can scale with indexing and optimization
- Front-end can migrate to a framework (React, etc.) if complexity increases (and prof allows)

---

## 10. Current Status

- Project folder setup in progress
---