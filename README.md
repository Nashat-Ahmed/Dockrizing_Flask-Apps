# Flask Docker Example

This repository contains a simple Flask web application that is dockerized and ready to be pushed to Docker Hub.

## Getting Started

These instructions will help you set up and run the Flask application locally, build a Docker image, and push it to Docker Hub.

### Prerequisites

- Python 3.x
- Docker
- Docker Hub account

### Installation

1. **Clone the Repository**

   ```bash
   git clone https://github.com/Nashat-Ahmed/test/tree/main/flaskapp
   cd flaskapp

### Set Up a Virtual Environment
- python3 -m venv venv
- source venv/bin/activate

### Install Flask
- pip install -r requirements.txt

### Run Flask App
- python app.py

### Create a Dockerfile & Build the docker image
- docker build -t flaskapp .


### Run the docker image
- docker run -p 5000:5000 flaskapp

### Log in to Docker Hub
- docker login

### Tag the image
- docker tag flaskapp nashaat111/myflaskapp1:nas

### pushing to Docker Hub
- docker push nashaat111/myflaskapp1:nas



---

## Project overview

A collection of Docker practice projects:

| Folder | What it is |
| --- | --- |
| `flaskapp/` | A small Flask web app (`Hello, Nashaat!` on port 5000) packaged with a Dockerfile |
| `APPS/` | A To-Do list app: Node.js and Express backend, React frontend and MongoDB, started together with Docker Compose |
| `Dockerfile`, `data_processor.py` | A minimal Python script container |
| `Jenkinsfile`, `simpleproject/` | Jenkins pipelines that clone, build, test, push and clean up a Docker image |

### The problem and the solution

**Problem:** apps with several parts (frontend, API, database) are hard to start and share, and "it works on my machine" breaks them elsewhere.

**Solution:** each part runs in its own container, Docker Compose connects them with one command, and a Jenkins pipeline builds and publishes the image automatically.

### Tech stack

Docker, Docker Compose, Flask (Python), Node.js, Express, Mongoose, MongoDB, React, Jenkins.

### Architecture (To-Do app in `APPS/`)

```mermaid
flowchart LR
    U[User browser] --> F[frontend - React build served by serve, port 3000]
    F -->|REST /todos| B[backend - Express, port 4000]
    B -->|Mongoose| M[(mongodb - port 27017, volume mongo-data)]
```

### Install and run

Prerequisites: Git, Docker and Docker Compose. For `flaskapp/` without Docker: Python 3.

```bash
git clone https://github.com/Nashat-Ahmed/Dockrizing_Flask-Apps.git
cd Dockrizing_Flask-Apps
```

**To-Do app (Docker Compose):**

```bash
cd APPS
docker-compose up --build        # start mongodb, backend and frontend
docker-compose ps                # check status
docker-compose logs -f backend   # follow backend logs
docker-compose down              # stop (add -v to also delete the database volume)
```

Open http://localhost:3000. The API is at http://localhost:4000/todos (`GET` lists to-dos, `POST` with JSON `{"text": "..."}` adds one).

**Flask app (Docker):**

```bash
cd flaskapp
docker build -t flaskapp .
docker run -p 5000:5000 flaskapp
curl http://localhost:5000       # Hello, Nashaat!
```

**Flask app (without Docker):**

```bash
cd flaskapp
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

**Python script container:**

```bash
docker build -t data-processor .
docker run --rm data-processor   # prints: Hello from data_processor.py
```

**Push an image to Docker Hub:**

```bash
docker login
docker tag flaskapp <your-dockerhub-user>/flaskapp:latest
docker push <your-dockerhub-user>/flaskapp:latest
```

### Jenkins pipeline stages

Clone Repository, Build Docker Image, Run Tests (`pytest` inside the image), Push to Docker Hub (credential ID `docker-hub-repo`), Clean Up (`docker rmi`).

### Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Backend cannot reach MongoDB | The backend connects to host `mongodb`, which only exists inside the Compose network | Start everything with `docker-compose up` from `APPS/`. Do not run the backend alone |
| `port is already allocated` | Port 3000, 4000, 5000 or 27017 is in use | Stop the other process, or change the left side of the `ports` mapping |
| Frontend loads but the list is empty or errors | The backend is not up yet | Check `docker-compose logs backend`, then refresh |
| Old data still shows after changes | The `mongo-data` volume keeps the database | `docker-compose down -v` to reset it |
| Jenkins "Run Tests" stage fails | The `pytest` command finds no tests or `pytest` is not installed in the image | Add tests and `pytest` to `requirements.txt`, or remove the stage for projects without tests |
| Jenkins cannot clone or push | Wrong repository URL, or the `docker-hub-repo` credential is missing | Check the `git url` in the Jenkinsfile and create the credential in Jenkins |
| `docker: permission denied` | Your user is not in the `docker` group | `sudo usermod -aG docker $USER`, then log out and in |

### Screenshots

> Add real screenshots here. Suggested: the To-Do app in the browser, `docker-compose ps`, the Flask app response, and the Jenkins stage view.
>
> **Placeholder:** To-Do app
>
> **Placeholder:** `docker-compose ps` output
