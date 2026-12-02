# Kubernetes Day 4 - ConfigMap as Environment Variables and Volume Mounts

## Goal

Use a Kubernetes ConfigMap to provide non-sensitive configuration to the Flask application.

The ConfigMap was used in two ways:

1. As an environment variable for the Flask application.
2. As files mounted inside the Pod.

---

## Starting point

Previously, the Flask application port was written directly inside `deployment.yaml`:

```yaml
env:
  - name: PORT
    value: "5000"
```

This works, but configuration is mixed with Deployment configuration.

The goal was to separate non-sensitive application configuration into a ConfigMap.

---

## What is a ConfigMap?

A ConfigMap stores non-sensitive configuration as key-value pairs.

Examples:

```text
PORT
APP_ENV
DATABASE_HOST
DATABASE_PORT
LOG_LEVEL
```

A ConfigMap should not contain passwords, API keys, or tokens. Sensitive values should be stored in a Kubernetes Secret.

---

## ConfigMap created

Created:

```text
k8s/configmap.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: task-api-config
data:
  PORT: "5000"
  APP_ENV: "development"
```

### Explanation

| Field | Meaning |
|---|---|
| `apiVersion: v1` | Kubernetes API version used for ConfigMap resources. |
| `kind: ConfigMap` | Creates a ConfigMap resource. |
| `metadata.name` | Names the ConfigMap `task-api-config`. |
| `data` | Stores non-sensitive key-value configuration. |
| `PORT` | Port used by Flask. |
| `APP_ENV` | Application environment value, added for learning volume mounts. |

---

## ConfigMap as an environment variable

The Deployment was updated so that the `PORT` value comes from the ConfigMap.

```yaml
env:
  - name: PORT
    valueFrom:
      configMapKeyRef:
        name: task-api-config
        key: PORT
```

This means:

```text
ConfigMap: task-api-config
        ↓
Key: PORT
        ↓
Value: 5000
        ↓
Pod environment variable: PORT=5000
        ↓
Flask reads: os.getenv("PORT")
```

The Flask application already contains:

```python
port = int(os.getenv("PORT", "5000"))
```

So it receives the port configuration without the value being written directly in the Deployment.

---

## ConfigMap as a volume mount

The ConfigMap was also mounted inside the container as files.

```yaml
volumeMounts:
  - name: task-api-config-volume
    mountPath: /app/config
    readOnly: true
```

This mounts the ConfigMap inside the container at:

```text
/app/config
```

The corresponding Pod-level volume definition is:

```yaml
volumes:
  - name: task-api-config-volume
    configMap:
      name: task-api-config
```

### Volume mount flow

```text
ConfigMap: task-api-config
        ↓
Kubernetes volume: task-api-config-volume
        ↓
Mounted inside container at: /app/config
        ↓
Files created:
  /app/config/PORT
  /app/config/APP_ENV
```

The files contain:

```text
/app/config/PORT      → 5000
/app/config/APP_ENV   → development
```

`readOnly: true` means the container can read the configuration files but cannot modify them.

---

## Why use both methods?

| Method | Best use |
|---|---|
| Environment variable | Small configuration values such as port, environment, log level, or database host. |
| Volume mount | Applications that need configuration files such as `config.yaml`, `nginx.conf`, or `application.properties`. |

For this Flask application, the environment variable method is actively used by the app.

The volume mount was added to practise the second standard ConfigMap pattern: providing configuration as files inside a container.


---

## Apply commands

First create the ConfigMap:

```powershell
kubectl apply -f k8s/configmap.yaml
```

Then apply the updated Deployment:

```powershell
kubectl apply -f k8s/deployment.yaml
```

Check whether Kubernetes successfully created the updated Pod:

```powershell
kubectl rollout status deployment/task-api-deployment
```

Check Pods:

```powershell
kubectl get pods
```

---

## What `kubectl rollout status` does

