# Flask App with Docker, Jenkins and Monitoring

A small practice project. A simple Flask app is packaged with Docker, and
Docker Compose runs the tools around it: Jenkins for CI/CD, SonarQube with
PostgreSQL for code quality, Prometheus and Grafana for monitoring, and
Nginx as a reverse proxy in front of them. Ansible is used to deploy the
app container to an EC2 server.

## What is in this project

- `app.py` - Flask app with two routes: `/` and `/health`
- `Dockerfile` - builds the Flask app image
- `docker-compose.yml` - Jenkins, SonarQube, PostgreSQL, Prometheus,
  Grafana and Nginx
- `jenkins/Dockerfile` - Jenkins image with Docker and Python installed
- `Jenkinsfile` - pipeline: checkout, test with pytest, build the Docker
  image, push it to Docker Hub, then deploy with Ansible
- `ansible/` - playbook and inventory to install Docker on EC2 and run
  the app container on port 5000
- `nginx/nginx.conf` - routes `/jenkins`, `/sonar` and `/grafana/` to the
  matching services
- `prometheus/prometheus.yml` - Prometheus scrape config
- `grafana/provisioning/` - Grafana datasource file for Prometheus
- `tests/test_app.py` - a small pytest test

## Tools used

Python, Flask, Docker, Docker Compose, Jenkins, Ansible, Nginx,
SonarQube, PostgreSQL, Prometheus, Grafana.

## How to run

First create a `.env` file in this folder with your own passwords:

```
POSTGRES_PASSWORD=your-postgres-password
GF_SECURITY_ADMIN_PASSWORD=your-grafana-admin-password
```

Then start the stack:

```
docker compose up -d
```

- Nginx: http://localhost (paths `/jenkins`, `/sonar`, `/grafana/`)
- Jenkins: http://localhost:8080
- SonarQube: http://localhost:9001
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000

To run only the Flask app:

```
docker build -t myapp:latest .
docker run -d -p 5000:5000 myapp:latest
```

Then open http://localhost:5000 or http://localhost:5000/health.

## Before using the pipeline and deploy

- Add a Docker Hub username/password credential in Jenkins with the ID
  `dockerhub`. The pipeline reads it from Jenkins, nothing is hardcoded.
- Put your EC2 server details in `ansible/inventory.ini` (it has
  placeholders now). `ansible/inventory.ini.example` shows the format.
- The Ansible playbook pulls the image `myapp:latest`. Change it to your
  own Docker Hub image name before deploying.

## What I practiced

Writing a Dockerfile and a Compose file with several services, putting a
reverse proxy in front of them, writing a basic Jenkins pipeline with
test, build, push and deploy stages, using Jenkins credentials instead of
hardcoded passwords, and deploying a container to a server with Ansible.
