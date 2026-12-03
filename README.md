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

```mermaid
flowchart TD
    root["flask-redis/"]
    compose["docker-compose.yml<br/>runs the Flask and Redis containers together"]
    flask["flask/"]
    redis["redis/"]
    fdocker["Dockerfile<br/>builds the Flask image"]
    app["app.py<br/>the two routes and the Redis visit counter"]
    req["requirements.txt<br/>Python packages (flask, redis)"]
    rdocker["Dockerfile<br/>builds the Redis image"]

    root --> compose
    root --> flask
    root --> redis
    flask --> fdocker
    flask --> app
    flask --> req
    redis --> rdocker
```
