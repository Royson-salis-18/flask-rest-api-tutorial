# Flask REST API Tutorial (`flask-rest-api-tutorial`)

A lightweight RESTful user-management API built with **Flask**, **Flask-RESTful**, and **Flask-SQLAlchemy** backed by SQLite (`database.db`).


## Real-World Application & Why It Exists

Small internal tools and prototype web apps often need a minimal, self-contained user CRUD service without heavyweight database infrastructure.

- **Problem solved**: Demonstrates a clean, validated REST API backed by local SQLite storage ready to plug into any frontend.

---

## Architecture

![Architecture](docs/architecture.svg)

---

## Use Case & Endpoints

- `UserModel` (`id`, `name`, `email`) persisted in SQLite via `create_db.py`.
- `Users` and `User` `Resource` classes in `api.py` with `reqparse` input validation and `@marshal_with(userFields)` JSON serialization.

---

## Tech Stack

- Python, Flask `3.1.2`, Flask-RESTful, Flask-SQLAlchemy, SQLite

---

## Setup & Usage

```bash
git clone https://github.com/Royson-salis-18/flask-rest-api-tutorial.git
cd flask-rest-api-tutorial
pip install -r requirements.txt
python3 create_db.py
python3 api.py
```
