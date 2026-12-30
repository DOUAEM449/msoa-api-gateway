# MSOA E-commerce — API Gateway et dépôt de l'équipe

Projet MSOA, Master Big Data & Data Science.

Ce dépôt contient :

1. **l'API Gateway** ([`api-gateway/`](api-gateway/)) : le point d'entrée unique, sur le port 8080 ;
2. **les fichiers communs de l'équipe** : configuration, déploiement, scripts et livrables de tous les labs.

Il ne contient le code d'aucun autre microservice : chacun a son dépôt et son image.

**Image du Gateway** : [douaemoussaoui1/api-gateway](https://hub.docker.com/r/douaemoussaoui1/api-gateway)

## Équipe et microservices

| Microservice | Port | Responsable | Image Docker Hub |
|---|---|---|---|
| API Gateway | 8080 | Douae Moussaoui (leader) | `douaemoussaoui1/api-gateway` |
| Auth | 8081 | Youssef El Alem | `youssefelalem/auth-service` |
| Catalog | 8082 | Salma El Ouarrate | `salmaelouarrate/catalog-service` |
| Inventory | 8083 | Amal El Guerdani | `amalguerdani/inventory-service` |
| [Orders](https://github.com/DOUAEM449/msoa-orders-service) | 8084 | Douae Moussaoui | `douaemoussaoui1/orders-service` |
| Payments | 8085 | Taha Kachmar | `tahakachmar/payments-service` |
| Shipping | 8086 | Imane Ibnchakroune | `imaneibnchakroune9/shipping-service` |
| [Analytics](https://github.com/DOUAEM449/msoa-analytics-service) | 8087 | Douae Moussaoui | `douaemoussaoui1/analytics-service` |
| Dashboard (CQRS) | 8088 | Amal El Guerdani | `amalguerdani/dashboard-service` |

L'historique complet du travail commun et le frontend sont dans [MSOA-E-com-Microservices](https://github.com/DOUAEM449/MSOA-E-com-Microservices).

## Lancer toute l'application

Il faut Docker et Git Bash.

```bash
bash scripts/make_secrets.sh          # une fois : clés JWT et autorité de certification
bash scripts/make_service_certs.sh    # une fois : un certificat mTLS par service
cp .env.example .env
docker compose up -d
```

Entrée : <http://localhost:8080> · vérification : <http://localhost:8080/registry/services>

Pour utiliser le code local du Gateway : `docker build -t douaemoussaoui1/api-gateway:3.0 api-gateway`.

## Rôle du Gateway

- route chaque adresse vers son service, avec l'adresse lue dans le registre de services ;
- transmet la requête et le JWT sans les modifier : **chaque service vérifie lui-même le token** ;
- répond 503, 502 ou 504 si un service est inconnu, arrêté ou trop lent ;
- envoie à Analytics une trace de chaque visite ;
- protège l'enregistrement des services avec `X-Registry-Token`.

Détails : [api-gateway/README.md](api-gateway/README.md).

## Où trouver les livrables

| Lab | Contenu | Fichiers |
|---|---|---|
| 1 à 3 | Contrats REST et gRPC | [docs/API_CONTRACTS.md](docs/API_CONTRACTS.md) |
| 4 | Kafka et RabbitMQ | [docs/LAB4_CONTRACTS.md](docs/LAB4_CONTRACTS.md), [docs/lab4-evidence/](docs/lab4-evidence/) |
| 5 | API Gateway | [api-gateway/](api-gateway/), [réponses](docs/lab5-answers.md) |
| 6 | Docker Compose | [compose.yaml](compose.yaml), [réponses](docs/lab6-answers.md) |
| 7 | Kubernetes | [k8s/](k8s/), [api-gateway/k8s/](api-gateway/k8s/), [docs/](docs/) (`lab7-*`) |
| 8 | PostgreSQL, Saga, CQRS | [docs/](docs/) (`lab8-*`) |
| 9 | Autoscaling, JWT, mTLS, OAuth 2.0 | [réponses Orders, Gateway, Analytics](docs/lab9-orders-gateway-analytics.md), [réponses Inventory](docs/lab9-inventory.md), [deploy/](deploy/), [scripts/](scripts/) |

Les documents communs citent parfois des chemins `services/<nom>/...` : ce sont ceux du dépôt [MSOA-E-com-Microservices](https://github.com/DOUAEM449/MSOA-E-com-Microservices).

## Tests du Gateway

```bash
cd api-gateway
pip install -r requirements.txt
pytest
```

## Limites connues

- Le registre de services est gardé en mémoire : après un redémarrage du Gateway, il faut relancer `docker compose up -d`.
- Catalog v1 et Shipping 1.0 utilisent encore SQLite.
