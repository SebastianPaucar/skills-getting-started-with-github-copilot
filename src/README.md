# Mergington High School Activities API

A super simple FastAPI application that allows students to view and sign up for extracurricular activities.

## Features

- View all available extracurricular activities
- Sign up for activities
- Unregister from activities

## Getting Started

From the repository root, install the dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python -m uvicorn src.app:app --reload
```

Open your browser and go to:

- API documentation: http://localhost:8000/docs
- Alternative documentation: http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint                                                          | Description                       |
| ------ | ----------------------------------------------------------------- | --------------------------------- |
| GET    | `/activities`                                                     | Get all available activities      |
| POST   | `/activities/{activity_name}/signup?email=student@mergington.edu` | Sign up for an activity           |
| DELETE | `/activities/{activity_name}/signup?email=student@mergington.edu` | Unregister from an activity       |

## Running Tests

From the repository root, install dependencies and run the backend tests:

```bash
pip install -r requirements.txt
python -m pytest
```

## Data Model

The application uses a simple data model with meaningful identifiers:

1. **Activities** - Uses activity name as identifier:

   - Description
   - Schedule
   - Maximum number of participants allowed
   - List of student emails who are signed up

2. **Students** - Uses email as identifier:
   - Name
   - Grade level

All data is stored in memory, which means data will be reset when the server restarts.
