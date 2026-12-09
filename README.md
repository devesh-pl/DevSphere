# DevSphere

DevSphere is a local self-service Internal Developer Platform for managing projects, generating application templates, building Docker images, and deploying applications to Kubernetes.

## Architecture and features

| Component | Implementation | Purpose |
|---|---|---|
| Developer Portal | React, JavaScript, Vite | Projects, provisioning, builds, deployment controls |
| Project Service | Java 21, Spring Boot, JPA | Owner-protected Project CRUD in PostgreSQL |
| Java Deployment Service | Java 21, Spring Boot, Fabric8 | Kubernetes deployment, scaling, revisions, rollback and diagnostics |
| Eureka | Spring Cloud Netflix | Registration and discovery for the Java services |
| Auth, Catalog, Template and Orchestrator | Python, FastAPI | Authentication, catalog and application provisioning |
| Build API and worker | Python | Durable build jobs, Docker image builds and Kind image loading |
| Existing Deployment Service | Python | Deployment path used by the build worker |
| Infrastructure | PostgreSQL, RabbitMQ, NGINX, Docker, Kind | Persistence, messaging, routing and local Kubernetes |
| Monitoring | Prometheus, Grafana | Metrics and dashboards |

The Java preview uses `/api/deployment-spring`; `/api/deployment` remains the Python deployment route. The portal exposes separate **Java deployments** and **Deployments** views. Creating a Project record saves metadata; provisioning generates the application archive.

## Run locally on macOS

Prerequisites: Docker Desktop running and unpaused, Docker Compose, Python with the project's dependencies, Node.js/npm, kubectl and an existing `kind-devsphere` cluster. Docker images run Java 21; use Java 21 for host Maven builds too.

The commands below resume an **already configured checkout** with `.env`, `.venv`, and the existing cluster. For first-time setup, database credentials and Java write configuration, follow [macOS setup](docs/springboot-migration/setup.md) and the repository's example environment files. Keep local environment files and Kubernetes credentials private.

### Terminal 1: infrastructure

```bash
cd "$HOME/Downloads/DevSphere"
docker compose --parallel 1 --env-file .env \
  -f infrastructure/docker/docker-compose.yml \
  -f infrastructure/docker/docker-compose.dev.yml up -d

# Start the existing Kind node if stopped; do not create a second cluster.
docker start devsphere-control-plane
kubectl --context kind-devsphere get nodes

kubectl --context kind-devsphere apply \
  -f infrastructure/kubernetes/rbac/deployment-service.yaml
.venv/bin/python scripts/create-deployment-kubeconfig.py
.venv/bin/python scripts/prepare-spring-databases.py

docker compose --env-file .env \
  -f infrastructure/docker/docker-compose.yml \
  -f infrastructure/docker/docker-compose.dev.yml \
  -f infrastructure/docker/docker-compose.deployment.yml \
  -f infrastructure/docker/docker-compose.deployment-rbac.yml \
  -f infrastructure/docker/docker-compose.gateway.yml \
  up -d --build --no-deps deployment-service api-gateway

bash scripts/start-springboot.sh
# After Java services have started:
docker exec devsphere-gateway nginx -t
docker exec devsphere-gateway nginx -s reload
```

The restricted Kubernetes token expires; regenerate it when returning to the project. Java deployment writes require `JAVA_DEPLOYMENT_WRITES=true` in private `.env.spring.local`; read the setup guide before enabling this.

### Terminal 2: Build API

```bash
cd "$HOME/Downloads/DevSphere"
.venv/bin/python -m uvicorn app.main:app \
  --app-dir services/build-service --host 127.0.0.1 --port 8006
```

### Terminal 3: Build worker

```bash
cd "$HOME/Downloads/DevSphere"
PYTHONPATH="$PWD/services/build-service" .venv/bin/python -m app.worker
```

### Terminal 4: frontend

```bash
cd "$HOME/Downloads/DevSphere/frontend/developer-portal"
npm ci
npm run dev
```

Keep the API, worker and frontend terminals running. If a port is already occupied, check the existing process before starting another copy.

| URL | Purpose |
|---|---|
| http://localhost:5173/ | Developer Portal |
| http://localhost:8761/ | Eureka dashboard |
| http://localhost:8087/actuator/health | Project Service health |
| http://localhost:8088/actuator/health | Java Deployment health |
| http://localhost:8080/gateway/health | Gateway health |

Eureka dashboard links use the Mac's published localhost ports and open the Java health endpoints. Internal service discovery continues using Docker addresses. Registration accepts passwords of **4–128 characters**; existing passwords are unchanged.

