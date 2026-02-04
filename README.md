# Lessons App

A simple online learning platform (LMS) built with React (Vite) + Express + MongoDB.

## Features
- **Authentication**: Registration & Login with JWT (httpOnly cookie).
- **Dashboard**: Grid of lesson cards, filterable by topic via Sidebar.
- **Lesson View**: Video player (MP4/YouTube/Vimeo) and description.
- **Responsive Design**: Dark theme, mobile-friendly (sidebar toggles).
- **Persistence**: MongoDB for users, topics, lessons.

## Project Structure
- `/server`: Express backend API
- `/client`: React frontend (Vite + Tailwind)

## Setup & Run

### Prerequisites
- Node.js (v18+)
- MongoDB (Running locally on default port 27017)

### 1. Server Setup
```bash
cd server
npm install
npm run seed  # Populates database with initial topics and lessons
npm run dev   # Starts server on http://localhost:5000
```

### 2. Client Setup
Open a new terminal:
```bash
cd client
npm install
npm run dev   # Starts client on http://localhost:5173
```

### 3. Login
Use the seeded credentials:
- **Email**: `user@example.com`
- **Password**: `123456`

## Adding New Lessons (Manual)
To add a new lesson, you can directly insert into MongoDB using Compass or CLI:
```javascript
db.lessons.insertOne({
  topicSlug: "react-router",
  title: "New Lesson",
  description: "Description here",
  videoUrl: "https://www.w3schools.com/html/mov_bbb.mp4", // Or YouTube embed URL
  order: 10
})
```

### 1. Create a Topic
```bash
node server/src/create_topic.js nodejs "Node.js Course" 5
```

### 2. Create an Admin User
```bash
node server/src/create_user.js admin@example.com admin123 admin
```

### 3. Manage Lessons (UI)
- Log in as an **admin**.
- Click **"+ Add Lesson"** in the header to create new content.
- Go to any lesson page and click the **Trash Icon** to delete it.

## Video Storage Options
This project implements **Option A** (URL Storage).
For **Option B** (GridFS Streaming), see `server/src/routes/videoRoutes.js` for a code sketch.
