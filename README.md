# FastAPI and Uvicorn Installation on Windows

This guide provides instructions on how to set up a Python virtual environment, install FastAPI and Uvicorn, and run a basic FastAPI application on a Windows operating system.

## Prerequisites

- Python 3.6+ installed and added to your system's PATH.

## 1. Create a Virtual Environment

Open your command prompt or terminal and navigate to your project directory. Then, run the following command to create a virtual environment named `venv`:

```bash
python -m venv venv
```

## 2. Activate the Virtual Environment

To activate the virtual environment, execute the following script:

```bash
.\venv\Scripts\activate
```

Your command prompt should now be prefixed with `(venv)`, indicating that the virtual environment is active.

## 3. Install FastAPI and Uvicorn

With the virtual environment active, use `pip` to install FastAPI and Uvicorn:

```bash
pip install fastapi uvicorn
```

## 4. Create a Basic FastAPI Application

Create a file named `main.py` and add the following code:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def read_root():
    return {"Hello": "World"}
```

## 5. Run the Application

To run the application, use the following command in your terminal:

```bash
uvicorn main:app --reload
```

Uvicorn will start a local server, and you can access your application at `http://127.0.0.1:8000` in your web browser. The `--reload` flag enables auto-reloading, so the server will restart automatically when you make changes to your code.