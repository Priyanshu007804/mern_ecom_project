# Zenith E-Commerce — Frontend & Ingress (Kubernetes)

React + Vite storefront for the **Zenith MERN E-Commerce** platform, containerized with Docker and deployed on **Kubernetes** behind an **NGINX Ingress** controller.

> **Backend & Database Repository:** [Priyanshu007804/mern_ecom_backend](https://github.com/Priyanshu007804/mern_ecom_backend)

---

## Architecture

```text
               [ Browser: http://localhost ]
                             │
                             ▼
               ┌───────────────────────────┐
               │   NGINX Ingress (Port 80) │
               └───────┬───────────┬───────┘
             path: /   │           │  path: /api
                       ▼           ▼
          [frontend-service]   [backend-service]
           (ClusterIP:5173)     (ClusterIP:5000)
                       │
                       ▼
          [frontend-deployment (2 Replicas)]
           └── Liveness & Readiness Probes (HTTP GET / :5173)
```

---

## Kubernetes Features Implemented

* **High Availability Deployment:** `frontend.yml` runs 2 replicas of the React/Vite container behind `frontend-service` (`ClusterIP:5173`) with resource `requests`/`limits` and `livenessProbe`/`readinessProbe`.
* **Path-Based Ingress Routing:** `ingress.yml` routes `/` to `frontend-service:5173` and `/api` to `backend-service:5000` under a single entry point, eliminating CORS issues and manual port-forwarding.
* **Environment-Agnostic API Config:** `src/common/index.js` uses `import.meta.env.VITE_BACKEND_URL ?? ""` so relative `/api/...` routes work seamlessly behind Ingress while supporting custom backend URLs in local dev.

---

## Docker Image

```bash
docker build -t priyanshu107/mern-ecom-app:v2 .
docker push priyanshu107/mern-ecom-app:v2
```

---

## Deploy to Kubernetes

> **Prerequisite:** Deploy the backend & MongoDB stack from [mern_ecom_backend](https://github.com/Priyanshu007804/mern_ecom_backend) and ensure an NGINX Ingress Controller is installed in your cluster.

```bash
# 1. Create namespace (if not already created)
kubectl apply -f namespace.yml

# 2. Deploy Frontend Deployment & ClusterIP Service
kubectl apply -f frontend.yml

# 3. Apply Ingress routing rules (/ -> frontend, /api -> backend)
kubectl apply -f ingress.yml

# 4. Verify pods and ingress
kubectl get pods,svc,ingress -n ecommerce-dev
```

Once ready, open **`http://localhost`** in your browser.