## Backend demonstration

1. Sign in, create a Project record, edit its description, and refresh the portal.
2. Show PostgreSQL records matching the portal.
3. Show both Java services registered as UP in Eureka.
4. Create a Java deployment using `nginxinc/nginx-unprivileged:stable-alpine`, container port `8080`, and one replica. Scale to two and show revision history/rollback.
5. In the provisioning flow, generate a FastAPI application and wait for completion. Run Build & Deploy with the worker running; show its image and workload in the regular Deployments view.

Run these read-only checks from the repository root:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
curl -fsS http://localhost:8087/actuator/health | python3 -m json.tool
curl -fsS http://localhost:8088/actuator/health | python3 -m json.tool
curl -fsS http://localhost:8088/ready | python3 -m json.tool
curl -fsS -H 'Accept: application/json' \
  http://localhost:8761/eureka/apps | python3 -m json.tool

docker exec devsphere-postgres psql -U project_service -d project_db \
  -c 'SELECT id,name,description,status,updated_at FROM projects ORDER BY updated_at DESC LIMIT 5;'
kubectl --context kind-devsphere -n devsphere-apps get deployments,pods,services
docker logs --tail 40 devsphere-deployment-service-spring-1
```

### Demonstrate service failure and recovery

```bash
docker stop devsphere-project-service-spring-1
curl --max-time 5 http://localhost:8087/actuator/health
# Project operations now fail; existing Kubernetes workloads keep running.
kubectl --context kind-devsphere -n devsphere-apps get deployments,pods

docker start devsphere-project-service-spring-1
# Allow startup, then retry until status is UP:
curl --max-time 5 -fsS http://localhost:8087/actuator/health
```

After recovery, refresh Projects to show persisted data. Operations in other services that depend on a Project lookup can fail during the outage; Eureka may take time to reflect registry changes.

## Find the Spring Boot code

- [Eureka entry point](services/eureka-server/src/main/java/com/devsphere/eureka/EurekaApplication.java)
- [Project REST controller](services/project-service-spring/src/main/java/com/devsphere/project/controller/ProjectController.java)
- [Deployment REST controller](services/deployment-service-spring/src/main/java/com/devsphere/deployment/controller/DeploymentController.java)
- [Project discovery](services/deployment-service-spring/src/main/java/com/devsphere/deployment/discovery/ProjectDiscovery.java)
- [Kubernetes operations](services/deployment-service-spring/src/main/java/com/devsphere/deployment/kubernetes/Workloads.java)

Controllers receive requests, services enforce business rules and ownership, JPA repositories persist data, and the Kubernetes client manages workloads.

## Verification

```bash
./mvnw -B verify
# Requires the running platform; creates isolated demo accounts/resources:
PYTHON=.venv/bin/python bash scripts/demo-springboot-crud.sh
# Also runs a real image build; requires the Build API and worker:
PYTHON=.venv/bin/python bash scripts/demo-springboot-crud.sh --end-to-end
```

Results depend on the running environment. Historical measurements and test runs are documented in the reports below; they are not claims of a fresh run.

## Troubleshooting and shutdown

- **Docker paused, local API 502, or commands hanging:** check Docker Desktop is running/unpaused and `docker info` responds before retrying Compose. Restart Docker Desktop if necessary.
- **Port already in use:** inspect `lsof -nP -iTCP:5173 -sTCP:LISTEN` (or port `8006` for Build API). Reuse the correct running service.
- **Old Eureka links:** refresh after registration updates. Docker-internal `172.18.*` addresses generally cannot be opened directly from macOS; use the published localhost endpoints.
- **Orphan-container warning:** additional Compose overlays define Java, deployment, gateway and monitoring services. Preserve those containers.

Stop only Java preview services with `bash scripts/stop-springboot.sh`. Stop host servers with Ctrl+C in their terminals. Do not use `down -v`, volume pruning, factory reset, or cluster deletion to restart the demo.

## Documentation

- [Spring Boot macOS setup](docs/springboot-migration/setup.md)
- [Hybrid architecture](docs/springboot-migration/architecture.md)
- [CRUD API reference](docs/springboot-migration/crud-api-reference.md)
- [Recorded execution results](docs/springboot-migration/execution-report.md)
- [Printable CLI demo guide](output/pdf/demo_test.pdf)
- [Original system architecture](docs/architecture.md)
- [Original demo guide](docs/demo-guide.md)
- [Historical performance evaluation](docs/evaluation.md)

DevSphere is a local prototype. Production rollout requires further build isolation, worker authentication, secret management and operational testing.
