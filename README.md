# Bharat Go

A small Nginx web app, containerized with Docker and deployed on Kubernetes (k3s) on AWS EC2.

## Tech Stack
Docker, Docker Compose, Docker Hub, Kubernetes (k3s), Traefik Ingress, AWS EC2 (Ubuntu)

## What I did
- Built a Docker image and pushed it to Docker Hub (`almas06/bharatgo:v1`)
- Ran it locally with Docker Compose
- Created a Deployment, ClusterIP and LoadBalancer Services, and an Ingress
- Configured HPA (2-5 replicas, 20% CPU target)
- Load tested: pods scaled from 2 to 5, then back to 2

## Run with Docker Compose
    docker compose up -d --build
    curl http://localhost:8080
