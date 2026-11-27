# Task Desk

Minimal English-language frontend in a single HTML file. No frontend dependencies.

Serve `index.html` at `/` from your backend. All API requests use the same origin.

## REST API contract

| Method | Path | Response |
| --- | --- | --- |
| GET | /api/tasks | 200: paginated task list |
| GET | /api/tasks/stats | 200: global task statistics |
| POST | /api/tasks | 201: created task |
| PATCH | /api/tasks/{id} | 200: updated task |
| DELETE | /api/tasks/{id} | 204: empty body |

Define the static /stats route before /{id} in FastAPI.

### Task

```json
{
  "id": 1,
  "title": "Learn FastAPI",
  "description": "Implement a REST API",
  "category": "Study",
  "priority": "high",
  "due_date": "2026-12-01",
  "completed": false
}
```

POST accepts title, description, category, priority, due_date. Generate the ID on the server, default completed to false. PATCH accepts partial updates to those fields and completed. Category and due_date can be null. Priority is low, medium or high. Due date uses YYYY-MM-DD.

### List

GET /api/tasks?limit=10&offset=0&sort=created_desc

Optional query parameters:

- q: case-insensitive search over title and description
- status: open, completed, overdue
- priority: low, medium, high
- category: case-insensitive exact category match
- sort: created_desc (newest first), due_asc (nulls last), priority_desc (high first), title_asc
- limit: page size
- offset: number of matching rows to skip

Apply filters before counting and pagination. Use a stable tie-breaker when sorting.

```json
{"items": [{"id": 1, "title": "Learn FastAPI", "description": "", "category": null, "priority": "medium", "due_date": null, "completed": false}], "total": 1}
```

### Statistics

GET /api/tasks/stats returns global counts, independent of list filters.

```json
{"total": 12, "open": 7, "completed": 5, "overdue": 2}
```

Overdue means incomplete and due_date earlier than today's date in your application's chosen timezone.

### Errors

Use appropriate HTTP status codes (400/422 for invalid input, 404 for unknown ID, etc.). A JSON body with a string `detail` is displayed by the frontend.

## Running

A static server can display the UI:

```powershell
python -m http.server 8000
```

Open http://localhost:8000. API errors are expected until the backend is implemented.

For FastAPI, serve the HTML at / and run:

```powershell
uvicorn main:app --reload
```

The backend is intentionally not implemented.
