# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview
This lab sets up a Docker-based ticket system using Apache, Flask, and MariaDB.


# Prerequisites & Tech Used

- Docker
- Docker Compose
- Flask (Python)
- Apache
- MariaDB

# How to Run

1. docker compose up -d
2. Open http://localhost:80
3. Use the web interface or curl commands

# Testing
- Verified API health endpoint
- Created tickets via curl and web
- Confirmed data persistence after restart

# Screenshots
Screenshots are included in the repository.
