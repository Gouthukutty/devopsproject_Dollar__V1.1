In this DevOps task, you need to build and deploy a full-stack CRUD application using the MEAN stack (MongoDB, Express, Angular 15, and Node.js). The backend will be developed with Node.js and Express to provide REST APIs, connecting to a MongoDB database. The frontend will be an Angular application utilizing HTTPClient for communication.  

The application will manage a collection of tutorials, where each tutorial includes an ID, title, description, and published status. Users will be able to create, retrieve, update, and delete tutorials. Additionally, a search box will allow users to find tutorials by title.

## Project setup

### Node.js Server

cd backend

npm install

You can update the MongoDB credentials by modifying the `db.config.js` file located in `app/config/`.

Run `node server.js`

### Angular Client

cd frontend

npm install

Run `ng serve --port 8081`

You can modify the `src/app/services/tutorial.service.ts` file to adjust how the frontend interacts with the backend.

Navigate to `http://localhost:8081/`
# devopsproject_Dollar__V1.1
# 🚀 MEAN Application – Dockerized Deployment with CI/CD on AWS EC2

This project demonstrates a complete DevOps workflow for deploying a MEAN (MongoDB, Express/Node, Angular) application using:

- Docker & Docker Compose  
- Nginx Reverse Proxy  
- GitHub Actions CI/CD  
- Docker Hub Registry  
- AWS EC2 Ubuntu Server  

---

## 📦 Tech Stack

| Component | Technology |
|----------|------------|
| Frontend | Angular + Nginx |
| Backend | Node.js + Express |
| Database | MongoDB |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Cloud | AWS EC2 |
| Reverse Proxy | Nginx |

---

## 🏗 System Architecture

           GitHub Repository
                   │
                   ▼
          GitHub Actions CI/CD
                   │
   Builds → Docker Images → Pushes to Docker Hub
                   │
                   ▼
            AWS EC2 Server
                   │
       docker compose pull & restart
                   │
    ┌─────────────┬───────────────┐
    │             │               │
 MongoDB      Backend API     Angular Frontend
    │             │               │
    └─────────────┬───────────────┘
                   ▼
             Nginx Reverse Proxy
                   ▼
            Public Access (Port 80)

---

## 📁 Project Structure


├── backend/
│ └── Dockerfile
├── frontend/
│ └── Dockerfile
├── nginx/
│ └── proxy.conf
├── docker-compose.yml
├── .github/
│ └── workflows/
│ └── deploy.yml
└── README.md

---

## 🐳 Backend Dockerfile (`backend/Dockerfile`)

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
Frontend Dockerfile (frontend/Dockerfile)
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build -- --configuration production

FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

🌐 Nginx Reverse Proxy (nginx/proxy.conf)
server {
    listen 80;

    location /api/ {
        proxy_pass http://backend:3000/api/;
        proxy_set_header Host $host;
    }

    location / {
        proxy_pass http://frontend:80/;
        proxy_set_header Host $host;
    }
}
Docker Compose (docker-compose.yml)
version: '3.8'

services:
  mongo:
    image: mongo:6.0
    volumes:
      - mongo_data:/data/db

  backend:
    build: ./backend
    environment:
      - MONGO_URL=mongodb://mongo:27017/mean_db

  frontend:
    build: ./frontend

  nginx_proxy:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/proxy.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - backend
      - frontend

volumes:
  mongo_data:

🔄 CI/CD Pipeline (.github/workflows/deploy.yml)
name: CI/CD Deploy to EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - uses: docker/login-action@v2
      with:
        username: ${{ secrets.DOCKERHUB_USERNAME }}
        password: ${{ secrets.DOCKERHUB_TOKEN }}

    - name: Build and Push Backend Image
      run: |
        docker build -t ${{ secrets.DOCKERHUB_USERNAME }}/mean-backend ./backend
        docker push ${{ secrets.DOCKERHUB_USERNAME }}/mean-backend

    - name: Build and Push Frontend Image
      run: |
        docker build -t ${{ secrets.DOCKERHUB_USERNAME }}/mean-frontend ./frontend
        docker push ${{ secrets.DOCKERHUB_USERNAME }}/mean-frontend

    - name: Deploy to EC2
      uses: appleboy/ssh-action@v0.1.8
      with:
        host: ${{ secrets.EC2_HOST }}
        username: ${{ secrets.EC2_USER }}
        key: ${{ secrets.EC2_SSH_KEY }}
        script: |
          cd ~/your-project-folder
          docker compose pull
          docker compose down
          docker compose up -d
## 📸 CI/CD Pipeline Execution
![CI/CD Pipeline](./CI/CDpipeline)

## 📸 Docker Build & Push
![Docker Build](./dockerbuild.png)

## 📸 Application Running on EC2
![App UI](./ec2 running.png)

## 📸 Nginx Reverse Proxy Config
![Nginx Config](./nginix.png)
