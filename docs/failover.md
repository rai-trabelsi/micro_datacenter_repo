# Failover and Resilience

## Load Balancing
HAProxy uses a round-robin backend configuration to distribute traffic across available nodes.

## Health Awareness
The Odoo service includes an HTTP health check:
- endpoint: `/web/health`
- interval: 30 seconds
- retries: 3

## Restart Behaviour
The Odoo service is configured with:
- restart policy: `condition: any`

## Practical Goal
The environment is intended to demonstrate resilience concepts such as:
- service replication
- failure recovery
- traffic redirection
- operational monitoring