When `deployment.yaml` changes, Kubernetes replaces the old Pod with a new Pod containing the ConfigMap configuration.

```text
Updated Deployment applied
→ Kubernetes detects the Pod template changed
→ New ReplicaSet is created
→ New Pod starts with ConfigMap values
→ New Pod becomes ready
→ Old Pod is removed
→ Rollout succeeds
```

Command:

```powershell
kubectl rollout status deployment/task-api-deployment
```

Successful result:

```text
deployment "task-api-deployment" successfully rolled out
```

---

## Verification inside the Pod

Open a shell inside the Flask Pod:

```powershell
kubectl exec -it deployment/task-api-deployment -- sh
```

The space in `-- sh` is important:

```text
-- sh  ✅ correct
--sh    ❌ interpreted as kubectl flag
-sh     ❌ interpreted as option
```

Inside the Pod, verify the environment variable:

```sh
echo $PORT
```

Expected:

```text
5000
```

Verify mounted ConfigMap files:

```sh
ls /app/config
```

Expected:

```text
PORT
APP_ENV
```

Read the mounted file values:

```sh
cat /app/config/PORT
cat /app/config/APP_ENV
```

Expected:

```text
5000
development
```

Exit the Pod shell:

```sh
exit
```

---

## Verify the application

The existing NodePort Service still selects Pods using this label:

```yaml
app: task-api
```

Therefore, the Flask application remains available through the existing Service URL.

```powershell
minikube service task-api-service --url
```

Then test:

```text
http://127.0.0.1:<MINIKUBE-PORT>/health
```

Expected response:

```json
{
  "status": "ok"
}
```

---

## Issue encountered

While checking Pods, Kubernetes could not connect to the Minikube API server:

```text
Unable to connect to the server:
dial tcp 127.0.0.1:<PORT>: connectex:
No connection could be made because the target machine actively refused it.
```

### Reason

Minikube was stopped, so the Kubernetes API server was unavailable.

### Fix

Started Minikube again:

```powershell
minikube start --driver=docker --cni=bridge
```

Then verified:

```powershell
kubectl get nodes
```

Expected healthy state:

```text
minikube   Ready
```

---

## What passed

- Created `task-api-config` ConfigMap.
- Stored `PORT=5000` and `APP_ENV=development`.
- Updated the Flask Deployment to read `PORT` from the ConfigMap.
- Mounted ConfigMap data as read-only files at `/app/config`.
- Confirmed the updated Deployment rollout completed.
- Verified `PORT=5000` inside the Pod.
- Verified ConfigMap files existed at `/app/config`.
- Verified the Flask API remained reachable through the NodePort Service.

---

## Key learnings

- ConfigMap stores non-sensitive configuration outside application code.
- A ConfigMap can provide values as environment variables.
- A ConfigMap can also provide values as mounted files.
- `volumeMounts` decides where the volume appears inside the container.
- `volumes` defines where the Pod volume gets its data.
- A ConfigMap key becomes a file when mounted as a volume.
- The same image can be configured differently in development, test, and production using different ConfigMaps.
- `kubectl rollout status` checks whether a Deployment update finished successfully.
- Passwords, API keys, tokens, and credentials must not be stored in ConfigMaps.

---

## Final flow

```text
ConfigMap: task-api-config
├── PORT=5000
└── APP_ENV=development
        ↓
Deployment
├── PORT injected as an environment variable
└── ConfigMap mounted at /app/config
        ↓
Flask Pod
├── os.getenv("PORT") returns 5000
├── /app/config/PORT contains 5000
└── /app/config/APP_ENV contains development
```

---

## Next step

Create a Kubernetes Secret for sensitive database credentials.

```text
ConfigMap
→ non-sensitive values:
  PORT, APP_ENV, DATABASE_HOST, DATABASE_PORT, DATABASE_NAME

Secret
→ sensitive values:
  DATABASE_USER, DATABASE_PASSWORD
```