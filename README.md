# Service Discovery (Eureka Server)

> The service registry for the entire platform.  
> Every microservice registers here, and the API Gateway uses it to route requests by service name — no hardcoded URLs.

---

## Why This Service Exists

In a microservices system, services are deployed as Docker containers with dynamic IPs. If service A wants to call service B, it can't use a hardcoded IP — that IP changes on every redeploy.

**Service Discovery solves this:** every service registers itself by name (`user-service`, `product-service`, etc.) and the caller looks up the current address by name at request time. The API Gateway uses `lb://product-service` instead of `http://192.168.1.42:8081` — and it works regardless of where or how many instances are running.

---

## Role in the System

```
┌──────────────────────────────────────────────────┐
│           SERVICE DISCOVERY (EUREKA)  :8061      │
│                                                  │
│  Registry:                                       │
│    user-service      → 172.x.x.x:8082           │
│    product-service   → 172.x.x.x:8081           │
│    order-service     → 172.x.x.x:8083           │
│    gateway-service   → 172.x.x.x:8080           │
└──────┬───────────────────────────────────────────┘
       │  register on startup (heartbeat every 30s)
  ┌────┴────────────────────┐
  ▼                         ▼
All Spring services     API Gateway
(send heartbeats)       (looks up service addresses
                         for load-balanced routing)
```

**Registration flow:**
1. Service starts → sends `POST /eureka/apps/{appName}` to register itself
2. Eureka stores name + IP + port
3. Service sends heartbeat every 30 seconds — if missed 3 times, Eureka removes it
4. API Gateway queries Eureka → gets list of healthy instances → routes with client-side load balancing

---

## Tech Stack

| Package | Purpose | Why This Choice |
|---|---|---|
| `spring-cloud-starter-netflix-eureka-server` | Runs the Eureka service registry | Netflix Eureka is the most widely used service registry in the Spring Cloud ecosystem; battle-tested, simple to set up |
| `spring-boot-starter-web` | Hosts the Eureka HTTP API and dashboard UI | Required for the registry's REST endpoints and the web dashboard |

---

## Eureka Dashboard

Once running, visit: **http://localhost:8061**

You'll see all registered services, their status (UP/DOWN), and instance metadata.

```
Application         AMIs  Availability Zones  Status
─────────────────────────────────────────────────────
GATEWAY-SERVICE     n/a   (1)                 UP (1)
USER-SERVICE        n/a   (1)                 UP (1)
PRODUCT-SERVICE     n/a   (1)                 UP (1)
ORDER-SERVICE       n/a   (1)                 UP (1)
```

---

## Configuration

```yaml
# application.yaml
server:
  port: 8061

eureka:
  client:
    register-with-eureka: false   # Eureka server doesn't register itself
    fetch-registry: false         # doesn't need to fetch its own registry
```

All client services have:
```yaml
eureka:
  client:
    service-url:
      defaultZone: http://servicediscovery:8061/eureka/
    register-with-eureka: true
    fetch-registry: true
```

---

## Getting Started

### Workspace Layout

Clone **all repos into the same parent folder** — the deploy repo's `docker-compose.yml` and override file use relative paths between siblings.

```
ecom/                        ← create this folder, clone everything inside
├── ecom-deploy/             ← orchestration hub (docker-compose, Jenkins, observability)
├── configserver/
├── servicediscovery/        ← YOU ARE HERE  ✦
├── user/
├── product/
├── order/
├── notification/
└── apigateway/
```

### Step 1 — Clone all repos

```bash
mkdir ecom && cd ecom

git clone https://github.com/<you>/microservice-ecom-0-deploy.git        ecom-deploy
git clone https://github.com/<you>/microservice-ecom-1-configserver.git  configserver
git clone https://github.com/<you>/microservice-ecom-2-servicediscovery.git servicediscovery
git clone https://github.com/<you>/microservice-ecom-3-apigateway.git    apigateway
git clone https://github.com/<you>/microservice-ecom-4-user.git          user
git clone https://github.com/<you>/microservice-ecom-5-product.git       product
git clone https://github.com/<you>/microservice-ecom-6-order.git         order
git clone https://github.com/<you>/microservice-ecom-7-notification.git  notification
```

### Step 2 — Run the full stack (recommended)

The easiest way is to run everything via Docker Compose from `ecom-deploy/`:

```bash
cd ecom-deploy
cp .env.example .env        # fill in all <REQUIRED> values
docker compose up --build   # builds all 7 service images from source
```

See `ecom-deploy/README.md` for the complete step-by-step guide.

---

### Run Service Discovery standalone (without Docker)

#### Step 3 — No environment variables needed

Service Discovery has no external dependencies and no secrets. No `.env` setup required.

#### Step 4 — Prerequisites

None. This is the **first Spring service to start** — it has no dependencies on other services.

#### Step 5 — Start Service Discovery

```bash
cd servicediscovery
./mvnw spring-boot:run
```

#### Step 6 — Verify

Open the Eureka dashboard: **http://localhost:8061**

At startup it will show no registered instances. As you start other services, they appear here automatically.

```bash
# Health check
curl http://localhost:8061/actuator/health
```

---

## Port

| Port | Purpose |
|---|---|
| `8061` | HTTP — Eureka registry API + dashboard |

---

## Portfolio Notes

This service demonstrates:
- **Service registry pattern** — Netflix Eureka, the foundation of Spring Cloud service discovery
- **Client-side load balancing** — services discover each other dynamically, no hardcoded URLs
- **Self-healing** — heartbeat mechanism automatically removes crashed instances from the registry
- **Decoupled routing** — adding a new service instance requires zero configuration changes to existing services
