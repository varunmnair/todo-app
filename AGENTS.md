# AGENTS.md - Developer Guidelines

This document provides guidelines for agents working on this todo application.

## Project Overview

- **Stack**: Python Flask backend + Vanilla HTML/CSS/JS frontend
- **Data Storage**: LocalStorage (browser) + in-memory Python list
- **Purpose**: Todo list management with categories, priorities, and due dates

---

## 1. Commands

### Running the Application

```bash
# Start Flask backend (serves API + static files)
python app.py

# Or serve just the frontend
python -m http.server 8000
```

### Linting (Python)

```bash
# Install flake8
pip install flake8

# Lint all Python files
flake8 .

# Lint specific file
flake8 app.py
```

### Testing

This project currently has no automated tests. When adding tests:

```bash
# Install pytest
pip install pytest

# Run all tests
pytest

# Run a single test file
pytest tests/test_app.py

# Run a single test function
pytest tests/test_app.py::test_get_tasks
```

---

## 2. Code Style Guidelines

### Python (Flask)

#### Imports
- Standard library first, then third-party, then local
- Use explicit imports (no `from x import *`)
- Group: stdlib → third-party → local, with blank lines between groups

#### Formatting
- 4 spaces per indentation level
- Maximum line length: 100 characters
- Use blank lines sparingly (2 between top-level definitions)
- No trailing whitespace

#### Naming Conventions
- **Variables/functions**: `snake_case` (e.g., `get_tasks`, `task_list`)
- **Classes**: `PascalCase` (e.g., `TaskService`, `ApiError`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `MAX_TASKS`)
- **Files**: `snake_case.py`

#### Types
- Use type hints for function signatures
- Prefer explicit types over `Any`

```python
def get_task(task_id: int) -> dict | None:
    for task in tasks:
        if task['id'] == task_id:
            return task
    return None
```

#### Error Handling
- Return appropriate HTTP status codes (200, 201, 404, 400, 500)
- Use try/except for operations that may fail
- Return error responses as JSON: `{'error': 'message'}`

#### Flask Routes
- Use appropriate HTTP methods (GET, POST, PUT, DELETE)
- Use `<int:var>` for integer path parameters
- Return 201 for created resources, 204 for deletes

---

### HTML/CSS/JavaScript

#### HTML
- Use semantic HTML5 elements (`<header>`, `<main>`, `<section>`)
- Include `viewport` meta tag for responsive design
- Use `label` elements with `for` attributes

#### CSS
- Use meaningful class names (e.g., `.task-item`, `.form-group`)
- Avoid deeply nested selectors (max 3 levels)
- Use CSS variables for colors and spacing
- Prefer flexbox/grid over floats

#### JavaScript
- Use `const` by default, `let` when reassignment needed, never `var`
- Use strict equality (`===` and `!==`)
- Prefer template literals over string concatenation
- Use descriptive variable names

```javascript
// Correct
const taskList = document.getElementById('taskList');
const newTask = { id: generateId(), title: title.value, completed: false };
```

#### Naming (JS)
- Variables/functions: `camelCase` (e.g., `getTasks`, `taskList`)
- Classes: `PascalCase` (e.g., `TaskManager`)
- DOM elements: prefix with type (e.g., `btnSubmit`, `inputTitle`)

---

## 3. Git Conventions

- Use clear, descriptive commit messages
- Start with verb: "Add feature", "Fix bug", "Update documentation"
- Keep commits atomic (one concern per commit)

---

## 4. File Organization

```
todo-app/
├── app.py              # Flask backend (API routes)
├── index.html          # Frontend entry point
├── static/             # Additional static files
├── tests/              # Test files (when added)
└── AGENTS.md          # This file
```

---

## 5. Adding New Features

1. **Backend**: Add route in `app.py`, return JSON responses
2. **Frontend**: Add UI in `index.html`, use `fetch()` for API calls
3. **Data**: Store in localStorage for persistence
4. **Testing**: Add pytest tests in `tests/` directory
5. **Validation**: Validate inputs on both client and server side

---

## 6. Dependencies

- Flask: `pip install flask`
