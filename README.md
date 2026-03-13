# Flask Docker App – DevOps Academy Task B

A simple Python Flask web application packaged into a Docker image using a multi-stage build.

---

## Project Structure

```
flask-docker-app/
├── app.py               # Flask application
├── requirements.txt     # Python dependencies
├── Dockerfile           # Multi-stage Docker build
├── docker-compose.yml   # Docker Compose config
└── README.md
```

---

## How to Run

### Option 1 – Docker Compose (recommended)

```bash
docker-compose up --build
```

Then open: [http://localhost:5000](http://localhost:5000)

### Option 2 – Docker manually

```bash
docker build -t flask-app .
docker run -p 5000:5000 flask-app
```

---

## Endpoints

| Route     | Description              |
|-----------|--------------------------|
| `/`       | Home page                |
| `/health` | Health check (returns JSON) |

---

## Key Concepts Used

- **Multi-stage Docker build** – separates dependency installation from the final image to keep it small
- **EXPOSE** – documents which port the app listens on
- **docker-compose.yml** – defines the service, port mapping, and restart policy
- **python:3.11-slim** – lightweight base image

---

## Author

DevOps Academy Assignment – Section 1, Task B
