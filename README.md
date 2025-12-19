# Kubernetes Voting App 🚀

This project is a **simple Kubernetes-based Voting Application** deployed locally on Ubuntu using `kubectl`.

It demonstrates:
- Pods
- Services
- Containerized microservices
- Communication between services inside Kubernetes

---

## 🧱 Architecture

The application consists of the following components:

- **Vote App**: Frontend web app for voting
- **Redis**: Temporary storage for votes
- **Worker**: Processes votes from Redis and stores results
- **PostgreSQL**: Database for persistent storage
- **Result App**: Displays voting results

---

## 📁 Project Structure

```bash
voting/
│
├── vote-pod.yaml
├── redis-pod.yaml
├── work-pod.yaml
├── db-pod.yaml
│
├── servic-vote-app.yaml
├── service-redis-app.yaml
├── servic-db-app.yaml
├── service-result-app.yaml
│
└── README.md
