# Setup

## Requirements
- Python 3.10+
- pip

## Install
```bash
pip install -r requirements.txt
```

## Database and Runserver
```bash
python manage.py migrate
python manage.py runserver
```

## Load Testing (Locust)
1. Install Locust (if not already in requirements):
   ```bash
   pip install locust
   ```
2. Run Locust from the repository root:
   ```bash
   locust -f locustfile.py
   ```
3. Open the Locust web UI at http://localhost:8089.

Note: The repository also contains `Software_lab/locustfile.py`. Use the one that matches the endpoints configured in your running server.

## MkDocs
```bash
pip install mkdocs mkdocs-material
mkdocs serve
```
Open http://127.0.0.1:8000 to view the docs.
