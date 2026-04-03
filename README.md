# 🎟️ Microservices Ticketing & Payments Platform

A **production-grade, event-driven microservices application** for buying and selling tickets online — built with **Node.js**, **TypeScript**, **React (Next.js)**, **Docker**, and **Kubernetes**.

Each service is independently deployable, communicates asynchronously via **NATS Streaming**, and is orchestrated on a **Kubernetes cluster** with automated CI/CD using **GitHub Actions** and **Skaffold**.

---

## 🏗️ Architecture Overview

This application follows the **Database-per-Service** pattern — each microservice owns its own database, ensuring loose coupling and independent scalability.
```
Client (Next.js)
      │
      ▼
ingress-nginx (API Gateway / Load Balancer)
      │
      ├──▶ Auth Service        (MongoDB)
      ├──▶ Tickets Service     (MongoDB)
      ├──▶ Orders Service      (MongoDB)
      ├──▶ Payments Service    (MongoDB)
      └──▶ Expiration Service  (Redis + Bull.js)
                │
                ▼
        NATS Streaming Server
        (Async Event Bus)
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (React SSR) |
| Backend | Node.js, Express.js, TypeScript |
| Message Broker | NATS Streaming Server |
| Databases | MongoDB (per service), Redis |
| Authentication | JWT stored in Cookies (SSR-compatible) |
| Payments | Stripe API |
| Containerization | Docker |
| Orchestration | Kubernetes (K8s), ingress-nginx |
| Dev Workflow | Skaffold (hot-reload in K8s) |
| CI/CD | GitHub Actions |

---

## 📦 Services Breakdown

| Service | Port | Responsibility |
|---|---|---|
| **auth** | 3000 | Signup, Signin, Signout, JWT issuance |
| **tickets** | 3000 | Create, update, retrieve tickets |
| **orders** | 3000 | Reserve tickets, manage order lifecycle |
| **payments** | 3000 | Stripe payment processing, charge creation |
| **expiration** | — | Order timeout via Bull.js job queue + Redis |
| **client** | 3000 | Next.js SSR frontend |

---

## 🔑 Key Engineering Decisions

### ✅ JWT in Cookies (not Authorization Header)
Since the frontend uses **Server-Side Rendering (Next.js)**, the JWT is stored and transmitted via **HTTP-only cookies** — making it accessible during server-side rendering before JavaScript loads in the browser.

### ✅ Optimistic Concurrency Control (OCC)
Uses the `mongoose-update-if-current` npm module to attach a **version number** to every MongoDB document. If two services try to update the same document simultaneously, the one with the stale version is rejected — preventing race conditions across distributed services.

### ✅ Shared NPM Library
All reusable code (middlewares, error classes, TypeScript interfaces, event types) is extracted into a **published NPM package**:
- Package: `@wwticketing/common`
- This enforces **consistent API contracts** across all services and eliminates code duplication.

### ✅ Short-lived JWT + Refresh Strategy
JWTs expire in **15 minutes** to allow user revocation — a core requirement in distributed systems where there is no central session store.

---

## 🚀 Running Locally

### Prerequisites
Make sure the following are installed:
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Kubernetes enabled
- [Skaffold](https://skaffold.dev/docs/install/) — `brew install skaffold`
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

---

### Step 1 — Configure Local Hostname

Add the following line to your hosts file so `ticketing.dev` resolves to localhost:

**macOS / Linux** — edit `/etc/hosts`:
```bash
sudo nano /etc/hosts
# Add this line:
127.0.0.1 ticketing.dev
```

**Windows** — edit `C:\Windows\System32\Drivers\etc\hosts`:
```
127.0.0.1 ticketing.dev
```

> If Chrome shows an HTTPS warning, type **`thisisunsafe`** directly on the page.

---

### Step 2 — Install ingress-nginx Controller
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

---

### Step 3 — Create Kubernetes Secrets
```bash
# JWT secret
kubectl create secret generic jwt-secret --from-literal=JWT_KEY=your_jwt_secret_here

# Stripe secret (get from https://dashboard.stripe.com/test/apikeys)
kubectl create secret generic stripe-secret --from-literal=STRIPE_KEY=your_stripe_test_key_here
```

---

### Step 4 — Start the Application
```bash
git clone https://github.com/YOUR_USERNAME/ticketing-microservices-platform.git
cd ticketing-microservices-platform
skaffold dev
```

Open your browser at: **https://ticketing.dev**

---

## 🔌 API Reference

### Auth Service `/api/users`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/currentUser` | Get currently logged-in user |
| POST | `/signup` | Register new user |
| POST | `/signin` | Login and receive JWT cookie |
| POST | `/signout` | Clear JWT cookie |

### Tickets Service `/api/tickets`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | List all tickets |
| GET | `/:id` | Get ticket by ID |
| POST | `/` | Create new ticket |
| PUT | `/:id` | Update ticket |

### Orders Service `/api/orders`
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | List current user's orders |
| GET | `/:id` | Get specific order |
| POST | `/` | Create order (reserve ticket) |
| DELETE | `/:id` | Cancel order |

### Payments Service `/api/payments`
| Method | Endpoint | Description |
|---|---|---|
| POST | `/` | Create Stripe charge for order |

---

## ⚙️ CI/CD Pipeline

- **GitHub Actions** handles automated build and deployment on every push
- **Skaffold** manages local development with hot-reload inside the Kubernetes cluster — no manual `docker build` or `kubectl apply` needed during development

---

## 📁 Project Structure
```
ticketing/
├── auth/                  # Auth microservice
├── tickets/               # Tickets microservice
├── orders/                # Orders microservice
├── payments/              # Payments microservice
├── expiration/            # Expiration microservice (Bull + Redis)
├── client/                # Next.js frontend
├── common/                # Shared NPM library source
├── infra/
│   └── k8s/               # Kubernetes deployment & service configs
├── .github/
│   └── workflows/         # GitHub Actions CI/CD pipelines
└── skaffold.yaml          # Skaffold dev config
```

---

## 📌 Lessons Learned / What I Built Here

- Designed a **distributed system** where services are fully decoupled and communicate only via **async events**
- Solved **data consistency** problems in microservices using **Optimistic Concurrency Control**
- Understood why **JWT in cookies** is necessary for SSR apps (vs localStorage or Authorization header)
- Built and published a **shared NPM library** to enforce contracts between services
- Configured a **multi-service Kubernetes cluster** from scratch with ingress routing

---

## 📄 License
MIT