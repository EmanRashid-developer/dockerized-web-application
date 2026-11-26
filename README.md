<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7c1ac8e6-2837-4207-a9d1-305a8fa48316" /># dockerized-web-application
A beginner-friendly containerized web application built with Python Flask, Docker, and Docker Compose. Demonstrates Docker image creation, container management, port mapping, and multi-container application setup with MongoDB.

# Dockerized Web Application

A beginner-friendly containerized web application built using **Python Flask, Docker, and Docker Compose**. This project demonstrates the fundamentals of containerization, Docker image creation, container management, port mapping, and multi-container application setup using MongoDB.

The main goal of this project is to understand how web applications can be packaged, deployed, and managed using Docker.

---

## Project Overview

This project contains a simple Flask web application running inside a Docker container. Docker Compose is used to manage the web application and MongoDB database as separate services.

Instead of manually installing application dependencies on the host machine, Docker provides an isolated environment where the application can run consistently.

### Key Features

- Built a REST-based web application using Python Flask.
- Created a custom Docker image using a Dockerfile.
- Containerized the application using Docker.
- Configured port mapping to access the application through a web browser.
- Used Docker Compose to manage multiple services.
- Configured MongoDB as a separate container.
- Practiced Docker container lifecycle management.
- Used Docker volumes for persistent database storage.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web framework |
| Docker | Application containerization |
| Docker Compose | Multi-container management |
| MongoDB | Database service |
| Linux / Windows | Development environment |

---

## 📁 Project Structure

```text
dockerized-web-app/
│
├── app/
│   ├── app.py
│   └── requirements.txt
│
├── Dockerfile
├── compose.yaml
├── .dockerignore
└── README.md
```

---

## Prerequisites

Before running this project, make sure you have installed:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)
- A web browser

Make sure Docker Desktop is running before executing Docker commands.

---

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project directory:

```bash
cd dockerized-web-app
```

### Step 2: Build the Docker Image

Run the following command:

```bash
docker build -t my-web-app:1.0 .
```

This command builds a custom Docker image using the instructions defined in the Dockerfile.

### Step 3: Run the Application

To start the application as a Docker container:

```bash
docker run -d -p 5000:5000 --name my-container my-web-app:1.0
```

### Step 4: Access the Application

Open your browser and visit:

```text
http://localhost:5000
```

You should see a JSON response confirming that the application is running.

To check the health endpoint:

```text
http://localhost:5000/health
```

---

## Docker Compose Setup

Docker Compose allows multiple containers to be configured and managed together.

This project uses Docker Compose to run the Flask application and MongoDB database as separate services.

Start the services:

```bash
docker compose up -d
```

Check running services:

```bash
docker compose ps
```

View service logs:

```bash
docker compose logs
```

Stop the services:

```bash
docker compose down
```

The MongoDB database uses a named Docker volume to preserve its data when containers are recreated.

**Note:** The current Flask application provides basic endpoints. MongoDB is configured as a separate service; database connectivity and CRUD functionality can be added as a future enhancement.

---

## Useful Docker Commands

The following commands were used while developing and testing this project.

| Command | Description |
|---|---|
| `docker images` | Lists available Docker images |
| `docker ps` | Shows running containers |
| `docker ps -a` | Shows all containers |
| `docker build` | Builds a Docker image |
| `docker run` | Creates and starts a container |
| `docker start` | Starts an existing container |
| `docker stop` | Stops a running container |
| `docker restart` | Restarts a container |
| `docker logs` | Displays container logs |
| `docker rm` | Removes a container |
| `docker rmi` | Removes a Docker image |
| `docker compose up -d` | Starts Compose services |
| `docker compose down` | Stops and removes Compose containers |

---

## Learning Outcomes

Through this project, I gained practical experience with:

- Understanding Docker architecture and containerization.
- Creating and building custom Docker images.
- Writing Dockerfiles.
- Managing containers and their lifecycle.
- Understanding port mapping and container networking.
- Configuring multiple services using Docker Compose.
- Working with Docker volumes for persistent storage.
- Understanding how containerization simplifies application deployment.

---

## Future Improvements

- Implement MongoDB database connectivity.
- Add CRUD operations to the Flask application.
- Create environment variables for application configuration.
- Add health checks to Docker Compose services.
- Implement a CI/CD pipeline using GitHub Actions.
- Deploy the containerized application to a cloud platform.

---

## Author

**Eman Rashid**

Software Engineering Graduate | Aspiring DevOps Engineer

- GitHub:(https://github.com/EmanRashid-developer)
- LinkedIn: (https://www.linkedin.com/in/eman-designer)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Built as part of my hands-on learning journey in DevOps and containerization.**
