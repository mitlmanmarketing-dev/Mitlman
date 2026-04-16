# FastAPI Documentation

## Overview
FastAPI is a modern, fast (high-performance), web framework for building APIs with Python 3.6+ based on standard Python type hints.

## Features
- Fast: Very high performance, on par with NodeJS and Go (thanks to Starlette and Pydantic).
- Easy: Designed to be easy to use.
- Short: Minimize code duplication.

## Installation
```bash
pip install fastapi[all]
```

## Quickstart
### Create a simple API
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def read_root():
    return {"Hello": "World"}
```

### Run the API Server
```bash
uvicorn main:app --reload
```

## Path Parameters
```python
@app.get("/items/{item_id}")
async def read_item(item_id: int):
    return {"item_id": item_id}
```

## Query Parameters
```python
@app.get("/items/)")
async def read_item(q: str = None):
    return {"q": q}
```

## Response Model
```python
from pydantic import BaseModel

class Item(BaseModel):
    id: int
    name: str
    price: float
    is_offer: bool = None

@app.post("/items/)")
async def create_item(item: Item):
    return item
```

## Conclusion
FastAPI helps in building APIs quickly and efficiently. Check out the documentation for more advanced usages.