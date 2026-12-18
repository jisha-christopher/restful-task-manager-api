# Task Manager RESTful API

## Project Description
This is a RESTful Task Manager API developed using Node.js and Express.js. It allows users to create, view, update, and delete tasks.

## Features
- Create a new task
- View all tasks
- View a single task by ID
- Update an existing task
- Delete a task
- Request logging middleware
- Error handling middleware

## Technologies Used
- Node.js
- Express.js
- Nodemon
- Postman

## Project Setup

### 1. Install Dependencies
```bash
npm install
```

### 2. Run the Application
For development mode:
```bash
npm run dev
```

For normal mode:
```bash
npm start
```

## API Endpoints

Base URL: `http://localhost:3000`

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/tasks | Create a task |
| GET | /api/tasks | Get all tasks |
| GET | /api/tasks/:id | Get a task by ID |
| PUT | /api/tasks/:id | Update a task |
| DELETE | /api/tasks/:id | Delete a task |

## Task Properties
- title
- description
- dueDate
- status

## Testing
All API endpoints were manually tested using Postman.

## Author
Task Manager API Project