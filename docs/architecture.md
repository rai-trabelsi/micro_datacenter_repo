# Architecture Summary

## Core Design

This project simulates a secure virtualised micro data centre hosting an Odoo SaaS environment.

## Main Layers

### 1. Network and Security
- pfSense used as the routing and firewall layer
- VLAN-based segmentation to isolate services and traffic classes
- HAProxy used to distribute incoming HTTP traffic to Odoo nodes

### 2. Virtualisation
- Proxmox VE hosts the virtual machines used across the environment
- The project is structured to simulate a production-style infrastructure setup

### 3. Orchestration and Services
- Docker Swarm used for replicated service deployment
- Odoo deployed with 4 replicas
- Redis deployed with 3 replicas
- HAProxy routes requests to multiple Odoo-serving nodes

### 4. Monitoring
- Prometheus for metrics collection
- Grafana for dashboards and visualisation

## High Availability Orientation
The project was designed to support service continuity through:
- replication
- health checks
- load balancing
- restart policies
