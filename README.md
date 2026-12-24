# DevOps with Docker: Part 1

My solutions to Part 1 of [DevOps with Docker](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker), the University of Helsinki MOOC made with Eficode. Each folder is one exercise and holds the Dockerfile and the exact commands I ran (`commands`).

## What's inside

| Exercise | What I did |
|---|---|
| `1_07` | Containerised a small Bash script (`script.sh`) on Ubuntu with `curl` |
| `1_08` | Built an image on top of `devopsdockeruh/simple-web-service` that starts its web server |
| `1_09` | Bind-mounted a log file from my machine into a running container |
| `1_10` | Published a container port to the host (`-p 8080:8080`) |
| `1_11` | Dockerised a **Spring Boot (Java)** app with Amazon Corretto and the Maven wrapper |
| `1_12` | Dockerised a **React** frontend: installed Node, cached `npm install` in its own layer, built and served static files |
| `1_13` | Dockerised a **Go** backend |
| `1_14` | Ran the frontend and backend together and connected them |
| `1_15` | Published my own FastAPI app to Docker Hub as [`muhammadali077/fastapi-hello`](https://hub.docker.com/r/muhammadali077/fastapi-hello) |

## Run an exercise

```bash
cd 1_11
docker build -t spring-example .
docker run -p 8080:8080 spring-example
```

Every folder's `commands` file has the build and run commands for that exercise.

## Tests

`.github/workflows/tests.yml` runs the course's checks on every push.

Part 2 (Docker Compose): [devops-with-docker-part2](https://github.com/Mhammad-Ali/devops-with-docker-part2) · Part 3 (optimising images): [devops-with-docker-part3](https://github.com/Mhammad-Ali/devops-with-docker-part3)
