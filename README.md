# Photo Lab – Azure V1 → V2 → V3

EFREI – UE3.5 Cloud Infrastructure & DevOps – groupe b01 – Amine Tlili

Service photo : upload d'une image, vignette, métadonnées, puis (V3) analyse par IA générative.
Les données (Blob `photos` privé + Cosmos DB `photolab/photos`) restent les mêmes d'une version à l'autre ; seul le calcul change.

| Version | Calcul | Nouveauté |
|---|---|---|
| V1 | Azure Functions Flex Consumption (`func-photo-v1-b01-m3rg`) | upload, vignette, identité managée système |
| V2 | Azure Container Apps (`ca-photo-v2-b01`) | image Docker dans ACR, vignette noir et blanc, identité runtime `id-photo-runtime-b01` |
| V3 | Azure Container Apps (`ca-photo-v3-b01`) | analyse Azure OpenAI (`gpt-41-mini-vision`), CI/CD GitHub Actions + OIDC + ARM |

Région : Germany West Central (policy de l'abonnement Azure for Students).

## Contenu du dépôt

- `app/` – application V3 (FastAPI), tests `pytest` (`app/tests`)
- `v2/` – source du conteneur V2 (`Dockerfile.azure`, port 8000)
- `infra/azure-v3.json` – template ARM de la Container App V3
- `tools/deploy_azure.py`, `tools/smoke.py` – déploiement ARM et test de fumée
- `.github/workflows/azure.yml` – tests → (main uniquement) login OIDC → build/push ACR tag = SHA → ARM `photolab-v3` → smoke test
- `.github/workflows/build-v2.yml` – construction de l'image V2 (ACR Tasks est bloqué sur l'abonnement étudiant)

## Pipeline

- Pull request : seul le job `test` tourne ; `deploy` est sauté.
- Push sur `main` : `test` puis `deploy` (environnement GitHub `lab-azure`).
- Authentification Azure sans secret : identité `id-photo-ci-b01` + identifiant fédéré
  (sujet `repo:AmineTlili@93817600/photo-lab@1499304663:environment:lab-azure`, format avec identifiants immuables envoyé par GitHub).
- Le seul secret est `LAB_ACCESS_TOKEN` (secret d'environnement), jamais dans le code.

## Lancer les tests

```bash
cd app && pip install -r requirements-dev.txt && python -m pytest -q
```
