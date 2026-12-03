# Deploying a Flask App with a Redis Database using Docker Compose

## Project Summary 

I built a small Flask web app that counts page visits using Redis as a key-value store. The Flask app and Redis each run in their own container, with their own Dockerfile, and I used Docker Compose to run both together.

This project gave me hands-on practice with writing Dockerfiles, container networking, volumes for persistent data and running a multi-container app with Docker Compose.

## Technologies used 

- **Docker**: Containerising the app
- **Docker Compose**: Running both containers together
- **Python / Flask**: The web app
- **Redis**: Stores the visit count
- **VS Code**: Editor and integrated terminal
- **Linux (Arch)**: The OS the containers ran on

## Project Structure

<img width="2760" height="1640" alt="flask_redis_project_structure_dark" src="https://github.com/user-attachments/assets/d14d773d-68f0-4ca6-851a-846af2a83432" />

## How the app works

- / shows a welcome message
- /count adds 1 to the visit count in Redis and shows the new number
- The counter uses Redis incr, which creates the key if it doesn't exist and is atomic, so simultaneous visits don't lose counts
- The Flask Dockerfile installs the dependencies before copying the code, so Docker can cache that step and rebuilds are faster
- Redis data is stored in a named volume (redis-data), so the count isn't lost when the containers are removed


