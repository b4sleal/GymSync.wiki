# Activity Log
> Entries are ordered with the most recent at the top. Scroll down to view earlier entries.

### Entry 3: Milestone 3 - Full-Stack Functionality & AI Integration
**Date:** April 5, 2026  
**Time:** 3:00 PM – 11:00 PM (480 minutes)  
**Attendees:** Basleal Abshiro, Rusanth Pirabakaran, Kareem Chaudhry  
**Purpose:** Finalize AI assistant integration, real-time social features, and advanced scheduling logic

#### Summary
- **AI Integration:** Successfully integrated the Google Gemini API. Developed the `assistantController` to provide contextual help based on the user's current page (Dashboard, Builder, or Planner).
- **Social & Chat Features:** Implemented a real-time group chat system and "Spotter Request" functionality. Configured the backend to manage message persistence and retrieval of the latest community interactions.
- **Advanced Scheduling:** Refined the `scheduleController` to include a server-side conflict detection algorithm. The system now calculates workout durations to prevent overlapping sessions and supports both recurring and one-time dates.
- **Full-Stack Connectivity:** Verified the end-to-end workflow from the frontend interfaces to the PostgreSQL database, ensuring all CRUD operations for templates and schedules are functional.
- **Security & Validation:** Implemented a centralized `validation.js` utility to sanitize all incoming API requests. Added strict ownership checks to ensure users can only modify or delete their own data.
- **Database Finalization:** Updated the schema to include final constraints for the `Logs` and `Schedules` tables, enabling dynamic calculation of workout streaks and consistency metrics on the Dashboard.

---
### Entry 2: Milestone 2 - Implementation of Authentication & Core Views
**Date:** February 27, 2026  
**Time:** 2:00 PM – 5:00 PM (180 minutes)  
**Attendees:** Basleal Abshiro, Rusanth Pirabakaran, Kareem Chaudhry  
**Purpose:** Implement user authentication, database persistence, and core application routing

#### Summary
- Successfully connected the front-end interfaces to the database for persistent data management
- Developed and finalized the **Registration and Login pages**
- Implemented database persistence for user accounts with validation:
  - Prevented duplicate user registrations
  - Added error handling for incorrect password entries during login
- Configured routing to automatically navigate authenticated users directly to the Homepage
- Discussed a **persistent navigation bar** allowing seamless switching between the Homepage, Workout Builder, and Planner
- **Core Feature Implementation:**
  - **Workout Creator:** Discussed an interface allowing users to make templates of workouts to reuse on their scheduler
  - **Workout Planner:** Discussed scheduling functionality enabling users to pick which workouts happen on which days
  - **Homepage:** Discussed the dashboard to display generic user information and the specific workouts assigned for that day
  - **Docker:** Discussed using Docker to host the PostgreSQL database instance
  - **Password Encryption**: Discussed adding the ability to encrypt saved passwords

#### To improve data integrity and allow for a more flexible scheduling system, we discussed moving away from a single "Workouts" table:

- **Workout Decomposition:** We split the workout data into a **WorkoutTemplates** table for general routine information (Title, Notes) and a **TemplateExercises** table for specific movement details (Sets, Reps), preventing data redundancy.
- **Scheduling Layer:** We created a dedicated **Schedules** table that functions as a bridge, allowing users to map their reusable templates to specific days of the week or individual dates without duplicating the underlying exercise data.

---

### Entry 1: Milestone 2 - Planning & Design Meeting
**Date:** February 26, 2026  
**Time:** 4:00 PM – 5:30 PM (90 minutes)  
**Attendees:** Basleal Abshiro, Rusanth Pirabakaran, Kareem Chaudhry  
**Purpose:** Define implementation goals and technical direction for Milestone 2

#### Summary
- Reviewed Milestone 2 requirements and grading rubric
- Defined primary goal: deliver a **working front-end with a minimal backend setup**
- Chose **Figma** for UI planning and layout design
- Prioritized core features for implementation:
  - User registration and login
  - Weekly workout planner (CRUD)
  - Workout logging (completion tracking)
- Decided to defer advanced features (AI, leaderboard) to Milestone 3
- Introduced **Spotter Request feature**
- **Decision:** Focus on functionality over polish for this milestone

#### Database Goals
- Design a **relational schema (PostgreSQL)** aligned with core features
- Identify main entities:
  - Users
  - Workouts
  - Logs (completion tracking)
  - Social (follow relationships)
  - SpotterRequests
- Ensure proper use of:
  - Primary keys and foreign keys
  - Constraints (NOT NULL, UNIQUE)
  - Appropriate data types
- Maintain normalization to reduce redundancy
- Deliverables:
  - ER diagram (for PDF submission)
  - `CREATE TABLE` statements

#### Backend Goals
- Set up a **Node.js + Express server**
- Create a clear project structure:
  - /routes
  - /controllers
  - /models
- Implement a runnable server entry point
- Define RESTful API structure (routes may initially be stubs)

#### Additional Goals
- Ensure GitHub Projects reflects active development progress
- Update README with setup instructions
- Maintain consistent activity log updates for submission

---

### Entry 0: Milestone 1 – Project Planning Meeting
Initial project proposal and feature prioritization.
**Date:** January 30, 2026  
**Time:** Check-ins throughout the day
**Attendees:** Basleal Abshiro, Rusanth Pirabakaran, Kareem Chaudhry 
**Purpose:** Create a foundation for the projects tasks and goals.

### Summary
- Finalized the GymSync concept focusing on students and beginners
- Identified key problems: lack of structure, low motivation, and confusing fitness information
- Defined core features including workout planning, logging, and social interaction
- Established initial user stories and acceptance criteria
- Set up GitHub repository and Kanban board with required columns