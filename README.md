# Docker Django PostgreSQL Nginx

A practice project demonstrating how to run a Django application with PostgreSQL and Nginx using Docker and Docker Compose.

## Technologies

- Python
- Django
- PostgreSQL
- Nginx
- Docker
- Docker Compose

## Project Structure

- Dockerfile — Docker image configuration for the Django application.
- docker-compose.yml — configuration for running Django, PostgreSQL and Nginx containers.
- nginx/ — Nginx configuration.
- config/ — Django project configuration.
- manage.py — Django command-line utility.
- requirements.txt — Python dependencies.
- .gitignore — files and directories excluded from Git.

## Running the Project

Build and start the containers:

`bash
docker compose up -d --build
Check running containers:
docker compose ps
Run Django migrations:
docker compose exec web python manage.py migrate
Open the application in a browser:
http://localhost
Stop the Project
docker compose down
Purpose
The project was created to practice containerizing a Django application and configuring communication between Django, PostgreSQL and Nginx using Docker Compose.
