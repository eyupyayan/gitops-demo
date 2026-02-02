Her er en kort og ryddig **README.md** du kan legge i rotmappen på prosjektet:

---

# Kubernetes + Argo CD GitOps Demo

Dette prosjektet er et læringsprosjekt for å forstå **Kubernetes** og **Argo CD (GitOps)** lokalt ved hjelp av:

* WSL2
* Docker Desktop
* Kubernetes (Docker Desktop cluster)
* Argo CD
* YAML-manifester (Deployment, Service, ConfigMap, Secret, Ingress)

## Mål

* Lære grunnleggende Kubernetes-ressurser
* Forstå hvordan pods, services og ingress henger sammen
* Bruke ConfigMap og Secret for konfigurasjon
* Lære GitOps-arbeidsflyt med Argo CD
* Se hvordan endringer i Git automatisk deployes til klyngen

---

## Forutsetninger

* Windows med **WSL2**
* **Docker Desktop** med Kubernetes aktivert
* `kubectl` installert
* Git-konto (GitHub/GitLab)

Sjekk at cluster virker:

```bash
kubectl get nodes
```

---

## Prosjektstruktur

```
gitops-demo/
 ├─ apps/
 │   └─ hello/
 │       └─ base/
 │           ├─ namespace.yaml
 │           ├─ configmap.yaml
 │           ├─ secret.yaml
 │           ├─ deployment.yaml
 │           ├─ service.yaml
 │           ├─ ingress.yaml
 │           └─ kustomization.yaml
 └─ clusters/
     └─ docker-desktop/
         └─ hello-app.yaml
```

---

## Lokal deploy (uten Argo CD)

```bash
kubectl apply -k apps/hello/base
kubectl get all -n hello
```

---

## Installer Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd port-forward svc/argocd-server 9090:443
```

Hent admin-passord:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

---

## GitOps-flyt

1. Endre YAML i repo
2. `git commit` og `git push`
3. Argo CD synkroniserer automatisk
4. Kubernetes oppdateres til ønsket state

---

## Nyttige kommandoer

```bash
kubectl get pods -n hello
kubectl logs -n hello deploy/hello
kubectl describe pod -n hello <pod>
```

---

## Hva du lærer

* Deployments og skalering
* Services og nettverk
* Ingress routing
* ConfigMap & Secret
* GitOps med Argo CD
* Feilsøking i Kubernetes

Dette prosjektet er ment som en praktisk sandkasse for å forstå hvordan moderne container-drift fungerer i praksis.
