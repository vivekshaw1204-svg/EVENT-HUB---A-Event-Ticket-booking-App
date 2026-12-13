# Event Ticket Booking System

A simple web application where users can explore events, book tickets, and manage their bookings. Admins can create and manage events.

## Features

### User
- Register and login.
- View upcoming events.
- Search events.
- Filter events by date and ticket price.
- Book event tickets.
- View booking history.
- Cancel bookings.

### Admin
- Create new events.
- Update event details.
- Delete events.
- Add more seats to existing events.

## Technologies Used

**Frontend**
- React.js
- CSS
- JavaScript

**Backend**
- Python
- FastAPI
- SQLite
- JWT Authentication

## Project Structure

```text
event-ticket-booking-system/
│
├── backend/
│   ├── app/
│   ├── tests/
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── .gitignore
└── README.md
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd event-ticket-booking-system
```

### 2. Start the Backend

```bash
cd backend
python -m venv venv
```

Activate the virtual environment.

**Windows:**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the server:

```bash
python -m uvicorn app.main:app --reload
```

Backend URL: `http://127.0.0.1:8000`

API Documentation: `http://127.0.0.1:8000/docs`

### 3. Start the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the website at:

`http://localhost:5173`

## Running Tests

Go to the backend folder, activate the virtual environment, and run:

```bash
python -m pytest -v
```

## Database

The project uses SQLite to store user accounts, events, and booking information.

## My AI Usage

I used ChatGPT as an AI assistant during development to understand concepts, debug errors, improve code, and get guidance on project implementation and documentation.

The project was developed and tested by me.

## Author

**Vivek Shaw**


---

*This project was developed as part of a TDD Kata – Event Ticket Booking System assessment.*
