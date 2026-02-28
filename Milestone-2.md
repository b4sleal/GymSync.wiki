# Milestone 2: Implementation of Authentication & Core Views

## 1. Technical Implementation Summary

**Current Progress:** This milestone shifted from conceptual design to functional development. We have successfully established a connection between the front-end interfaces and a persistent PostgreSQL database, enabling real-time user data management.

- **App Connectivity:** Fully integrated the front-end with a Node.js + Express backend to handle API requests.
- **Persistent Storage:** Implemented a relational database to ensure user profiles and workout templates are saved across sessions.
- **Environment Setup:** Utilized **Docker** to host the PostgreSQL database instance, ensuring consistency across all developer environments.
- **Navigation:** Developed a persistent navigation bar to allow seamless transitions between the Dashboard, Workout Builder, and Planner.

---

## 2. Authentication & Security

### Registration & Login:
- **User Persistence:** Developed functional Registration and Login pages connected to the `Users` table.
- **Validation Logic:** - Prevents duplicate registrations using unique email and username constraints.
  - Implemented error handling for incorrect password entries or non-existent users.
- **Security:** Integrated **Bcrypt** for password encryption (hashing) to ensure sensitive user data is never stored in plain text.

---

## 3. Core Feature Implementation

### Homepage (Dashboard):
- Acts as the central hub for users to view profile information and workout streaks.
- **Dynamic View:** Displays the specific workouts assigned for the current day based on the user's schedule.

### Workout Creator (Templates):
- Developed an interface for users to build "Workout Templates." 
- **Refined Logic:** Decoupled the workout structure from the calendar. Users now define a workout title (e.g., "Upper Body") and a list of exercises with sets and reps as a reusable blueprint.

### Workout Planner (Scheduler):
- Implemented a dedicated scheduling system. Users select a created template and map it to specific days of the week.
- This allows for high efficiency; a single template can be mapped to multiple days (e.g., "Leg Day" on Tuesday and Friday) without duplicating data in the database.

---

## 4. Database & Backend Structure

### Schema Evolution (PostgreSQL):
During this milestone, we moved from a flat "Workouts" table to a **Normalized Relational Model**. This architectural change was made to support complex scheduling and prevent data redundancy.



- **From Workouts to Templates:** The original `Workouts` table was split into `WorkoutTemplates` and `TemplateExercises`. This follows **First Normal Form (1NF)** by ensuring that specific exercises are not "hidden" inside a single workout row, allowing for better tracking and easier updates to a routine without affecting past logs.
- **Introduction of the Schedules Table:** We added a dedicated `Schedules` table to act as a bridge between the User and their Templates. By using a foreign key to `WorkoutTemplates`, we enable a "One-to-Many" relationship where one plan can exist on multiple days of the week. This is essential for the "Recurring" feature.
- **Simplified Logging:** The `Logs` table was refined to focus on session completion. By referencing the `template_id`, we can track consistency (streaks) without requiring the user to manually enter redundant data every time they finish a lift.

### Backend Architecture:
- **Server:** Running on Node.js and Express.
- **Project Structure:** Organized into `/routes`, `/controllers`, and `/config` (database connection) for clean separation of concerns and RESTful API management.