# k8s_kind_cluster

K8s Test Lab

To create cluster

```
kind create cluster --name lab --config kind-cluster.yaml
kubectl cluster-info --context kind-lab
kubectl get nodes -o wide
```

Kubernetes Resources (--- separated)
Namespace (lab-app)

Creates a logical workspace so all resources below live in lab-app without colliding with other workloads.

ConfigMap (app-file-config)

Stores a multi-line file (settings.conf) containing LOG_LEVEL=info and FEATURE_FLAG=false.

Intended to be mounted into the container filesystem rather than injected as an environment variable.

ConfigMap (app-env-config)

Stores key-value configuration (APP_MODE: "staging-refresh").

Intended to be read into the container as an environment variable.

Secret (app-credentials)

Stores sensitive data (api_token: "local-dev-secret-token") using type: Opaque (generic key-value secret).

stringData lets you write plain text in the manifest; Kubernetes automatically base64-encodes it into data when applied. (Note: avoid committing real production secrets in plain text to Git).

Deployment (web-echo)

Replicas & Rolling Update: Runs 3 pod replicas (replicas: 3). During updates, Kubernetes can spin up at most 1 extra pod (maxSurge: 1) and take down at most 1 existing pod at a time (maxUnavailable: 1) to keep traffic flowing.

Selector & Pod Template: Matches and labels pods with app: web-echo. Each pod runs nginx:1.27-alpine listening on port 80.

Environment Variable (env): Injects APP_MODE from app-env-config (configMapKeyRef).

Volumes & Mounts (volumes / volumeMounts):

config-vol mounts app-file-config at /etc/app/config (readOnly: true), creating a settings.conf file inside that directory.

secret-vol mounts app-credentials at /etc/app/secrets (readOnly: true), creating an api_token file inside that directory.

Resource Requests & Limits:

Requests: 50m CPU (0.05 cores) and 64Mi memory for scheduling guarantees.

Limits: 200m CPU (0.2 cores) and 128Mi memory cap before throttling or out-of-memory kills.

Health Probes:

readinessProbe: Sends an HTTP GET / on port 80 starting after 2s, every 5s. Controls whether traffic is routed to the pod.

livenessProbe: Sends an HTTP GET / on port 80 starting after 5s, every 10s. Restarts the container if it stops responding.
