# DSO101: Continuous Integration and Continuous Deployment

**BE in Software Engineering**  
Royal University of Bhutan, College of Science and Technology

**Student:** Gayley Choden  
**Student ID:** 02240340

---

## Introduction

Continuous Integration (CI) and Continuous Deployment (CD) are popular methodologies in software development, helping developers automate different phases of application development and delivery. CI focuses on continuously integrating code changes and automatically testing them, while CD handles automatically deploying those changes into a usable environment. These practices improve efficiency, reduce manual work, and help maintain software quality.

This report covers three practical exercises conducted during the course, each dealing with important concepts in Docker and CI/CD systems.

---

## Practical 1: Understanding Basic Docker Commands

### Objective
Become familiar with Docker fundamentals by downloading images, creating containers, and observing how containers function during execution and shutdown.

### Tools Used
- Docker
- Docker Hub
- Terminal / Command Line

### Procedure

1. Pulled Docker images (Ubuntu, Hello World) from Docker Hub to the local machine.
2. Ran the Hello World container to verify Docker installation — it displayed a message and stopped automatically.
3. Started a CentOS container in interactive mode to explore the shell environment inside the container.
4. Tested the `sleep` command to keep a container temporarily active.
5. Explored detached mode, where containers run in the background.
6. Inspected running and stopped containers, then removed unused containers and images.

### Result
Gained hands-on experience with essential Docker commands — pulling images, launching containers, monitoring status, and cleaning up unused resources. This exercise created a strong foundation for the later practicals.

---

## Practical 2: Dockerizing a Flask Application and Uploading to Docker Hub

### Objective
Package a simple Flask web application into a Docker container, run it locally on port 8080, and publish the image to Docker Hub.

### Tools Used
- Python / Flask
- Docker
- Docker Hub
- Localhost (port 8080)

### Procedure

**Step 1 — Create the Flask Application**  
A basic Flask application written in Python was created and stored inside a project folder.

**Step 2 — Write the Dockerfile**  
A Dockerfile was written using Python 3.10 as the base image. It created a working directory, copied project files, installed Flask, exposed port 8080, and set the Flask app as the startup command.

**Step 3 — Build and Run the Container**  
The Docker image was built from the Dockerfile and run as a container with port mapping on 8080. The Flask application was accessible at `localhost:8080` and ran successfully.

**Step 4 — Push to Docker Hub**  
The image was tagged with a Docker Hub username and pushed to a public repository, making it available for download on any machine.

### Result
The Flask application was successfully containerized and run locally. The image was uploaded to Docker Hub, demonstrating how applications can be packaged and shared as part of a CI/CD workflow.

---

## Practical 3: Running Jenkins in Docker with Persistent Storage

### Objective
Set up Jenkins inside a Docker container, expose it on port 8080, and mount a local folder for persistent storage so all Jenkins data is retained across container restarts.

### Tools Used
- Docker
- Jenkins (LTS Docker image)
- Local file system (host folder)

### Procedure

**Step 1 — Pull the Jenkins Docker Image**  
Pulled the official Jenkins LTS image from Docker Hub (most stable version for general use).

**Step 2 — Create a Local Folder for Jenkins Storage**  
Created a local folder named `jenkins_home` to serve as permanent storage for Jenkins data (jobs, settings, build history, plugins). Without this, all data would be lost when the container is removed.

**Step 3 — Run Jenkins with the Mounted Folder**  
Ran the Jenkins container in detached (background) mode, exposing port 8080. The `jenkins_home` folder was mounted as a Docker volume so all Jenkins data is saved to the local machine automatically. The container was also given a name for easy management.

> **Note:** Both the Flask application (Practical 2) and Jenkins use port 8080. Only one was run at a time to avoid port conflicts.

### Result
Jenkins was successfully installed and started inside Docker, accessible at `localhost:8080`. Persistent storage ensured all Jenkins data remains safe after container restarts, providing a working CI/CD server ready for future automation.

---

## Conclusion

| Practical | Topic | Key Takeaway |
|-----------|-------|--------------|
| 1 | Basic Docker Commands | Pulling images, managing containers and resources |
| 2 | Dockerizing a Flask App | Packaging and sharing apps via Docker Hub |
| 3 | Jenkins in Docker | Setting up a CI/CD server with persistent storage |

These three practicals built a clear, practical understanding of CI/CD fundamentals. The logical next step is writing a **Jenkinsfile** that automatically builds, tests, and deploys the application whenever source code changes are pushed.

---

## Technologies Used

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
