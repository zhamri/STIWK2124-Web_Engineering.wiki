### Goal

To provide students with foundational knowledge and hands-on skills to automate the deployment and operations of web applications using modern DevOps practices and tools.

### 🎯 Learning Objectives
Students will be able to:
1. Explain the principles and lifecycle of DevOps.
1. Containerise web applications using Docker.
1. Write and use Dockerfiles and docker-compose for full-stack deployments.
1. Configure Nginx as a reverse proxy with HTTPS using Certbot.
1. Automate builds and deployments using GitHub Actions or similar CI/CD tools.
1. Deploy and monitor applications on cloud platforms like AWS, GCP or DigitalOcean.

### 📌 Topics to Cover
Week 13: Containerization & Reverse Proxy
| Topic                              | Description                                       |
| ---------------------------------- | ------------------------------------------------- |
| Introduction to DevOps             | Principles, CI/CD pipelines, deployment lifecycle |
| Docker Basics                      | Images, containers, Dockerfiles                   |
| Dockerizing Spring Boot & Angular  | Multi-container app with `docker-compose`         |
| Nginx as Reverse Proxy             | Forwarding traffic to backend/frontend            |
| HTTPS with Certbot (Let's Encrypt) | Free SSL setup for web apps                       |

Week 14: CI/CD & Cloud Deployment
| Topic                       | Description                                        |
| --------------------------- | -------------------------------------------------- |
| CI/CD Concepts              | Automation, integration, and delivery              |
| GitHub Actions for CI/CD    | Building and deploying from GitHub                 |
| DigitalOcean Deployment     | Droplet setup, firewall, domain, and SSL           |
| Monitoring & Logging Basics | Log access, uptime monitoring, troubleshooting     |
| DevOps Best Practices       | Secrets management, rollback strategy, scalability |


### 💪 Hands-on Activity
Week 1:
1. Containerise Angular and Spring Boot apps with Docker.
1, Use docker-compose to run both in isolated containers.
1. Configure Nginx to serve frontend and proxy backend.
1. Add HTTPS support using Certbot.

Week 2:
1. Create a GitHub Action to build and push Docker images.
1. Deploy full-stack app to a DigitalOcean droplet.
1. Configure DNS and verify HTTPS access.
1. Optional: Set up health check and basic logging.

### 🛠️ Tools to Use
| Category         | Tool / Technology       |
| ---------------- | ----------------------- |
| Containerization | Docker, Docker Compose  |
| Web Server       | Nginx                   |
| SSL              | Certbot (Let’s Encrypt) |
| CI/CD            | GitHub Actions          |
| Cloud            | DigitalOcean            |
| Monitoring       | UptimeRobot, Log Viewer |


### 📚 Suggested Readings/Videos
1. Docker
   * https://docs.docker.com/
   * https://dockerlabs.collabnix.com/docker/cheatsheet/
   * https://hub.docker.com/
1. DevOps
   * https://en.wikipedia.org/wiki/DevOps
   * https://en.wikipedia.org/wiki/DevOps_Research_and_Assessment
1. GitHub Action
   * https://docs.github.com/en/actions
1. Nginx Reverse Proxy Setup
1. Traversy Media: Docker Crash Course
1. DigitalOcean: How to Deploy a Docker App with Nginx & Certbot

