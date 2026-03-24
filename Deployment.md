# Deployment

Agent-CoreX can be deployed locally, in Docker, or on Kubernetes.

---

## Local Deployment

The simplest option — run the API server directly on your machine.

```bash
# Install
pip install agent-corex

# Start the REST API server
agent-corex start --host 0.0.0.0 --port 8000

# Or with uvicorn directly
uvicorn agent_core.api.main:app --host 0.0.0.0 --port 8000
```

The MCP gateway (`agent-corex serve`) is launched automatically by AI tools — no manual start needed.

---

## Docker

### Build the Image

```bash
docker build -t agent-corex:latest .
```

### Run the Container

```bash
docker run -d \
  -p 8000:8000 \
  -e MCP_CONFIG=/config/mcp.json \
  -v /path/to/your/mcp.json:/config/mcp.json \
  --name agent-corex \
  agent-corex:latest
```

### With API Key

```bash
docker run -d \
  -p 8000:8000 \
  -e AGENT_COREX_API_KEY=acx_your_key \
  -e MCP_CONFIG=/config/mcp.json \
  -v /path/to/mcp.json:/config/mcp.json \
  --name agent-corex \
  agent-corex:latest
```

### Docker Compose

```yaml
version: "3.8"

services:
  agent-corex:
    image: agent-corex:latest
    ports:
      - "8000:8000"
    environment:
      - MCP_CONFIG=/config/mcp.json
      - LOG_LEVEL=info
    volumes:
      - ./config/mcp.json:/config/mcp.json
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

```bash
docker compose up -d
```

---

## Kubernetes

### Deployment Manifest

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agent-corex
  labels:
    app: agent-corex
spec:
  replicas: 3
  selector:
    matchLabels:
      app: agent-corex
  template:
    metadata:
      labels:
        app: agent-corex
    spec:
      containers:
        - name: agent-corex
          image: agent-corex:latest
          ports:
            - containerPort: 8000
          env:
            - name: MCP_CONFIG
              value: /config/mcp.json
            - name: LOG_LEVEL
              value: info
          volumeMounts:
            - name: mcp-config
              mountPath: /config
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "1Gi"
              cpu: "1000m"
      volumes:
        - name: mcp-config
          configMap:
            name: mcp-config
```

### Service Manifest

```yaml
apiVersion: v1
kind: Service
metadata:
  name: agent-corex-service
spec:
  selector:
    app: agent-corex
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
  type: ClusterIP
```

### ConfigMap for MCP Config

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mcp-config
data:
  mcp.json: |
    {
      "mcpServers": {
        "filesystem": {
          "command": "npx",
          "args": ["@modelcontextprotocol/server-filesystem", "./workspace"]
        }
      }
    }
```

### Deploy

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml

# Verify
kubectl get pods -l app=agent-corex
kubectl logs -l app=agent-corex
```

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `MCP_CONFIG` | Path to MCP servers config | `./config/mcp.json` |
| `LOG_LEVEL` | Logging level | `info` |
| `AGENT_COREX_CONFIG` | Path to user config | `~/.agent-corex/config.json` |

---

## Health Check

All deployment modes expose a health endpoint:

```bash
curl http://localhost:8000/health
# {"status": "ok"}
```

Use this for load balancer health checks, Docker healthchecks, and Kubernetes probes.

---

## CI/CD Pipeline

Agent-CoreX uses GitHub Actions for automated builds and releases:

| Workflow | Trigger | Action |
|----------|---------|--------|
| `test.yml` | Push / PR | Run tests on 3 OSes × 5 Python versions |
| `build-binaries.yml` | Version tag | Build PyInstaller binaries |
| `publish.yml` | After build | Publish to PyPI |
| `update-homebrew-tap.yml` | After publish | Update Homebrew formula |
| `release.yml` | Manual | Create GitHub release with artifacts |

Binaries are built for:
- `linux-x86_64`
- `macos-arm64`
- `macos-x86_64`
- `windows-x86_64`
