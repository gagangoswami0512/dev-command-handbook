#  FastAPI Commands & Development Guide

A practical reference for creating, running, testing, and debugging APIs using FastAPI and Uvicorn.

## 1. Install FastAPI

```bash
pip install fastapi
pip install "uvicorn[standard]"
```

Install both together:

```bash
pip install "fastapi[standard]"
```

Check installed packages:

```bash
pip show fastapi
pip show uvicorn
pip list
```

## 2. Create a Basic FastAPI Application

Create `main.py`:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {"message": "Welcome to FastAPI"}
```

## 3. Run the FastAPI Server

Start the development server:

```bash
uvicorn main:app
```

Specify the host and port:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

Make the API accessible from other devices or containers:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Enable automatic reload during development:

```bash
uvicorn main:app --reload
```

Use a custom port with reload:

```bash
uvicorn main:app --reload --port 8080
```

### Understanding `uvicorn main:app`

- `uvicorn`: ASGI server.
- `main`: Python file (`main.py`).
- `app`: FastAPI application instance.
- `--reload`: Automatically restarts the server when code changes.

## 4. Access API Documentation

Once the server is running:

| URL | Purpose |
|---|---|
| `http://127.0.0.1:8000` | Root endpoint |
| `http://127.0.0.1:8000/docs` | Interactive Swagger UI |
| `http://127.0.0.1:8000/redoc` | ReDoc documentation |
| `http://127.0.0.1:8000/openapi.json` | OpenAPI schema |

## 5. HTTP Methods and Routes

```python
@app.get("/users")
def get_users():
    return {"users": ["Aman", "Rahul"]}

@app.post("/users")
def create_user():
    return {"message": "User created"}

@app.put("/users/{user_id}")
def update_user(user_id: int):
    return {"message": f"User {user_id} updated"}

@app.delete("/users/{user_id}")
def delete_user(user_id: int):
    return {"message": f"User {user_id} deleted"}
```

Common HTTP methods:

- `GET`: Retrieve data.
- `POST`: Create data.
- `PUT`: Replace or update data.
- `PATCH`: Partially update data.
- `DELETE`: Delete data.

## 6. Path Parameters

Path parameters are included directly in the URL.

```python
@app.get("/products/{product_id}")
def get_product(product_id: int):
    return {"product_id": product_id}
```

Example request:

```text
GET /products/10
```

FastAPI automatically validates the parameter type.

## 7. Query Parameters

Query parameters are passed after `?` in the URL.

```python
@app.get("/search")
def search_products(keyword: str, limit: int = 10):
    return {
        "keyword": keyword,
        "limit": limit
    }
```

Example:

```text
/search?keyword=laptop&limit=5
```

## 8. Request Body Using Pydantic

Define a model to validate incoming JSON data.

```python
from pydantic import BaseModel

class Student(BaseModel):
    name: str
    age: int
    branch: str

@app.post("/students")
def create_student(student: Student):
    return {
        "name": student.name,
        "age": student.age,
        "branch": student.branch
    }
```

Example JSON request:

```json
{
    "name": "Gagan",
    "age": 20,
    "branch": "CSE AI-DS"
}
```

## 9. Upload Files

```python
from fastapi import UploadFile, File

@app.post("/upload")
async def upload_file(file: UploadFile = File(...)):
    return {
        "filename": file.filename,
        "content_type": file.content_type
    }
```

Install the required dependency:

```bash
pip install python-multipart
```

## 10. Return HTTP Errors

```python
from fastapi import HTTPException

@app.get("/users/{user_id}")
def get_user(user_id: int):
    if user_id != 1:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return {"user_id": user_id}
```

## 11. Run FastAPI from Python

```python
import uvicorn

if __name__ == "__main__":
    uvicorn.run("main:app", host="127.0.0.1", port=8000, reload=True)
```

For reload mode, use an import string and keep the `uvicorn.run()` call inside the main guard.

## 12. Useful Development Commands

Check Python version:

```bash
python --version
```

Check Uvicorn version:

```bash
uvicorn --version
```

Check installed FastAPI package:

```bash
pip show fastapi
```

Generate requirements:

```bash
pip freeze > requirements.txt
```

Install project dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
uvicorn main:app --reload
```

## 13. Common Errors and Fixes

| Error | Possible solution |
|---|---|
| `ModuleNotFoundError: fastapi` | Install FastAPI in the active environment |
| `ModuleNotFoundError: uvicorn` | Install Uvicorn |
| `Address already in use` | Use another port or stop the process using that port |
| `Error loading ASGI app` | Check the module and app variable names |
| `422 Unprocessable Entity` | Check request body, parameter types, and required fields |
| `404 Not Found` | Check the endpoint URL and HTTP method |

## 14. FastAPI with Docker

A common command for running a FastAPI application inside a container:

```bash
docker run -p 8000:8000 my-fastapi-app
```

Inside the container, run Uvicorn using:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

The `0.0.0.0` host allows the application to accept connections through the container's network interface.

## 15. Quick Development Workflow

```bash
# Activate virtual environment
source .venv/bin/activate

# Install dependencies
pip install "fastapi[standard]"

# Start development server
uvicorn main:app --reload

# Open API documentation
# http://127.0.0.1:8000/docs

# Save dependencies
pip freeze > requirements.txt
```

## Best Practices

- Use Pydantic models to validate request data.
- Keep routes and business logic organized.
- Use environment variables for configuration and secrets.
- Use HTTP status codes appropriately.
- Use `--reload` during development, not production.
- Bind to `0.0.0.0` when running inside Docker.
- Use a virtual environment for each project.
