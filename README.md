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

The project files are in the flask-redis folder. 

<img width="1360" height="680" alt="project-structure" src="https://github.com/user-attachments/assets/b4bdc9fa-f053-4fb8-b55d-24bbda5cde5d" />

## How the app works

- / shows a welcome message
- /count adds 1 to the visit count in Redis and shows the new number
- Flask connects to Redis using the hostname redis, which matches the service name in docker-compose.yml
- The visit count is stored in Redis as a key-value pair: the key is "visits" and the value is the number of visits
- Each time "/count" is visited, "r.incr("visits")" adds 1 to that value. If the key doesn't exist yet, Redis creates it at 0 first. The operation is atomic, so simultaneous visits don't lose counts
- The Flask Dockerfile installs the dependencies before copying the code, so Docker can cache that step and rebuilds are faster
- Redis data is stored in a named volume (redis-data), so the count isn't lost when the containers are removed
