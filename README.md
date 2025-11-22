# K8s Mongo Project

A minimal Kubernetes setup to run MongoDB and mongo-express web UI.

## Files

- `mongo-secret.yaml` — MongoDB credentials (username/password)
- `mongo-configmap.yaml` — MongoDB service host name
- `mongo.yaml` — MongoDB deployment and service
- `mongo-express.yaml` — mongo-express deployment

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│         Kubernetes Cluster (Minikube/Docker)            │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────┐              ┌──────────────┐         │
│  │  Secret      │              │  ConfigMap   │         │
│  │ (credentials)│              │  (db host)   │         │
│  └──────────────┘              └──────────────┘         │
│         ▲                              ▲                 │
│         │                              │                 │
│  ┌──────┴──────────────┐    ┌─────────┴────────────┐   │
│  │                     │    │                      │   │
│  │  MongoDB Pod        │    │  mongo-express Pod   │   │
│  │  - Port 27017       │    │  - Port 8081         │   │
│  └──────┬──────────────┘    └──────────────────────┘   │
│         │                                                │
│  ┌──────┴──────────────────────┐                        │
│  │   mongodb-service           │                        │
│  │   (ClusterIP Service)        │                        │
│  │   - Routes to MongoDB Pod    │                        │
│  └─────────────────────────────┘                        │
│                                                           │
└─────────────────────────────────────────────────────────┘
         │
         │ kubectl port-forward :8081
         ▼
    Your Browser
    http://localhost:8081
```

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

## Access mongo-express

```bash
kubectl port-forward pod/<mongo-express-pod-name> 8081:8081
```

Open http://localhost:8081 in your browser.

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
