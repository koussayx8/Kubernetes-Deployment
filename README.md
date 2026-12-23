# Outdoors on Kubernetes

<p><picture>
  <source media="(max-width: 700px)" srcset="images/openstack-phone.webp">
  <img src="images/openstack.webp" width="100%" alt="OpenStack: a private cloud that builds its own Kubernetes clusters. A drawing of a server rack with clusters above it.">
</picture></p>

*The private cloud that this application ran on.*

Kubernetes manifests for Outdoors, a microservices application for outdoor activities. They run an Angular
frontend, seven Spring Boot services, a Eureka service registry and a MySQL database.

This is one part of a seven-person academic project at ESPRIT (November 2024 to May 2025), in which the team
built a private OpenStack cloud and ran Kubernetes on it. This repository holds only the application's
manifests. The OpenStack, Ansible and Heat work is not published.

## Architecture

```mermaid
flowchart LR
  user([User]) --> front["Angular frontend<br/>LoadBalancer, port 80"]

  subgraph ns["Namespace outdoors-app"]
    front
    cfg["ConfigMaps and Secret"]
    svc["Seven Spring Boot services<br/>forum 9090, event 9091, camping 9092,<br/>marketplace 9093, formation 9094,<br/>transport 9095, user 9096"]
    eureka["Eureka registry<br/>port 8761"]
    db[("MySQL, port 3306<br/>5 Gi volume")]
  end

  cfg -. "settings" .-> svc
  svc -- "register and discover" --> eureka
  svc --> db
```

## What is in the repository

| Path | Content |
| --- | --- |
| [`namespace.yaml`](namespace.yaml) | The `outdoors-app` namespace |
| [`configmaps-secrets/`](configmaps-secrets) | Shared settings for the services, database name and credentials |
| [`database/`](database) | MySQL 8.0 with a persistent volume, a claim and a liveness probe |
| [`discovery/`](discovery) | The Eureka registry, through which the services find each other |
| [`backend/`](backend) | One Deployment and one Service for each of the seven services |
| [`frontend/`](frontend) | The Angular frontend, exposed with a LoadBalancer Service |

## Deploy it

You need a Kubernetes cluster, `kubectl`, and a way to serve LoadBalancer Services. The images are
referenced on Docker Hub. The order matters: configuration and the database come before the services.

```bash
git clone https://github.com/koussayx8/Kubernetes-Deployment.git
cd Kubernetes-Deployment

kubectl apply -f namespace.yaml
kubectl apply -f configmaps-secrets/
kubectl apply -f database/
kubectl apply -f discovery/
kubectl apply -R -f backend/
kubectl apply -f frontend/

kubectl get pods,svc -n outdoors-app
```

If your cluster has no load balancer, open the frontend with a port-forward:

```bash
kubectl port-forward -n outdoors-app svc/frontend 8080:80
```

Remove everything with `kubectl delete namespace outdoors-app` and `kubectl delete pv mysql-pv`.

## Limits

This was a course project, kept as it was delivered. For real use I would change these points:

- The database password in `mysql-secret.yaml` is a test value, only base64-encoded. Real credentials belong
  outside Git.
- The database volume is a `hostPath`, which ties the data to one node. On a cluster with a default storage
  class, the claim gets a new volume from that class instead.
- Images use the `latest` tag, so a deployment cannot be reproduced exactly.
- Each workload runs one replica, with no resource requests or limits. Only MySQL, Eureka and the user
  service have a liveness probe, and nothing has a readiness probe.

## Credits

I wrote the first version of the manifests. [Louaysaad30](https://github.com/Louaysaad30) then improved the
database and frontend parts. The application itself is the work of the whole team.

---

[Koussay Belhouchet](https://github.com/koussayx8) · [koussaybelhouchet.engineer](https://koussaybelhouchet.engineer)
