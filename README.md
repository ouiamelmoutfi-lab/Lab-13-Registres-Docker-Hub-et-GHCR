# Lab 13 — Maîtriser les Registres Docker : Docker Hub et GHCR

Réalisation complète et réelle du Lab 13 avec **Docker Desktop (`29.9.2`)** et **GitHub Container Registry (GHCR)** via GitHub Actions. L'image `ghcr.io/ouiamelmoutfi-lab/lab-13-registres-docker-hub-et-ghcr:1.0` (et `latest`, digest `sha256:f2003d870367b3d869e16bcbed87d909230278c4b7fe04436d4c2bbb253c62fc`, package public) a été construite et publiée automatiquement par GitHub Actions, puis **réellement téléchargée (`docker pull`) et exécutée en local** pour validation.

> **Remarque importante (Docker Hub) :** La connexion et la publication vers **Docker Hub** (`docker login` / `docker push`) nécessitent votre propre compte/token Docker Hub. Aucun push Docker Hub n'a été simulé ; les commandes de tagging local sont illustrées et les commandes `docker login` / `docker push` sont fournies ci-dessous. La publication **GHCR**, elle, est **100 % réelle et vérifiée**.

## Préparation et code source

**Figure 01 — Prérequis et structure du projet.** Docker `29.9.2` et les fichiers du Lab.

![Prérequis Lab 13](captures/01-prerequis.png)

**Figure 02 — Application Flask (`app.py`), `requirements.txt` (`flask==3.0.3`) et `Dockerfile`.**

![Application et Dockerfile](captures/02-application.png)

**Figure 03 — Workflow GitHub Actions GHCR (`.github/workflows/publier.yml`).** Normalise le nom du dépôt en minuscules avant de publier les tags `1.0` et `latest` sur `ghcr.io` avec `GITHUB_TOKEN`.

![Workflow GHCR](captures/03-workflow-ghcr.png)

## Téléchargement réel depuis GHCR, tags multiples et exécution

**Figure 04 — `docker pull` réel depuis GHCR.** Digest : `sha256:f2003d870367b3d869e16bcbed87d909230278c4b7fe04436d4c2bbb253c62fc`.

![Pull réel GHCR](captures/04-pull-ghcr.png)

**Figure 05 — Gestion des tags multiples (Docker Hub et GHCR).** Les alias pointent vers la même image (même Image ID).

![Tags multiples](captures/05-tags-multiples.png)

**Figure 06 — Exécution du conteneur depuis l'image GHCR (`-p 5000:5000`).** Réponse HTTP 200 vérifiée : `Mon App DevOps - Registres Docker (Docker Hub & GHCR)`.

![Exécution GHCR](captures/06-run-ghcr.png)

**Figure 07 — Vérification sécurité avec `docker history`.** Aucun mot de passe, clé API ou token n'est présent dans les couches de l'image.

![Sécurité docker history](captures/07-securite-history.png)

**Figure 08 — Suppression des tags alias locaux (`docker rmi`).** L'image `ghcr.io/...:1.0` reste intacte.

![Suppression tags](captures/08-suppression-tags.png)

**Figure 09 — Logs du conteneur (`docker logs lab13-ghcr`).**

![Logs conteneur](captures/09-logs-ghcr.png)

## Commandes Docker Hub (à exécuter avec votre compte)

```bash
docker build -t mon-app:dev .
docker login
docker tag mon-app:dev <votre-user>/mon-app-devops:1.0
docker tag mon-app:dev <votre-user>/mon-app-devops:latest
docker push <votre-user>/mon-app-devops:1.0
docker push <votre-user>/mon-app-devops:latest
docker rmi <votre-user>/mon-app-devops:1.0
docker pull <votre-user>/mon-app-devops:1.0
```

## Captures GitHub et GHCR réelles

**Figure 10 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 13](captures/10-github-repo.png)

**Figure 11 — Workflow GitHub Actions réussi (`publish-ghcr`, vert en `36s`).**

![Actions GHCR Lab 13](captures/11-github-actions-ghcr.png)

> **Package GHCR public vérifié :** `https://github.com/ouiamelmoutfi-lab/Lab-13-Registres-Docker-Hub-et-GHCR/pkgs/container/lab-13-registres-docker-hub-et-ghcr` (tags `1.0` et `latest`).
