# 🍵 Tea API - FastAPI CRUD Application

## Overview

Tea API is a simple CRUD (Create, Read, Update, Delete) application built using FastAPI and Pydantic. It allows users to manage tea records through RESTful API endpoints.

## Features

- Create a new tea entry
- View all tea entries
- Update an existing tea
- Delete a tea
- Automatic API documentation with Swagger UI

## Technology Stack

- Python 3.x
- FastAPI
- Pydantic
- Uvicorn

## Project Structure

```text
TeaAPI/
│
├── main.py
├── requirements.txt
├── README.md
└── venv/
```

## Setup Instructions

### 1. Create a Virtual Environment

```powershell
python -m venv venv
```

### 2. Activate Virtual Environment

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```powershell
pip install fastapi uvicorn
```

### 4. Save Dependencies

```powershell
pip freeze > requirements.txt
```

### 5. Run the Application

```powershell
uvicorn main:app --reload
```

The API will start at:

```text
http://127.0.0.1:8000
```

## API Documentation

### Swagger UI

```text
http://127.0.0.1:8000/docs
```

### ReDoc

```text
http://127.0.0.1:8000/redoc
```

## Data Model

### Tea

```json
{
  "id": 1,
  "name": "Green Tea",
  "origin": "India"
}
```

| Field | Type | Description |
|---------|---------|---------|
| id | Integer | Unique Tea ID |
| name | String | Tea Name |
| origin | String | Country/Region of Origin |

## API Endpoints

### GET /

Returns a welcome message.

**Response**

```json
{
  "message": "Welcome to the Tea API!"
}
```

---

### GET /teas

Returns all tea records.

**Response**

```json
[
  {
    "id": 1,
    "name": "Green Tea",
    "origin": "India"
  }
]
```

---

### POST /teas

Creates a new tea.

**Request Body**

```json
{
  "id": 1,
  "name": "Green Tea",
  "origin": "India"
}
```

**Response**

```json
{
  "id": 1,
  "name": "Green Tea",
  "origin": "India"
}
```

---

### PUT /teas/{tea_id}

Updates an existing tea.

**Request Body**

```json
{
  "id": 1,
  "name": "Masala Tea",
  "origin": "India"
}
```

**Response**

```json
{
  "id": 1,
  "name": "Masala Tea",
  "origin": "India"
}
```

---

### DELETE /teas/{tea_id}

Deletes a tea.

**Response**

```json
{
  "message": "Tea deleted"
}
```

## Example Workflow

### Create Tea

```http
POST /teas
```

```json
{
  "id": 1,
  "name": "Green Tea",
  "origin": "India"
}
```

### Get All Teas

```http
GET /teas
```

### Update Tea

```http
PUT /teas/1
```

```json
{
  "id": 1,
  "name": "Black Tea",
  "origin": "Assam"
}
```

### Delete Tea

```http
DELETE /teas/1
```

## Notes

- Data is stored in memory using a Python list.
- Data will be lost when the server restarts.
- Suitable for learning FastAPI CRUD operations.
- For production use, integrate a database such as MySQL, PostgreSQL, or MongoDB.

## Author

**Suraj Maurya**

Built using FastAPI for learning REST API development.