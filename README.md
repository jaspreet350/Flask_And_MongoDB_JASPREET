# Flask & MongoDB Atlas DevOps Assignment

A two-service Flask application split into a **Frontend** service (port `8000`) and a **Backend** service (port `9000`), backed by **MongoDB Atlas** and a file-backed `/api` endpoint.

---

## Architecture Overview

- **Frontend Service (`frontend/app.py` — Port `8000`)**
  - `GET /`: Renders `templates/index.html` with the current day and time, form inputs, and a **View Data** button.
  - `POST /submit`: Forwards form data to the backend (`http://localhost:9000/submit`). Redirects to `/success` (`"Data submitted successfully"`) on success, or re-renders `/` with an inline error message on failure without redirecting.
  - `GET /success`: Renders `templates/success.html` confirming submission.
  - `GET /get-data`: Fetches stored records from `http://localhost:9000/view` and returns JSON.

- **Backend Service (`backend/app.py` — Port `9000`)**
  - `GET /api`: Reads and validates `data.json` from `app.root_path` and returns a JSON list (`200`), or returns `404` if missing and `500` if invalid JSON or not a list.
  - `POST /submit`: Inserts submitted form data into the `flask-tutorials` collection inside the `test` database on MongoDB Atlas.
  - `GET /view`: Queries records from `flask-tutorials`, removes internal `_id` fields (and converts any `ObjectId` values to strings), and returns `{"data": records}`.

---

## Project Structure

```text
flask_assignment/
├── backend/
│   ├── app.py
│   ├── data.json
│   └── .env              # Not committed to Git (contains MONGO_URI)
├── frontend/
│   ├── app.py
│   └── templates/
│       ├── index.html
│       └── success.html
├── .gitignore
└── README.md
