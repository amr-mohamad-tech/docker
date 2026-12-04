# Deploying a Flask App with a Redis Database using Docker Compose

## Project Summary 

I built a small Flask web app that counts page visits using Redis as a key-value store. The Flask app and Redis each run in their own container, and I used Docker Compose to run both together. I built the Flask image from my Dockerfile, and Redis runs from the official redis:latest image.

## Technologies used 

- **Docker**: Containerising the app
- **Docker Compose**: Running both containers together
- **Python / Flask**: The web app
- **Redis**: Stores the visit count
- **VS Code**: Editor and integrated terminal
- **Linux (Arch)**: The OS the containers ran on

## Project Structure

The project files are in the flask-redis folder. 

<img width="2720" height="1360" alt="project-structure" src="https://github.com/user-attachments/assets/24da777d-b889-4314-8804-a85fde93a543" />

## How the app works

- / shows a welcome message
- /count adds 1 to the visit count in Redis and shows the new number
- Flask connects to Redis using the hostname redis, which matches the service name in docker-compose.yml
- The visit count is stored in Redis as a key-value pair: the key is "visits" and the value is the number of visits
- Each time "/count" is visited, "r.incr("visits")" adds 1 to that value. If the key doesn't exist yet, Redis creates it at 0 first. The operation is atomic, so simultaneous visits don't lose counts
- The Dockerfile uses python:3.12-slim and installs the dependencies before copying the code, so Docker can cache that step and rebuilds are faster
- Redis data is stored in a named volume (redis-data), so the count isn't lost when the containers are removed

## Building and Deploying the Containers

- I went into the project folder:

  `cd flask-redis`
  
- I checked the compose file for errors:

  `docker compose config`

- I built the Flask image and started both containers in the background:

   `docker compose up --build -d ` (The "--build" flag rebuilds the image, and the "-d" flag runs the containers in the background)

  - I confirmed both containers were running:
    
   `docker compose ps`

<img width="1232" height="113" alt="image" src="https://github.com/user-attachments/assets/62feb07a-e0e3-4208-9b62-ee7d51f05db2" />


## Verifying the Application

- I visited `http:/localhost:5001/` and saw the welcome message

<img width="959" height="163" alt="image" src="https://github.com/user-attachments/assets/79c31f57-7753-4d00-b8da-dd7d6a7f1de2" />


- I visited `http:/localhost:5001/count` and refreshed a few times to watch the number go up

<img width="940" height="157" alt="image" src="https://github.com/user-attachments/assets/3f325d95-57c0-4e38-9a3d-cd67ba063c40" />

<img width="953" height="166" alt="image" src="https://github.com/user-attachments/assets/10c76926-1d15-4371-9baa-126a68404136" />


## Verifying Data Persistence:

- I stopped and removed the containers:

   `docker compose down`

- I started them again:

   `docker compose up -d`

- The count carried on from where it left off, because the data lives in the `redis-data` volume and not inside the container

<img width="940" height="156" alt="image" src="https://github.com/user-attachments/assets/1db7a071-35ed-41d2-bf8b-546f9b976a1b" />

## Key Takeaways

Through this project I gained practical experience in:

- **Docker:** I built a Flask image from my own Dockerfile, with the layers ordered (dependencies first, code last) so rebuilds reuse the cache.
- **Docker Compose:** I ran a multi-container setup from a single file, so one command builds and starts everything.
- **Container Networking:** I used Compose's internal DNS so Flask reaches Redis by service name, with no hardcoded addresses.
- **Redis:** I used it as a key-value store, with `INCR` making sure every visit is counted.
- **Data Persistence:** I used a named volume so the count survives restarts.
- **Python / Flask:** I built a small web app with two routes.
