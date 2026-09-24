# Exercise: Deploy a Web App on Docker & Kubernetes with a Load Balancer (3 Pods)
 
| | |
|---|---|
| **Level** | Beginner → Intermediate |
| **Time** | 90 – 120 minutes |
| **You will build** | A containerized web app running as **3 pods** on Kubernetes, exposed through a **LoadBalancer Service** that spreads traffic across all three |
| **You will learn** | Dockerfiles, container networking, Deployments, Services, probes, scaling, rolling updates, self-healing |
 
---
 
## Table of Contents
 
1. [Learning Objectives](#1-learning-objectives)
2. [Architecture Overview](#2-architecture-overview)
3. [Prerequisites](#3-prerequisites)
4. [Part 1 - Build the Web App](#part-1---build-the-web-app)
5. [Part 2 - Containerize with Docker](#part-2---containerize-with-docker)
6. [Part 3 - Warm-up: Load Balancing with Docker Compose + Nginx](#part-3---warm-up-load-balancing-with-docker-compose--nginx)
7. [Part 4 - Start a Local Kubernetes Cluster](#part-4---start-a-local-kubernetes-cluster)
8. [Part 5 - Deploy 3 Pods](#part-5---deploy-3-pods)
9. [Part 6 - Expose with a LoadBalancer Service](#part-6---expose-with-a-loadbalancer-service)
10. [Part 7 - Prove the Load Balancing Works](#part-7---prove-the-load-balancing-works)
11. [Part 8 - Break Things on Purpose](#part-8---break-things-on-purpose)
12. [Part 9 - Rolling Update & Rollback](#part-9---rolling-update--rollback)
13. [Cleanup](#cleanup)
14. [Troubleshooting](#troubleshooting)
15. [Knowledge Check](#knowledge-check)
16. [Bonus Challenges](#bonus-challenges)
17. [Answer Key](#answer-key)
---
 
## 1. Learning Objectives
 
By the end of this exercise you will be able to:
 
- [ ] Write a production-minded `Dockerfile` (non-root user, health check, configurable version)
- [ ] Run and test a container locally
- [ ] Explain the difference between load balancing **at the Docker level** and **at the Kubernetes level**
- [ ] Write a `Deployment` manifest with **3 replicas**, resource limits, and readiness/liveness probes
- [ ] Write a `Service` of type `LoadBalancer` and explain how it selects pods via labels
- [ ] **Prove** with data that requests are distributed across all 3 pods
- [ ] Observe Kubernetes **self-healing**, **scaling**, and **zero-downtime rolling updates**
---
 
## 2. Architecture Overview
 
```
                        ┌──────────────────────────────────────────────┐
                        │              Kubernetes cluster              │
                        │                                              │
   curl / browser       │   ┌────────────────────┐                     │
  ─────────────────────►│   │  Service           │                     │
   http://<EXTERNAL-IP> │   │  webapp-lb         │                     │
                        │   │  type: LoadBalancer│                     │
                        │   │  port 80 → 3000    │                     │
                        │   └─────────┬──────────┘                     │
                        │             │  selector: app=webapp          │
                        │     ┌───────┼────────────────┐               │
                        │     ▼       ▼                ▼               │
                        │  ┌──────┐ ┌──────┐       ┌──────┐            │
                        │  │ Pod1 │ │ Pod2 │       │ Pod3 │            │
                        │  │:3000 │ │:3000 │       │:3000 │            │
                        │  └──────┘ └──────┘       └──────┘            │
                        │        managed by Deployment "webapp"        │
                        │              (replicas: 3)                   │
                        └──────────────────────────────────────────────┘
```
 
**Key idea:** The Service has a stable virtual IP. Kubernetes keeps a list of *ready* pod IPs that match its label selector and distributes new connections across them. Pods can die and be replaced; the Service address never changes.
 
> **Note on "how" it balances:** `kube-proxy` balances **per TCP connection**, not per HTTP request. Tools like `curl` open a new connection each time, so you will see a spread. A browser that reuses a keep-alive connection may appear "stuck" on one pod. This is expected behavior and is discussed in [Part 7](#part-7---prove-the-load-balancing-works).
 
---
 
## 3. Prerequisites
 
Install the following and verify each version command works.
 
| Tool | Purpose | Verify |
|---|---|---|
| Docker Desktop or Docker Engine (20.10+) | Build/run containers | `docker --version` |
| Docker Compose v2 | Part 3 | `docker compose version` |
| `kubectl` | Talk to Kubernetes | `kubectl version --client` |
| `minikube` | Local Kubernetes cluster | `minikube version` |
| `curl` | Send test requests | `curl --version` |
| A text editor | Edit files | - |
 
**Recommended resources:** 2 CPUs, 4 GB RAM free, ~3 GB disk.
 
> **Using `kind`, `k3d`, or Docker Desktop Kubernetes instead?** The manifests work everywhere, but a `LoadBalancer` Service will stay in `<pending>` on those platforms unless you add something like MetalLB. This guide uses **minikube** because `minikube tunnel` gives a real `EXTERNAL-IP` with no extra setup.
 
---
 
## Part 1 - Build the Web App
 
We use a tiny **dependency-free Node.js** server so there is nothing to `npm install`. The important feature: **every response reports which pod served it.** That is what lets us *see* load balancing.
 
### 1.1 Create the project structure
 
```bash
mkdir -p k8s-lb-lab/{app,k8s,nginx}
cd k8s-lb-lab
```
 
Final layout you will end up with:
 
```
k8s-lb-lab/
├── app/
│   ├── app.js
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── k8s/
│   ├── 00-namespace.yaml
│   ├── 01-deployment.yaml
│   └── 02-service.yaml
├── nginx/
│   └── nginx.conf
└── docker-compose.yml
```
 
### 1.2 `app/package.json`
 
```json
{
  "name": "k8s-lb-lab",
  "version": "1.0.0",
  "description": "Tiny app that reports which pod served the request",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "license": "MIT"
}
```
 
### 1.3 `app/app.js`
 
```javascript
'use strict';
 
const http = require('http');
const os = require('os');
 
const PORT = parseInt(process.env.PORT || '3000', 10);
const VERSION = process.env.APP_VERSION || 'v1';
const POD_NAME = process.env.POD_NAME || os.hostname(); // set via the Downward API in K8s
const POD_IP = process.env.POD_IP || 'n/a';
const STARTED_AT = new Date().toISOString();
 
let requestCount = 0;
let ready = true;          // toggled by POST /toggle-ready (used in Part 8)
let shuttingDown = false;
 
// Give every pod its own colour so it's obvious in a browser
function colorFor(text) {
  let hash = 0;
  for (const ch of text) hash = (hash * 31 + ch.charCodeAt(0)) % 360;
  return `hsl(${hash}, 65%, 45%)`;
}
 
function send(res, status, body, type = 'application/json') {
  res.writeHead(status, { 'Content-Type': type });
  res.end(body);
}
 
const server = http.createServer((req, res) => {
  const path = req.url.split('?')[0];
 
  // ---- Probe endpoints (not counted as user traffic) ----
  if (path === '/healthz') {
    return send(res, 200, 'ok', 'text/plain');
  }
  if (path === '/readyz') {
    return ready && !shuttingDown
      ? send(res, 200, 'ready', 'text/plain')
      : send(res, 503, 'not ready', 'text/plain');
  }
  if (path === '/toggle-ready' && req.method === 'POST') {
    ready = !ready;
    console.log(`[${POD_NAME}] readiness toggled -> ${ready}`);
    return send(res, 200, JSON.stringify({ pod: POD_NAME, ready }));
  }
 
  // ---- User traffic ----
  requestCount++;
  console.log(`${new Date().toISOString()} ${req.method} ${req.url} served by ${POD_NAME}`);
 
  if (path === '/api/info') {
    return send(
      res,
      200,
      JSON.stringify({
        pod: POD_NAME,
        podIP: POD_IP,
        version: VERSION,
        requestsServed: requestCount,
        startedAt: STARTED_AT,
      })
    );
  }
 
  const html = `<!DOCTYPE html>
<html>
  <head><meta charset="utf-8"><title>LB Lab</title></head>
  <body style="font-family:sans-serif;color:#fff;background:${colorFor(POD_NAME)};text-align:center;padding-top:10vh">
    <h1>Hello from pod</h1>
    <h2 style="font-family:monospace">${POD_NAME}</h2>
    <p>Version: <b>${VERSION}</b> &nbsp;|&nbsp; Pod IP: <b>${POD_IP}</b></p>
    <p>Requests served by this pod: <b>${requestCount}</b></p>
    <p style="opacity:.7">Refresh the page. Did the colour change?</p>
  </body>
</html>`;
  send(res, 200, html, 'text/html');
});
 
server.listen(PORT, () => {
  console.log(`[${POD_NAME}] listening on :${PORT} (version ${VERSION})`);
});
 
// Graceful shutdown: Kubernetes sends SIGTERM before killing a pod
process.on('SIGTERM', () => {
  console.log(`[${POD_NAME}] SIGTERM received, draining...`);
  shuttingDown = true;
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 10000).unref();
});
```
 
### 1.4 Run it without Docker (sanity check)
 
```bash
cd app
node app.js
```
 
In a second terminal:
 
```bash
curl http://localhost:3000/api/info
```
 
**Expected:** JSON containing your machine's hostname as `pod`. Stop the server with `Ctrl+C`.
 
> ✅ **Checkpoint 1:** You get a JSON response with `pod`, `version`, and `requestsServed`.
> *No Node installed locally?* Skip to Part 2, and run the checks against the container instead.
 
---
 
## Part 2 - Containerize with Docker
 
### 2.1 `app/.dockerignore`
 
```
node_modules
npm-debug.log
.git
.gitignore
Dockerfile
.dockerignore
```
 
### 2.2 `app/Dockerfile`
 
```dockerfile
FROM node:22-alpine
 
# Build-time argument so we can bake a version into the image (used in Part 9)
ARG APP_VERSION=v1
ENV APP_VERSION=${APP_VERSION} \
    NODE_ENV=production \
    PORT=3000
 
WORKDIR /app
 
COPY package.json ./
COPY app.js ./
 
# Never run as root inside a container
USER node
 
EXPOSE 3000
 
# Lets `docker ps` show (healthy) / (unhealthy)
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/healthz || exit 1
 
CMD ["node", "app.js"]
```
 
**Read it line by line.** Be ready to answer: *Why `USER node`? Why does `EXPOSE` not actually publish a port?* (See [Knowledge Check](#knowledge-check).)
 
### 2.3 Build the image
 
```bash
cd app
docker build -t webapp:1.0 --build-arg APP_VERSION=v1 .
docker images webapp
```
 
### 2.4 Run one container
 
```bash
docker run -d --name webapp-solo -p 8081:3000 webapp:1.0
```
 
Test it:
 
```bash
curl http://localhost:8081/api/info
docker ps                       # look for "(healthy)" after ~10s
docker logs webapp-solo
```
 
Open <http://localhost:8081> in a browser. Note the colour and pod name (it will be the container ID).
 
Clean up:
 
```bash
docker rm -f webapp-solo
```
 
> ✅ **Checkpoint 2:** `docker ps` showed the container as **healthy**, and `curl` returned JSON with `"version":"v1"`.
 
---
 
## Part 3 - Warm-up: Load Balancing with Docker Compose + Nginx
 
Before Kubernetes, see the same idea in plain Docker: **one entry point, three identical backends**.
 
### 3.1 `nginx/nginx.conf`
 
```nginx
events {}
 
http {
  upstream webapp_backend {
    # "app" is the Compose service name. Docker DNS returns one IP per replica,
    # and nginx will round-robin across all of them.
    server app:3000;
  }
 
  server {
    listen 80;
 
    location / {
      proxy_pass http://webapp_backend;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
    }
  }
}
```
 
### 3.2 `docker-compose.yml` (in the project root)
 
```yaml
services:
  app:
    build:
      context: ./app
      args:
        APP_VERSION: v1
    expose:
      - "3000"          # reachable by other containers, NOT published to the host
 
  nginx:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app
```
 
### 3.3 Start 3 replicas
 
```bash
docker compose up -d --build --scale app=3
docker compose ps
```
 
You should see **three** `app` containers and one `nginx`.
 
### 3.4 Send traffic and count who answered
 
```bash
for i in $(seq 1 30); do
  curl -s http://localhost:8080/api/info | grep -o '"pod":"[^"]*"'
done | sort | uniq -c
```
 
**Expected output (IDs will differ):**
 
```
     10 "pod":"3f9a1c2b7d10"
     10 "pod":"a81be4c55e02"
     10 "pod":"c7d09e1f3a44"
```
 
Nginx round-robins, so you should see an even 10/10/10 split.
 
### 3.5 Clean up
 
```bash
docker compose down
```
 
> ✅ **Checkpoint 3:** Three different container IDs answered your requests.
>
> 💭 **Think about it:** What are the limitations of this setup? What happens if one container crashes? Who restarts it? What if you want to scale to 10 across multiple machines? *Kubernetes exists to answer these questions.*
 
---
 
## Part 4 - Start a Local Kubernetes Cluster
 
### 4.1 Start minikube
 
```bash
minikube start --driver=docker --cpus=2 --memory=3072
kubectl get nodes
```
 
**Expected:**
 
```
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   1m    v1.xx.x
```
 
### 4.2 Make the image available to the cluster
 
minikube runs its own container runtime, so it can't see images in your local Docker. Load it in:
 
```bash
minikube image load webapp:1.0
minikube image ls | grep webapp
```
 
> **Why?** The manifest references `webapp:1.0`, which exists nowhere but your laptop. In real life you would push to a registry (Docker Hub, GHCR, ECR, ACR) and the cluster would pull from there.
 
> ✅ **Checkpoint 4:** `kubectl get nodes` shows `Ready`, and `webapp:1.0` appears in `minikube image ls`.
 
---
 
## Part 5 - Deploy 3 Pods
 
### 5.1 `k8s/00-namespace.yaml`
 
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: lb-lab
```
 
### 5.2 `k8s/01-deployment.yaml`
 
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: lb-lab
  labels:
    app: webapp
spec:
  replicas: 3                       # <-- the three pods
  selector:
    matchLabels:
      app: webapp                   # must match the pod template labels below
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                   # allow 1 extra pod during updates
      maxUnavailable: 0             # never drop below 3 ready pods
  template:
    metadata:
      labels:
        app: webapp                 # <-- the Service will select on this label
    spec:
      containers:
        - name: webapp
          image: webapp:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          env:
            # Downward API: expose pod metadata to the app
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_IP
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
          readinessProbe:           # controls whether the pod receives traffic
            httpGet:
              path: /readyz
              port: 3000
            initialDelaySeconds: 2
            periodSeconds: 3
          livenessProbe:            # controls whether the pod gets restarted
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```
 
### 5.3 Apply and watch
 
```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-deployment.yaml
 
# Save typing: make lb-lab the default namespace for this terminal's context
kubectl config set-context --current --namespace=lb-lab
 
kubectl get pods -o wide --watch
```
 
Press `Ctrl+C` once all three show `1/1 Running`.
 
**Expected:**
 
```
NAME                      READY   STATUS    RESTARTS   AGE   IP            NODE
webapp-6d8c9b7f5d-4kq7x   1/1     Running   0          20s   10.244.0.5    minikube
webapp-6d8c9b7f5d-m9zt2   1/1     Running   0          20s   10.244.0.6    minikube
webapp-6d8c9b7f5d-xw5lp   1/1     Running   0          20s   10.244.0.7    minikube
```
 
Three pods, three different IPs. Inspect the hierarchy Kubernetes created for you:
 
```bash
kubectl get deployment,replicaset,pods
```
 
> ✅ **Checkpoint 5:** 3 pods, all `1/1 Running`. Write down the three pod names, you'll need them later.
 
---
 
## Part 6 - Expose with a LoadBalancer Service
 
### 6.1 `k8s/02-service.yaml`
 
```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-lb
  namespace: lb-lab
spec:
  type: LoadBalancer
  selector:
    app: webapp            # <-- matches the label on the pods
  ports:
    - name: http
      port: 80             # port exposed by the load balancer
      targetPort: 3000     # port the container listens on
      protocol: TCP
```
 
### 6.2 Apply it
 
```bash
kubectl apply -f k8s/02-service.yaml
kubectl get svc webapp-lb
```
 
At first you will see:
 
```
NAME        TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
webapp-lb   LoadBalancer   10.96.45.121   <pending>     80:31234/TCP   5s
```
 
`<pending>` is normal on a local cluster: there is no cloud provider to create a load balancer.
 
### 6.3 Give it an external IP with `minikube tunnel`
 
Open a **new terminal** and leave it running (it may ask for your admin/sudo password):
 
```bash
minikube tunnel
```
 
Back in your first terminal:
 
```bash
kubectl get svc webapp-lb --watch
```
 
```
NAME        TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
webapp-lb   LoadBalancer   10.96.45.121   127.0.0.1     80:31234/TCP   40s
```
 
> On Linux the EXTERNAL-IP is usually a `10.x` address; with the Docker driver on macOS/Windows it is `127.0.0.1`. Either is fine.
 
### 6.4 Capture the address into a variable
 
```bash
LB_IP=$(kubectl get svc webapp-lb -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "Load balancer: http://$LB_IP"
curl http://$LB_IP/api/info
```
 
### 6.5 Confirm the Service knows about all 3 pods
 
```bash
kubectl describe svc webapp-lb
```
 
Look for the `Endpoints:` line. It must list **three** `IP:3000` addresses that match the pod IPs from Part 5.
 
```bash
kubectl get endpointslices -l kubernetes.io/service-name=webapp-lb
```
 
> ✅ **Checkpoint 6:** `EXTERNAL-IP` is populated, `curl` works, and `describe svc` shows 3 endpoints.
 
**No tunnel available?** Fallbacks:
 
| Option | Command | Caveat |
|---|---|---|
| minikube service URL | `minikube service webapp-lb -n lb-lab --url` | Works; keeps a terminal open on some drivers |
| `kubectl port-forward` | `kubectl port-forward svc/webapp-lb 8000:80` | ⚠️ **Pins to ONE pod.** Fine for debugging, but it will *not* demonstrate load balancing |
 
---
 
## Part 7 - Prove the Load Balancing Works
 
### 7.1 The 30-request test
 
```bash
for i in $(seq 1 30); do
  curl -s http://$LB_IP/api/info | grep -o '"pod":"[^"]*"'
done | sort | uniq -c
```
 
**Expected (pod names will differ):**
 
```
      9 "pod":"webapp-6d8c9b7f5d-4kq7x"
     11 "pod":"webapp-6d8c9b7f5d-m9zt2"
     10 "pod":"webapp-6d8c9b7f5d-xw5lp"
```
 
The split will be **roughly** even, not exactly 10/10/10. Standard `kube-proxy` (iptables mode) picks a backend *randomly* per new connection, whereas Nginx in Part 3 used strict round-robin.
 
### 7.2 Run a bigger sample
 
```bash
for i in $(seq 1 300); do
  curl -s http://$LB_IP/api/info | grep -o '"pod":"[^"]*"'
done | sort | uniq -c
```
 
With more requests the distribution converges toward ~100 each.
 
### 7.3 Look at it from the pods' point of view
 
Open three terminals (or use `tmux`) and tail each pod's logs:
 
```bash
kubectl logs -f <pod-name-1>
kubectl logs -f <pod-name-2>
kubectl logs -f <pod-name-3>
```
 
Or all at once:
 
```bash
kubectl logs -f -l app=webapp --prefix --max-log-requests=5
```
 
Now fire requests from another terminal and watch them land on different pods.
 
### 7.4 Try the browser
 
Open `http://<LB_IP>` and refresh repeatedly.
 
> **Q:** Why might the browser show the same pod many times in a row even though the load balancer is working?
> **Hint:** Think about HTTP keep-alive and *per-connection* balancing. Try a private window, or a different browser, and compare. See the [Answer Key](#answer-key).
 
### 7.5 Record your results
 
Fill in this table in your notes (or your PR/wiki comment):
 
| Pod | Requests received (of 300) | % |
|---|---|---|
| pod-1 | | |
| pod-2 | | |
| pod-3 | | |
 
> ✅ **Checkpoint 7:** All three pods received traffic, and each got a meaningful share (roughly 25–40% each of the 300).
 
---
 
## Part 8 - Break Things on Purpose
 
This is where Kubernetes earns its keep. Keep a load test running in one terminal:
 
```bash
# Terminal A: continuous traffic, prints the pod that answered (or FAIL)
while true; do
  curl -s -m 2 http://$LB_IP/api/info | grep -o '"pod":"[^"]*"' || echo "FAIL"
  sleep 0.5
done
```
 
And a watcher in another:
 
```bash
# Terminal B
kubectl get pods --watch
```
 
### Experiment A: Kill a pod (self-healing)
 
```bash
kubectl delete pod <one-of-your-pod-names>
```
 
**Observe:**
- The deleted pod goes `Terminating`
- A new pod appears within seconds to restore the replica count to 3
- Terminal A keeps answering (from the other two pods, then all three again)
*Record:* How many `FAIL`s did you see? Why is it usually 0 or very few?
 
### Experiment B: Scale up and down
 
```bash
kubectl scale deployment webapp --replicas=5
kubectl get pods
kubectl describe svc webapp-lb | grep Endpoints     # 5 endpoints?
 
kubectl scale deployment webapp --replicas=3
```
 
Watch Terminal A: new pod names appear in the output as new pods become ready.
 
### Experiment C: Make one pod "not ready" (traffic removal without restart)
 
The app has a `POST /toggle-ready` endpoint that flips its readiness. Because a `Service` only sends traffic to **ready** pods, this lets us simulate "pod is alive but temporarily can't serve" (e.g., warming a cache or a lost DB connection).
 
```bash
POD=$(kubectl get pods -l app=webapp -o jsonpath='{.items[0].metadata.name}')
 
# port-forward straight to that ONE pod (that's the right use for port-forward!)
kubectl port-forward pod/$POD 9000:3000 &
sleep 2
curl -X POST http://localhost:9000/toggle-ready
```
 
Now observe:
 
```bash
kubectl get pods                                   # that pod shows READY 0/1
kubectl describe svc webapp-lb | grep Endpoints    # only 2 endpoints
```
 
Terminal A should now show **only two** distinct pod names, and the pod is *not* restarted (`RESTARTS` stays 0). Bring it back:
 
```bash
curl -X POST http://localhost:9000/toggle-ready
kill %1        # stop the port-forward
```
 
The endpoint list returns to 3.
 
### Experiment D: Session affinity (sticky sessions)
 
By default, traffic is spread across pods. Some apps need a client to keep hitting the same pod.
 
```bash
kubectl patch svc webapp-lb -p '{"spec":{"sessionAffinity":"ClientIP"}}'
 
for i in $(seq 1 20); do
  curl -s http://$LB_IP/api/info | grep -o '"pod":"[^"]*"'
done | sort | uniq -c
```
 
**Expected:** all 20 requests hit **one** pod. Revert it:
 
```bash
kubectl patch svc webapp-lb -p '{"spec":{"sessionAffinity":"None"}}'
```
 
> ✅ **Checkpoint 8:** You can explain, in your own words, the difference between a **readiness** failure (removed from Service, not restarted) and a **liveness** failure (container restarted).
 
---
 
## Part 9 - Rolling Update & Rollback
 
Deploy a new version **with zero downtime** while Terminal A keeps running.
 
### 9.1 Build v2 and load it
 
```bash
cd app
docker build -t webapp:2.0 --build-arg APP_VERSION=v2 .
minikube image load webapp:2.0
cd ..
```
 
### 9.2 Roll it out
 
```bash
kubectl set image deployment/webapp webapp=webapp:2.0
kubectl rollout status deployment/webapp
```
 
Check the responses; `version` should transition from `v1` to `v2`:
 
```bash
for i in $(seq 1 20); do
  curl -s http://$LB_IP/api/info | grep -o '"version":"[^"]*"'
done | sort | uniq -c
```
 
Because we set `maxUnavailable: 0` and `maxSurge: 1`, Kubernetes starts one new pod, waits for it to be **ready**, then terminates an old one, repeated until all three are `v2`. Terminal A should show **no FAILs**.
 
### 9.3 Roll back
 
Pretend v2 has a bug:
 
```bash
kubectl rollout history deployment/webapp
kubectl rollout undo deployment/webapp
kubectl rollout status deployment/webapp
 
curl http://$LB_IP/api/info      # back to "version":"v1"
```
 
> ✅ **Checkpoint 9:** You updated to v2 and rolled back to v1 with no failed requests.
 
---
 
## Cleanup
 
```bash
# Stop the tunnel (Ctrl+C in its terminal), then:
kubectl delete namespace lb-lab          # removes deployment, pods, service in one go
kubectl config set-context --current --namespace=default
 
docker compose down 2>/dev/null
docker rmi webapp:1.0 webapp:2.0
 
minikube stop                            # or: minikube delete   (removes the cluster entirely)
```
 
---
 
## Troubleshooting
 
| Symptom | Likely cause | Fix |
|---|---|---|
| Pod status `ErrImagePull` / `ImagePullBackOff` | Cluster can't find `webapp:1.0` | Run `minikube image load webapp:1.0`. Ensure the tag isn't `latest` and `imagePullPolicy: IfNotPresent` is set |
| Pod `CrashLoopBackOff` | App crashed on start | `kubectl logs <pod>` and `kubectl describe pod <pod>` |
| Pod `Running` but `READY 0/1` | Readiness probe failing | `kubectl describe pod <pod>` → Events; check path `/readyz` and port `3000` |
| `EXTERNAL-IP` stuck on `<pending>` | `minikube tunnel` not running | Start `minikube tunnel` in a separate terminal and keep it open |
| `curl` to LB IP times out | Tunnel stopped, or wrong IP | Re-run `kubectl get svc`; restart tunnel |
| `describe svc` shows `Endpoints: <none>` | Selector doesn't match pod labels | Compare `spec.selector` in the Service with `spec.template.metadata.labels` in the Deployment |
| Every request goes to the same pod | Using `port-forward`, browser keep-alive, or `sessionAffinity: ClientIP` | Use `curl` against the LB IP and check the Service spec |
| `docker compose up --scale` shows all traffic to one container | Nginx started before replicas existed | `docker compose down && docker compose up -d --scale app=3` |
| Port already in use (8080/8081) | Another process is using it | Change the host port in the command or Compose file |
 
**Handy debugging commands:**
 
```bash
kubectl get all
kubectl describe pod <pod>
kubectl logs <pod> --previous          # logs from the crashed container
kubectl get events --sort-by=.lastTimestamp
kubectl exec -it <pod> -- sh           # shell into a pod
```
 
---
 
## Knowledge Check
 
Answer these without looking back. Solutions are in the [Answer Key](#answer-key).
 
1. In the Dockerfile, what does `EXPOSE 3000` actually do? Does it publish the port?
2. Why do we run the container as `USER node` instead of root?
3. What is the relationship between a **Deployment**, a **ReplicaSet**, and a **Pod**?
4. How does the Service know which pods to send traffic to?
5. What is the difference between `port` and `targetPort` in the Service?
6. What's the difference between a **readiness** probe and a **liveness** probe? What did each do in this lab?
7. Why did `kubectl port-forward svc/webapp-lb` not demonstrate load balancing?
8. With `maxSurge: 1` and `maxUnavailable: 0` and 3 replicas, what is the maximum number of pods that can exist during a rolling update? The minimum number of *ready* pods?
9. Why is the Nginx test (Part 3) evenly split while the `kube-proxy` test is only roughly even?
10. On a real cloud (EKS, GKE, AKS), what would create the actual load balancer when you apply a `type: LoadBalancer` Service?
---
 
## Bonus Challenges
 
Pick any that interest you.
 
1. **Add an Ingress.** Enable it with `minikube addons enable ingress`, change the Service to `ClusterIP`, and route `http://webapp.local` to it via an `Ingress` resource.
2. **Horizontal Pod Autoscaler.** Enable `metrics-server`, create an HPA (`min 3, max 6, target CPU 50%`), and generate load with `hey` or `ab` to watch it scale out.
3. **PodDisruptionBudget.** Add a PDB with `minAvailable: 2`, then run `kubectl drain minikube --ignore-daemonsets` and note how it behaves.
4. **Topology spread.** Add `topologySpreadConstraints` so pods spread across nodes (use `minikube start --nodes 3` first).
5. **Config via ConfigMap.** Move `APP_VERSION` into a `ConfigMap`, change it, and trigger a rollout restart with `kubectl rollout restart deployment/webapp`.
6. **Multi-stage build + image size.** Compare image sizes for `node:22` vs `node:22-alpine` vs a distroless base.
7. **Push to a registry.** Push the image to GitHub Container Registry (`ghcr.io`) and update the Deployment to pull from it (you'll need an `imagePullSecret` if it's private).
8. **CI pipeline.** Write a GitHub Actions workflow that builds the image on each push and runs `kubectl apply --dry-run=client -f k8s/`.
---
 
## Answer Key
 
<details>
<summary><b>Click to expand</b></summary>
**Knowledge Check**
 
1. `EXPOSE` is documentation/metadata only, declaring which port the app listens on. It does **not** publish the port. You must use `-p` (docker run) or `ports:` (Compose).
2. Least privilege. If the app is compromised, an attacker doesn't get root inside the container, which reduces the blast radius (and many clusters enforce non-root via Pod Security Standards).
3. A **Deployment** manages **ReplicaSets** (one per version/template), and each ReplicaSet manages a set of identical **Pods**. You declare the desired state on the Deployment; the ReplicaSet keeps the pod count right.
4. Through the **label selector**: `spec.selector: app=webapp` in the Service matches pods with the label `app: webapp`. Kubernetes maintains the matching pod IPs as **EndpointSlices**, and only *ready* pods are included.
5. `port` is the port the Service exposes (80). `targetPort` is the port on the pod/container that receives the traffic (3000).
6. **Readiness:** "Can this pod receive traffic right now?" Failing removes it from the Service endpoints without restarting it (Experiment C). **Liveness:** "Is this container healthy or stuck?" Failing causes the kubelet to restart the container.
7. `port-forward` creates a tunnel from your machine to **one specific pod** (it resolves the Service to a single pod when it starts). Traffic never goes through the Service's load balancing.
8. Max pods: **4** (3 + `maxSurge` 1). Min ready pods: **3** (`maxUnavailable: 0`).
9. Nginx uses deterministic **round-robin**. `kube-proxy` in iptables mode selects a backend **randomly** per new connection, which is even only in the long run (law of large numbers). IPVS mode supports round-robin and other algorithms.
10. The cloud provider's **cloud-controller-manager** sees the Service and provisions a cloud load balancer (AWS ELB/NLB, Google Cloud Load Balancer, Azure Load Balancer), then writes its address into the Service's `EXTERNAL-IP`. Locally, `minikube tunnel` plays that role.
**Part 7.4 - Why the browser sticks to one pod**
 
Load balancing happens **per TCP connection**. Browsers use HTTP keep-alive and reuse one connection for many requests, so all those requests go to the same pod. A new connection (new incognito window, a different browser, or `curl`) may be routed elsewhere.
 
**Experiment A - FAIL count**
 
Usually 0, as the Service only routes to ready pods and the other two keep serving. A brief blip is possible if a connection was mid-flight to the terminating pod. The app's `SIGTERM` handler and Kubernetes' endpoint removal reduce this.
 
**Experiment D - Session affinity**
 
`sessionAffinity: ClientIP` hashes on the client source IP, so all requests from the same client go to the same pod (default timeout 3 hours).
 
</details>
---
 
## Summary
 
You have now:
 
1. Built and containerized a web app
2. Seen load balancing at the Docker level (Compose + Nginx)
3. Deployed the app to Kubernetes as **3 pods** with probes and resource limits
4. Exposed it through a **LoadBalancer Service** and **proved** the traffic was spread across all three pods
5. Watched Kubernetes self-heal, scale, remove unready pods, and roll out/rollback versions with no downtime
**Next steps:** Ingress controllers, autoscaling, Helm charts, GitOps (Argo CD / Flux).