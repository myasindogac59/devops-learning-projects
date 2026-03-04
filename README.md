# DevOps Learning Journey - Project 1

## 🚀 Project Description

This project is part of my DevOps learning portfolio.

I built a Dockerized Node.js REST API to understand containerization, image lifecycle, and runtime configuration.

The goal of this project is to practice real-world DevOps workflow fundamentals.

---

## 🛠 Technologies

- Node.js  
- Docker  
- Ubuntu Linux VM  
- Git  

---

## 📌 What I Learned

- Dockerfile creation and optimization  
- Container lifecycle management  
- Port mapping between host and container  
- Environment variable configuration  
- Using `.dockerignore` file  
- Basic debugging inside containers  

---

## ▶ How to Run

### Install Dependencies

```bash
npm install
```
## Build Docker Image

```bash
docker build -t node-api:v1 .
```
## Run Container
``` bash
docker run -d -p 3000:4000 -e PORT=4000 --name node-api-container node-api:v1
```
## Testing

### Check API response:
``` bash
curl localhost:3000
```
### View container logs:
``` bash
docker logs node-api-container
```
