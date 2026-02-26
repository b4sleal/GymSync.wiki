# Milestone 1: Planning and Design

## 1. Project Proposal

**Problem Statement:** Most students struggle with maintaining fitness due to a lack of structure, low motivation when working out alone, and confusing or unreliable fitness information. GymSync addresses this gap by providing a simple, student-friendly platform focused on scheduling, accountability, and social motivation.

- **App Concept:** A full-stack web application for planning, joining, and maintaining workout routines.
- **Core Value (Updated):** Beyond tracking, GymSync acts as a social utility to find real-time spotters or gym partners, helping reduce “gym anxiety” and improving safety for beginners.
- **Target Users:**
  - University students balancing academics and fitness
  - Beginners who need simple and structured tracking
  - Socially motivated users who benefit from shared progress

## 2. Feature Prioritization

### Must Have (Milestone 2 Focus):
- User accounts with authentication (email validation and password hashing using bcrypt).
- Weekly exercise timetable (full CRUD functionality).
- Log completed exercises with clear visual indicators (e.g., color change or strikethrough).
- Live Spotter Request: Users can toggle a “Spotter Needed” request for a specific lift, visible to other users in real time or near real time.

### Should Have:
- Personal fitness goals (e.g., consistency and workout frequency tracking).
- Social following system to track friend activity and workout streaks.
- Real-time Partner Matching based on workout type (e.g., "Leg Day").

### Could Have (Future Scope):
- AI-Assisted Recommendations for beginner-friendly exercises based on goals.
- Non-medical AI Chat Assistant for answering general fitness-related questions.

## 3. User Stories & Acceptance Criteria

### User Registration:
- As a user, I need to create an account so my data is stored.
- **Acceptance Criteria:**
  - Email must follow a valid format (regex validation).
  - Passwords must be hashed before being stored in the database.
  - The system must prevent duplicate email registrations.

### Weekly Agenda:
- As a student, I need to build a weekly agenda to plan effectively.
- **Acceptance Criteria:**
  - Users can add a workout name, day of the week, and duration.
  - Workouts are displayed in a chronological list or calendar view.

### Consistency Tracking:
- As a user, I need to log finished routines.
- **Acceptance Criteria:**
  - A "Complete" button toggles workout status.
  - Completed workouts are visually distinct (e.g., strikethrough or color change).

### Social Connection:
- As a social user, I want to follow friends for motivation.
- **Acceptance Criteria:**
  - Users can search for others by username.
  - A "Follow" action creates a relationship between users in the database.

### Real-time Spotter (New):
- As a lifter, I want to post a "Spotter Needed" request so I can safely perform heavy sets.
- **Acceptance Criteria:**
  - Requests include gym location and lift type.
  - Other users can view and accept requests.
  - Requests are stored with an active status and update dynamically (via polling or real-time updates).