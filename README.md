# 🚀 Stalent

### Connecting Student Talent with Startup Opportunities

Stalent is a full-stack collaboration platform that connects talented students with startups, enabling them to discover opportunities, build professional profiles, collaborate through teams, and communicate directly.

Unlike traditional recruitment platforms that focus mainly on individual candidates, Stalent supports **individual opportunities as well as team-based collaboration and hiring**.

Students can create teams, collaborate with other students, approach startups together, and request opportunities as a group. Startups can also discover students, form teams, invite multiple students, and hire them together for projects or opportunities.

---

## ✨ Key Features

### 👨‍🎓 Student Features

- Student registration and login
- Personalized student dashboard
- Profile creation and management
- Skills, education, experience, and certifications
- Portfolio, GitHub, and LinkedIn integration
- Browse startup opportunities
- Apply for opportunities
- Track application status
- Bookmark opportunities
- View startup profiles
- View other student profiles
- Notifications
- Direct messaging
- Team creation and collaboration
- Invite other students to join a team
- Send team requests to startups
- Collaborate with other students on opportunities

---

### 🚀 Startup Features

- Startup registration and login
- Personalized startup dashboard
- Startup profile management
- Create and manage opportunities
- Post projects and internship opportunities
- View and manage student applications
- Candidate management
- Update application status
- Discover student profiles
- Invite students to opportunities
- Create teams with multiple students
- Hire students as a group
- Receive and manage team requests
- Direct messaging
- Notifications

---

## 👥 Team-Up — Core Feature

**Team-Up is one of the core features of Stalent.**

It allows students and startups to collaborate not only individually, but also as teams.

### Student → Student

Students can discover and team up with other students based on their skills, interests, and goals.

Students can:

- Create a team
- Invite other students
- Join teams
- Collaborate with teammates
- Build a team with complementary skills

### Student Team → Startup

Students can form a team and collectively approach a startup.

A student team can:

- Form a group of students
- Collaborate on an opportunity
- Send a team request to a startup
- Request the startup to consider and hire the team together

This allows students to approach startups as a **complete team rather than only as individual candidates**.

### Startup → Student Team

Startups can also build teams by selecting multiple students.

A startup can:

- Discover suitable students
- Invite multiple students
- Form a team
- Collaborate with the selected students
- Hire students together as a group for an opportunity or project

### 🤝 Team-Based Hiring

Stalent supports **group-based hiring**, allowing startups to hire multiple students together instead of selecting candidates only one at a time.

This is particularly useful for:

- Startup projects
- Development teams
- Design teams
- Marketing teams
- College projects
- Collaborative internships
- Skill-based team formation

The Team-Up system makes Stalent more than an individual recruitment platform by supporting **team formation, collaboration, and team-based hiring**.

---

## 💬 Multi-Role Messaging

Stalent provides direct communication between students and startups across the platform.

The messaging system supports:

| From | To | Purpose |
|---|---|---|
| 👨‍🎓 Student | 👨‍🎓 Student | Networking, team formation, and collaboration |
| 👨‍🎓 Student | 🚀 Startup | Opportunities, applications, and hiring |
| 🚀 Startup | 👨‍🎓 Student | Recruitment, invitations, and collaboration |
| 🚀 Startup | 🚀 Startup | Startup-to-startup communication |

This allows communication throughout the complete Stalent ecosystem.

Students can communicate with other students, students can communicate with startups, and startups can communicate with both students and other startups.

---

## 💼 Opportunities & Applications

Startups can create opportunities for students, including projects and internship-style opportunities.

Students can:

1. Discover opportunities
2. View opportunity details
3. Apply individually
4. Save opportunities
5. Track application status
6. Communicate with startups

Startups can:

1. Create opportunities
2. Receive applications
3. Review candidates
4. Manage applications
5. Update application status
6. Invite students
7. Collaborate with selected candidates
8. Hire students individually or as a team

---

## 🔐 Authentication & Access Control

Stalent provides separate authentication flows for students and startups.

### Student Authentication

- Student registration
- Student login
- Protected student routes
- Student-specific dashboard
- Student profile management

### Startup Authentication

- Startup registration
- Startup login
- Protected startup routes
- Startup-specific dashboard
- Startup profile management

The application uses token-based authentication for communication between the React frontend and Django backend.

---

## 🔔 Notifications

Stalent includes a notification system to keep users updated about important activities.

Notifications can be associated with events such as:

- New applications
- Application status updates
- Team invitations
- Team requests
- Opportunity-related activities
- Collaboration activities

---

## 👤 Profile Management

### Student Profiles

Students can maintain professional profiles containing:

- Personal information
- University
- Major
- Academic year
- Bio
- Skills
- Location
- Education
- Experience
- Certifications
- Portfolio
- GitHub
- LinkedIn
- Availability / open-to opportunities

### Startup Profiles

Startups can create profiles containing information about their organization and opportunities.

This helps students discover startups and helps startups showcase themselves to potential candidates.

---

## 🛠️ Tech Stack

### Frontend

- **React.js**
- **Vite**
- **React Router**
- **Axios**
- **JavaScript**
- **CSS**

### Backend

- **Python**
- **Django**
- **Django REST Framework**

### Database

- **SQLite**

### Development Tools

- **Git**
- **GitHub**
- **Visual Studio Code**

---

## 🏗️ System Architecture

Stalent follows a full-stack architecture where the React frontend communicates with the Django backend through API endpoints.

```text
                    STALENT
                       │
        ┌──────────────┴──────────────┐
        │                             │
     STUDENTS                       STARTUPS
        │                             │
        └──────────────┬──────────────┘
                       │
                 React Frontend
                       │
                    REST API
                       │
                 Django Backend
                       │
              ┌────────┴────────┐
              │                 │
         Business Logic      Authentication
              │                 │
              └────────┬────────┘
                       │
                    SQLite
