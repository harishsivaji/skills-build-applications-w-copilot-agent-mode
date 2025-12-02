# OctoFit Tracker — Setup

Follow these steps to create the Python virtual environment and install required packages for the backend. Per project instructions, do not change directories when running commands; point to the paths shown.

1. Create a Python virtual environment for the backend:

```bash
python3 -m venv octofit-tracker/backend/venv
```

2. Activate the virtual environment and install the pinned requirements:

```bash
source octofit-tracker/backend/venv/bin/activate
pip install -r octofit-tracker/backend/requirements.txt
```

Notes:
- Public ports: `8000` (backend), `3000` (frontend). Private port: `27017` (MongoDB).
- Use Django ORM for database structure and data — avoid direct MongoDB scripts.
- To check whether `mongod` is running: `ps aux | grep mongod`.
