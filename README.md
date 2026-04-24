# Dockerized Go App with MongoDB

This project demonstrates how to build and run a production-ready Go application using a **multi-stage Docker build**, alongside a MongoDB container for data persistence.

The application runs on port **8080** and connects to MongoDB via environment variables.

---

# Project Overview

![Diagram Description](diagram/Image.png)

The project includes:

- A Go backend application (`tasky`)
- Static assets (HTML, CSS, etc.)
- MongoDB database (running as a separate container)
- Multi-stage Dockerfile for optimized image size

The Docker image is built in two stages:

1. **Build Stage**
   - Uses `golang:1.24-alpine`
   - Compiles the Go binary
   - Produces a lightweight executable

2. **Release Stage**
   - Uses `alpine:3.21`
   - Copies only the compiled binary and assets
   - Results in a small, secure production image

---

# Prerequisites

- Docker installed and running
- Internet connection (to pull base images)

---

# How to Run the Application

## 1️. Build the Application Image

```bash
docker build -t tasky:latest .
```

![Diagram Description](diagram/000315.png)

This:

- Reads the Dockerfile

- Compiles the Go binary

- Produces a lightweight production image

---

## 2. Run MongoDB Container

```BASH
docker run -d --name mongo-test -p 27017:27017 mongo:latest
```

![Diagram Description](diagram/001223.png)

This:

- Runs MongoDB in detached mode

- Names the container mongo-test

- Exposes MongoDB on port 27017

---

## 3. Run the Tasky Application Container

```BASH
docker run -d \
  --name tasky \
  --link mongo-test:mongo \
  -p 8080:8080 \
  -e MONGODB_URI="mongodb://mongo:27017" \
  -e SECRET_KEY=your_secret_key \
  tasky:latest
```

![Diagram Description](diagram/001417.png)

Explanation:

- --name tasky → Names the container

- --link mongo-test:mongo → Links MongoDB container (legacy method)

- -p 8080:8080 → Maps container port 8080 to localhost

- -e MONGODB_URI → MongoDB connection string

- -e SECRET_KEY → Secret used by the app

---

## 4. Confirm Application is Running

Open your browser:

```

http://localhost:8080
```

The application should load successfully.

![Diagram Description](diagram/001458.png)

![Diagram Description](diagram/001756.png)

![Diagram Description](diagram/001610.png)

![Diagram Description](diagram/001627.png)

---

## Inspect Running Containers

### View Running Containers

```BASH
docker ps
```

![Diagram Description](diagram/001923.png)

---

### View All Containers (Including Stopped)

```BASH
docker ps -a
```

### View All Images

```BASH
docker images
```

![Diagram Description](diagram/000501.png)

---

## Stopping and Cleaning Up

### 1. Stop Containers

```BASH
docker stop <container_id>
```

![Diagram Description](diagram/002119.png)

**Example:**

```BASH
docker stop tasky
docker stop mongo-test
```

---

### 2. Remove Containers

```BASH
docker rm <container_id>
```

![Diagram Description](diagram/002528.png)

**Example:**

```BASH
docker rm tasky
docker rm mongo-test
```

---

### 3. Remove Images

```BASH
docker rmi <image_name>
```

![Diagram Description](diagram/002612.png)

**Example:**

```BASH
docker rmi tasky:latest
docker rmi mongo:latest
```

---

## License

This project is licensed under the terms of the **MIT License**.

**Original project:**  
https://github.com/dogukanozdemir/golang-todo-mongodb


---


## Project Supervision

This project was completed under the supervision of:

**Name:** Timothy Eleazu  
**Email:** timeleazudevops@gmail.com  

The supervisor provided guidance, reviewed progress, and assessed the final deployment and presentation.


## Student name

**Name** Adeola Oriade

**Email:** adeoladevops@gmail.com 

### This repository is part of my ongoing effort to document my cloud journey and share what I learn publicly.