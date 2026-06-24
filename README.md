# ArgoCD Setup on Minikube — Step by Step

> **Environment:** Ubuntu 22.04 | Minikube v1.38.1 | Kubernetes v1.35.1 | Docker 29.2.1

---

## Prerequisites

- Minikube installed and running
- `kubectl` configured
- Docker running

---

## Step 1 — Start Minikube

```bash
minikube start
```

Verify it's running:

```bash
minikube status
```

Expected output:

```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

---

## Step 2 — Create ArgoCD Namespace

```bash
kubectl create namespace argocd
```

---

## Step 3 — Install ArgoCD

```bash
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

This installs all ArgoCD components including CRDs, RBAC, services, and deployments.

---

## Step 4 — Verify Pods are Running

```bash
kubectl get pods -n argocd
```

Expected — all 7 pods should show `1/1 Running`:

```
NAME                                                READY   STATUS    RESTARTS   AGE
argocd-application-controller-0                     1/1     Running   0          3m57s
argocd-applicationset-controller-77497b89df-gs9sf   1/1     Running   0          3m58s
argocd-dex-server-7c874c5958-k5dz6                  1/1     Running   0          3m58s
argocd-notifications-controller-6c5f7c5dcc-vc2df    1/1     Running   0          3m58s
argocd-redis-798565fd74-97ptk                       1/1     Running   0          3m58s
argocd-repo-server-59d57b7dcc-g5vdr                 1/1     Running   0          3m58s
argocd-server-7c8986577c-8tjc6                      1/1     Running   0          3m57s
```

---

## Step 5 — Expose ArgoCD UI (NodePort)

By default, `argocd-server` is a `ClusterIP` service (not accessible from outside). Change it to `NodePort`:

```bash
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "NodePort"}}'
```

> **Note:** Avoid using `kubectl edit` for this — it opens vim and is error-prone. The `patch` command is faster and safer.

Verify the service type changed:

```bash
kubectl get svc argocd-server -n argocd
```

Expected:

```
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
argocd-server   NodePort   10.105.189.252   <none>        80:32499/TCP,443:30796/TCP   42m
```

---

## Step 6 — Get the ArgoCD UI URL

```bash
minikube service list -n argocd
```

Or directly:

```bash
minikube service argocd-server -n argocd
```

Note the URL from the output, for example:

```
http://192.168.49.2:32499   (HTTP)
http://192.168.49.2:30796   (HTTPS)
```

Open the HTTPS URL in your browser.

---

## Step 7 — Get the Admin Password

The initial admin password is stored as a Kubernetes Secret:

```bash
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode
```

This prints the password directly — copy it.

**Login credentials:**

| Field    | Value                          |
|----------|--------------------------------|
| Username | `admin`                        |
| Password | Output from the command above  |

---

## Step 8 — Login to ArgoCD UI

1. Open `https://<minikube-ip>:<nodeport>` in browser
2. Accept the self-signed certificate warning
3. Login with `admin` and the password from Step 7

---

## Step 9 — Deploy Your First App (Guestbook)

### Via UI:

1. Click **New App**
2. Fill in:
   - **App Name:** `myfirst-argocd-project`
   - **Project:** `default`
   - **Repo URL:** `https://github.com/argoproj/argocd-example-apps`
   - **Path:** `guestbook`
   - **Cluster:** `https://kubernetes.default.svc`
   - **Namespace:** `default`
3. Click **Create**
4. Click **SYNC** → **Synchronize**

### Verify deployment:

```bash
kubectl get deploy
```

Expected:

```
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
guestbook-ui   1/1     1            1           1m
```

---

## ArgoCD Pod Reference

| Pod | Purpose |
|-----|---------|
| `argocd-application-controller` | Watches Git vs cluster state; triggers sync on drift |
| `argocd-server` | API server + Web UI |
| `argocd-repo-server` | Clones Git repos, renders Helm/Kustomize manifests |
| `argocd-applicationset-controller` | Manages bulk app generation via ApplicationSet CRDs |
| `argocd-dex-server` | SSO/OAuth authentication (GitHub, LDAP, Google, etc.) |
| `argocd-notifications-controller` | Sends alerts to Slack, email, Teams on sync events |
| `argocd-redis` | Caches app state and session data |

---

## Common Mistakes & Fixes

| Mistake | Fix |
|---------|-----|
| `kubectl describe argocd-initial-admin-secret` | Must specify resource type: `kubectl get secret argocd-initial-admin-secret -n argocd` |
| `kubectl apply namespace argocd` | Correct: `kubectl create namespace argocd` |
| Using `kubectl edit` to change service type | Use `kubectl patch` instead — faster and no vim needed |
| Forgetting `-n argocd` | All ArgoCD resources live in the `argocd` namespace |

---

## Useful Commands Cheatsheet

```bash
# Check all ArgoCD pods
kubectl get pods -n argocd

# Check all ArgoCD services
kubectl get svc -n argocd

# Get admin password
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath="{.data.password}" | base64 --decode

# Patch service to NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'

# Get UI URL
minikube service argocd-server -n argocd

# Watch pods live
kubectl get pods -n argocd -w
```

---

*Setup completed on: June 24, 2026*
