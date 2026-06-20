# Project Management Tool

## CodeAlpha Full Stack Development Internship - Task 3

### Overview
The Project Management Tool is a web-based application developed using PHP and MySQL that helps users manage projects and tasks efficiently. Users can create projects, assign tasks, update task status, and add comments for better collaboration.

This project was developed as part of the CodeAlpha Full Stack Development Internship.

---

## Features

### User Authentication
- User Registration
- User Login
- Session Management
- Secure Logout

### Project Management
- Create New Projects
- View All Projects
- Store Project Details in Database

### Task Management
- Create Tasks
- Assign Tasks to Users
- Set Task Deadlines
- Update Task Status
  - Pending
  - In Progress
  - Completed
- View All Tasks

### Comments System
- Add Comments to Tasks
- Store Comments in Database

### Dashboard
- Total Projects Count
- Total Tasks Count
- Completed Tasks Count
- Pending Tasks Count

---

## Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- PHP

### Database
- MySQL

### Tools
- XAMPP
- phpMyAdmin
- Visual Studio Code

---

## Project Structure

```text
project-management-tool/

├── assets/
│   └── css/
│       └── style.css
│
├── comments/
│   └── add_comment.php
│
├── config/
│   └── db.php
│
├── dashboard/
│   └── dashboard.php
│
├── js/
│   └── script.js
│
├── projects/
│   ├── create_project.php
│   └── view_projects.php
│
├── tasks/
│   ├── create_task.php
│   └── view_tasks.php
│
├── login.php
├── register.php
├── logout.php
├── index.php
└── README.md
```

---

## Database Tables

### users
| Field | Type |
|---------|---------|
| id | INT |
| name | VARCHAR |
| email | VARCHAR |
| password | VARCHAR |

### projects
| Field | Type |
|---------|---------|
| id | INT |
| project_name | VARCHAR |
| description | TEXT |
| created_at | TIMESTAMP |

### tasks
| Field | Type |
|---------|---------|
| id | INT |
| project_id | INT |
| assigned_to | INT |
| task_name | VARCHAR |
| status | VARCHAR |
| deadline | DATE |

### comments
| Field | Type |
|---------|---------|
| id | INT |
| task_id | INT |
| comment | TEXT |
| created_at | TIMESTAMP |

---
## Project Workflow

1. Register a User
2. Login to the System
3. Create a Project
4. View Project Details
5. Create Tasks
6. Assign Tasks
7. Update Task Status
8. Add Comments
9. Monitor Dashboard Statistics
10. Logout

---

## Results

- Registration Page
<img width="1918" height="648" alt="image" src="https://github.com/user-attachments/assets/e7ec1330-fa97-48ce-8881-8b408ee5bbe4" />



- Login Page
<img width="1907" height="722" alt="image" src="https://github.com/user-attachments/assets/152929d6-adb3-4403-abf8-7a5c2a0619ca" />



- Dashboard
<img width="1917" height="850" alt="image" src="https://github.com/user-attachments/assets/aa5e26a1-f3e1-492f-ac81-366fddb70ebb" />


- Create Project
<img width="1918" height="762" alt="image" src="https://github.com/user-attachments/assets/e38d12df-4b2e-4341-88b2-f06aa91c5ac6" />



- View Projects
<img width="1918" height="600" alt="image" src="https://github.com/user-attachments/assets/805a265a-98e2-43c8-8bd7-e1d474ec318f" />



- Create Task
 <img width="1917" height="738" alt="image" src="https://github.com/user-attachments/assets/ba728c33-7108-4f2d-add2-f8d25a5c4de6" />



- View Tasks
<img width="1918" height="581" alt="image" src="https://github.com/user-attachments/assets/6dd0715d-18f9-461e-9747-fa6e81e57971" />



- Add Comment
<img width="1918" height="613" alt="image" src="https://github.com/user-attachments/assets/8d3d7c05-a2e0-4557-b5a1-6744fdf94cf7" />

---

## Learning Outcomes

Through this project, I gained practical experience in:

- PHP Development
- MySQL Database Management
- CRUD Operations
- User Authentication
- Session Handling
- Frontend Design
- Full Stack Web Development

---

## Author

**Sanjana**

CodeAlpha Full Stack Development Internship
