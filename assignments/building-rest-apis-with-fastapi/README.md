# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI to practice defining endpoints, handling path parameters, and validating request data.

## 📝 Tasks

### 🛠️ Create and Run a FastAPI Application

#### Description

Create a FastAPI application in `main.py` and add a welcome endpoint so you can run and explore your API.

#### Requirements

Completed program should:

- Install FastAPI and Uvicorn using `pip install fastapi uvicorn`.
- Create a FastAPI app and define a `GET /` endpoint that returns a JSON welcome message.
- Run the app with `uvicorn main:app --reload`.
- Make the interactive API documentation available at `/docs`.

### 🛠️ Add Endpoints to Read Books

#### Description

Add endpoints that let clients retrieve all books in an in-memory collection or retrieve one book by its ID.

#### Requirements

Completed program should:

- Store at least two books in a Python list, each with a unique integer `id`, a `title`, and an `author`.
- Return all books from `GET /books`.
- Return the matching book from `GET /books/{book_id}`.
- Return an HTTP 404 response when the requested book ID does not exist.

### 🛠️ Add an Endpoint to Create Books

#### Description

Let clients add a book by sending JSON data to the API, using a Pydantic model to validate the request.

#### Requirements

Completed program should:

- Define a request model with required `title` and `author` string fields.
- Accept new books through `POST /books` and assign each one a unique integer ID.
- Add each valid book to the in-memory collection and return the created book with HTTP status 201.
- Reject requests with missing or incorrectly typed required fields with a validation error.
