# Analytics Docker deployment

## Docker Compose

Docker Compose uses `depends_on` health and completion conditions to start the
database migration before Vector and the analytics worker:

```bash
docker compose \
  -f docker-compose.analytics.yml \
  --env-file .envs-analytics \
  up --build
```

## Docker Swarm

Swarm does not enforce Compose `depends_on` conditions. Deploy the stack in two
phases so that log ingestion cannot start before Alembic reaches `head`.

Before deployment, publish the configured Analytics CLI image to a registry
available to every Swarm node. The bind-mounted configuration files must exist
at the same absolute paths on eligible nodes. Pin TimescaleDB to a node with
durable storage, or replace the local named volumes with a shared persistent
volume supported by the deployment environment.

The first deployment starts TimescaleDB, the one-shot migration service and a
revision gate. Vector and the analytics worker remain scaled to zero:

```bash
docker stack deploy \
  --compose-file docker-compose.analytics.swarm.yml \
  analytics
```

Follow the migration and gate tasks:

```bash
docker service logs --follow analytics_analytics-migrate
docker service logs --follow analytics_analytics-revision-gate
docker service ps analytics_analytics-revision-gate
```

Continue only when the latest gate task has state `Complete` and its log ends
with `Database revision ready`. A `Failed` or `Rejected` gate task blocks the
deployment and must be investigated before enabling consumers.

Redeploy with the consumers enabled and both one-shot services disabled:

```bash
SWARM_CONSUMER_REPLICAS=1 \
SWARM_MIGRATION_REPLICAS=0 \
SWARM_GATE_REPLICAS=0 \
docker stack deploy \
  --compose-file docker-compose.analytics.swarm.yml \
  analytics
```

For later application upgrades, repeat both phases. The migration is
idempotent, and `db wait-revision` waits for database connectivity and the
requested Alembic revision for up to 600 seconds.
