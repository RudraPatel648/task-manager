# Task Manager

A full-stack task management application for creating, viewing, editing, completing, and deleting tasks.

Built with Node.js, Express, MongoDB, Mongoose, and a lightweight vanilla JavaScript frontend.

## Features

- Create and delete tasks
- View all tasks or retrieve one by ID
- Update task names and completion status
- Persistent MongoDB storage
- Responsive task and edit interfaces
- RESTful API with centralized error handling

## Tech Stack

- **Backend:** Node.js, Express
- **Database:** MongoDB, Mongoose
- **Frontend:** HTML, CSS, Vanilla JavaScript, Axios
- **Development:** Nodemon

## Getting Started

### Prerequisites

- Node.js
- npm
- A MongoDB database (local or hosted)

### Installation

```bash
npm install
```

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
PORT=3000
```

Start the development server:

```bash
npm start
```

Open `http://localhost:3000` in your browser.

## API

Base URL: `/api/v1/tasks`

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Get all tasks |
| `POST` | `/` | Create a task |
| `GET` | `/:id` | Get a task by ID |
| `PATCH` | `/:id` | Update a task |
| `DELETE` | `/:id` | Delete a task |

### Create or update a task

```json
{
  "name": "Review project",
  "completed": false
}
```

Task names are required, trimmed, and limited to 20 characters.

## Project Structure

```text
controllers/   Request handlers
db/            MongoDB connection
errors/        Custom API errors
middleware/    Async, 404, and error middleware
models/        Mongoose task schema
public/        Browser interface and assets
routes/        Express API routes
app.js         Application entry point
```

## License

ISC
