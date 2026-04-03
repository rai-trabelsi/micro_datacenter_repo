# Deployment Notes

## Swarm Stack
The main application services are deployed through Docker Swarm using `stack/stack.yml`.

### Deploy
```bash
docker stack deploy -c stack/stack.yml odoo-stack
```

### Check services
```bash
docker service ls
docker stack ps odoo-stack
```

## Monitoring
Prometheus and Grafana can be started separately using Docker Compose.

### Prometheus
```bash
docker compose -f monitoring/prometheus-compose.yml up -d
```

### Grafana
```bash
docker compose -f monitoring/grafana-compose.yml up -d
```

## HAProxy
HAProxy routes incoming traffic to the Odoo service nodes using round-robin balancing and backend health checks.
