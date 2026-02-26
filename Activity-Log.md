# Activity Log
> Entries are ordered with the most recent at the top. Scroll down to view earlier entries.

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