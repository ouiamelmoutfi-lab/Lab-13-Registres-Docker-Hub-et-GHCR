# Lab 13 — Maîtriser les Registres Docker : Docker Hub et GHCR

Application Python Flask conteneurisée et workflow GitHub Actions publiant automatiquement l'image sur **GitHub Container Registry (GHCR)** avec les tags `1.0` et `latest`.

## Commandes Docker Hub (locales)

```bash
docker build -t mon-app:dev .
docker login
docker tag mon-app:dev <votre-user>/mon-app-devops:1.0
docker push <votre-user>/mon-app-devops:1.0
docker pull <votre-user>/mon-app-devops:1.0
```

## Commandes GHCR

```bash
docker login ghcr.io
docker tag mon-app:dev ghcr.io/ouiamelmoutfi-lab/lab-13-registres-docker-hub-et-ghcr:1.0
docker push ghcr.io/ouiamelmoutfi-lab/lab-13-registres-docker-hub-et-ghcr:1.0
```

## Captures

**Figure 01 — Vérification syntaxique de `app.py` et du workflow GitHub Actions.**

![Vérification locale](captures/01-verification-locale.png)

> **Remarque :** La publication sur **Docker Hub** nécessite votre propre compte/token Docker Hub (`docker login`). La publication sur **GHCR** est automatisée via GitHub Actions (`GITHUB_TOKEN` intégré).

## Captures GitHub réelles

**Figure 02 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 13](captures/02-github-repo.png)

**Figure 03 — Workflow GitHub Actions GHCR réussi (publish-ghcr, vert en 36s).**

![Actions GHCR Lab 13](captures/03-github-actions-ghcr.png)
