# Kafka Migration Summary

This document summarizes the migration from Redpanda to Apache Kafka pure implementation in the Spark & Reachy Photo Booth repository.

## Changes Made

### 1. Docker Compose Configuration (`docker-compose.yaml`)
- **Removed**: Redpanda service (image: `docker.redpanda.com/redpandadata/redpanda:v25.2.1`)
- **Added**: Kafka service (image: `bitnami/kafka:latest`)
  - Configuration uses KRaft mode (no Zookeeper required)
  - Ports: `9092:9092`
  - Environment variables optimized for development
  - Health check using `nc` command
- **Removed**: Redpanda console service
- **Added**: Reference to Kafka UI (to be added as separate service)
- **Updated**: All references to `redpanda` changed to `kafka` in configs and dependencies

### 2. Service Dependencies (All service compose.yaml files)
Updated depends_on sections in:
- `agent-service/compose.yaml`
- `animation-compositor-service/compose.yaml`
- `animation-database-service/compose.yaml`
- `camera-service/compose.yaml`
- `interaction-manager-service/compose.yaml`
- `metrics-service/compose.yaml`
- `remote-control-service/compose.yaml`
- `robot-controller-service/compose.yaml`
- `speech-to-text-service/compose.yaml`
- `text-to-speech-service/compose.yaml`
- `tracker-service/compose.yaml`
- `ui-server-service/compose.yaml`
- `ui-frontend/compose.yaml`

### 3. Workmesh Configuration (`workmesh/src/workmesh/config.py`)
- Updated `_default_broker_url()` function to return `kafka://kafka:9092` in Docker
- Maintained fallback to `kafka://localhost:9092` for local development

### 4. Documentation Updates
- Updated `README.md`: Changed Redpanda Registry section to Apache Kafka Registry
- Updated `docs/getting-started.md`: 
  - References to message broker changed from Redpanda to Kafka
  - Management interfaces: Redpanda Console → Kafka UI
  - Selective service startup commands updated
  - Log filtering commands updated
- Updated `tests/README.md`:
  - Service startup commands updated
  - Kafka URL references updated
  - Troubleshooting guidance updated (Kafka UI instead of Redpanda Console)
  - Topic inspection commands updated

### 5. Internal References
- Updated comment in `workmesh/src/workmesh/__init__.py` to reference `kafka-console` instead of `redpanda-console`

## Recommended Additions

To complete the migration, consider adding a Kafka UI service for monitoring:

```yaml
  kafka-ui:
    container_name: kafka-ui
    restart: unless-stopped
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8080:8080"
    environment:
      - KAFKA_CLUSTERS_0_NAME=local
      - KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS=kafka:9092
      - KAFKA_CLUSTERS_0_ZOOKEEPER=none
      - KAFKA_CLUSTERS_0_METRICS_ENABLED=true
    depends_on:
      - kafka
        condition: service_healthy
```

## Compatibility Notes

1. **Protocol Compatibility**: Apache Kafka maintains wire compatibility with Redpanda, so no application code changes were required.

2. **Topic Configuration**: The `auto.create.topics.enable=true` setting ensures topics are automatically created as needed.

3. **Port Mapping**: Maintained the same port mapping (9092:9092) to preserve existing client configurations.

4. **Development vs Production**: 
   - In Docker: Services connect to `kafka://kafka:9092`
   - Local development: Services connect to `kafka://localhost:9092`

## Testing

After making these changes, the system should:
1. Start Kafka service successfully
2. All dependent services should connect to Kafka
3. Message publishing and consumption should work as before
4. Monitoring can be done via Kafka UI (when added)

## Verification Steps

1. Run `docker compose up -d kafka` to start Kafka alone
2. Check Kafka logs: `docker compose logs kafka`
3. Verify health: `docker compose ps kafka`
4. Start all services: `docker compose up --build`
5. Verify inter-service communication through logs
6. Access Kafka UI at http://localhost:8080 (when added)
