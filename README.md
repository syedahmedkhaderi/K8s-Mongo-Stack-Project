# K8s Mongo Project

A minimal Kubernetes setup to run MongoDB and mongo-express web UI.

## Files

- `mongo-secret.yaml` — MongoDB credentials (username/password)
- `mongo-configmap.yaml` — MongoDB service host name
- `mongo.yaml` — MongoDB deployment and service
- `mongo-express.yaml` — mongo-express deployment

## Setup

Before running the app, you must create your secret file:

```bash
# Copy the example file
cp mongo-secret.yaml.example mongo-secret.yaml

# Edit mongo-secret.yaml with your own base64-encoded credentials
# (or use the defaults for local testing)
```

The `mongo-secret.yaml` file is in `.gitignore` for security — it contains sensitive credentials and should never be committed to Git. Use the provided `mongo-secret.yaml.example` as a template.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│         Kubernetes Cluster (Minikube/Docker)            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌──────────────┐              ┌──────────────┐         │
│  │  Secret      │              │  ConfigMap   │         │
│  │ (credentials)│              │  (db host)   │         │
│  └──────────────┘              └──────────────┘         │
│         ▲                             ▲                 │
│         │                             │                 │
│  ┌──────┴──────────────┐    ┌─────────┴────────────┐    │
│  │                     │    │                      │    │
│  │  MongoDB Pod        │    │  mongo-express Pod   │    │
│  │  - Port 27017       │    │  - Port 8081         │    │
│  └──────┬──────────────┘    └──────────────────────┘    │
│         │                                               │
│  ┌──────┴──────────────────────┐                        │
│  │   mongodb-service           │                        │
│  │   (ClusterIP Service)       │                        │
│  │   - Routes to MongoDB Pod   │                        │
│  └─────────────────────────────┘                        │
│                                                         │
└─────────────────────────────────────────────────────────┘
         │
         │ kubectl port-forward :8081
         ▼
    Your Browser
    http://localhost:8081
```

## How They Interact

### MongoDB Deployment Flow

The `mongo.yaml` file creates a Deployment that runs one MongoDB pod. This deployment references `mongo-secret.yaml` to inject the root username and password as environment variables (`MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD`). The Service component in `mongo.yaml` exposes MongoDB internally on port 27017 with the name `mongodb-service`, making it accessible to other pods in the cluster.

### Mongo Express Deployment Flow

The `mongo-express.yaml` file creates a Deployment for the web UI that connects to MongoDB. It pulls three pieces of configuration:

- Admin username and password from `mongo-secret.yaml` (via `secretKeyRef`)
- MongoDB server address from `mongo-configmap.yaml` (via `configMapKeyRef`)

The Service component uses type `LoadBalancer` to expose Mongo Express externally on port 8081 and nodePort 30001, allowing browser access from outside the cluster.

## Network Architecture

### Internal Communication

MongoDB runs as an internal ClusterIP service (default type), meaning it's only accessible within the Kubernetes cluster. Mongo Express communicates with MongoDB using the service name `mongodb-service` which Kubernetes DNS resolves to the correct pod IP addresses.

### External Access

Only Mongo Express is exposed externally using a LoadBalancer service type, which assigns an external IP address and accepts traffic from outside the cluster on port 8081. This allows developers to access the MongoDB admin interface from their browsers while keeping the actual database secure and internal.

## Quick start

```bash
# Start your cluster (Minikube or Docker Desktop)
minikube start

# Deploy in order
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo-configmap.yaml
kubectl apply -f mongo.yaml
kubectl apply -f mongo-express.yaml

# Check status
kubectl get pods
```

## Common issues

- **Pod not starting:** Check logs with `kubectl logs <pod-name>`
- **Connection failed:** Ensure all manifests are applied in the correct order (Secret first)
- **Wrong credentials:** Decode the Secret with `kubectl get secret mongodb-secret -o yaml`

## Resources

- Kubernetes: https://kubernetes.io/docs/
- MongoDB: https://hub.docker.com/_/mongo
- mongo-express: https://github.com/mongo-express/mongo-express

## License

MIT
