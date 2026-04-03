# Secure Virtualised Micro Data Centre for Odoo SaaS

A high-availability infrastructure project designed to simulate a production-oriented micro data centre for hosting Odoo in SaaS mode. The environment combines virtualisation, network segmentation, container orchestration, load balancing, monitoring, and deployment automation.

## Overview

This project was built to demonstrate how a secure and resilient infrastructure can be designed and operated using open-source technologies. It combines:

- **Proxmox VE** for virtualisation
- **pfSense** for firewalling, routing, and VLAN segmentation
- **Docker Swarm** for service orchestration
- **HAProxy** for load balancing and health checks
- **PostgreSQL and Redis** for persistence and caching
- **Prometheus and Grafana** for monitoring
- **GitLab CI/CD** for automated validation, deployment, verification, and operational actions

## Key Highlights

- Odoo deployed with **4 replicas**
- Redis deployed with **3 replicas**
- Load balancing through **HAProxy**
- Health checks for service availability
- VLAN-based network segmentation
- CI/CD pipeline covering **validate → deploy → verify → ops**
- Monitoring stack with Prometheus and Grafana
- Designed as a micro data centre simulation for infrastructure and DevOps learning

## Repository Structure

```text
micro-datacenter/
├── README.md
├── stack/
│   ├── stack.yml
│   ├── haproxy.cfg
│   └── .env.example
├── monitoring/
│   ├── grafana-compose.yml
│   ├── prometheus-compose.yml
│   └── prometheus.yml
├── ci-cd/
│   └── .gitlab-ci.yml
└── docs/
    ├── architecture.md
    ├── deployment.md
    └── failover.md
```

## Stack Components

### Infrastructure
- Proxmox VE cluster hosting the virtual machines
- pfSense VM for routing, firewall rules, and VLAN segmentation
- Docker Swarm cluster for service orchestration

### Application and Services
- Odoo 17
- Redis
- HAProxy
- PostgreSQL
- Prometheus
- Grafana

## Security Note

Sensitive values such as passwords, usernames, and internal IP addresses have been replaced with placeholders in this public-safe version. Real values should be provided through environment variables or private configuration files.

## Usage

### 1. Prepare environment variables
Copy the example file and adjust values for your environment:

```bash
cp stack/.env.example stack/.env
```

### 2. Deploy Odoo stack in Docker Swarm
```bash
docker stack deploy -c stack/stack.yml odoo-stack
```

### 3. Start monitoring components
```bash
docker compose -f monitoring/prometheus-compose.yml up -d
docker compose -f monitoring/grafana-compose.yml up -d
```

## CI/CD

The GitLab pipeline validates configuration, deploys the environment, verifies service availability, and provides manual operational actions such as stop or restart.

## Project Goal

The goal of this project is not only to host Odoo, but to demonstrate infrastructure engineering practices around:

- service replication
- availability
- monitoring
- recovery readiness
- deployment automation
- structured system design

