
# Architecture du labo IAM

## Schéma général

```
┌──────────────────────────────────────────────────────┐
│              VM Ubuntu Server (192.168.56.10)          │
│                                                        │
│   ┌──────────────┐         ┌────────────────────┐    │
│   │   Keycloak    │ ──────► │    PostgreSQL       │    │
│   │  (port 8080)  │ ◄────── │    (port 5432)      │    │
│   └──────────────┘         └────────────────────┘    │
│          ▲                                            │
└──────────┼────────────────────────────────────────────┘
           │ HTTP (réseau host-only 192.168.56.0/24)
           │
   ┌───────┴────────┐
   │  Navigateur /   │
   │  curl (client)  │
   └─────────────────┘
```

## Composants déployés

| Composant | Image Docker | Rôle |
|---|---|---|
| Keycloak | `quay.io/keycloak/keycloak:26.0` | Serveur IAM : authentification, émission de tokens OAuth2/OIDC |
| PostgreSQL | `postgres:16` | Stockage des données Keycloak (utilisateurs, rôles, sessions) |

## Réseau

- VM Ubuntu Server reliée au réseau VirtualBox host-only (`192.168.56.0/24`), cohérent avec les autres VM du labo (Kali, Metasploitable2)
- Accès à la console Keycloak depuis le réseau interne : `http://192.168.56.10:8080`

## Déploiement

Fichier `docker-compose.yml` à la racine du dépôt. Lancement :

```bash
docker compose up -d
```

Vérification :

```bash
docker ps
docker logs keycloak --tail 30
```

## Remarque sur les ressources

Ce labo cohabite sur la même VM que le projet SOC (Wazuh, TheHive, Cortex, Elasticsearch, Cassandra). Pour éviter la saturation mémoire pendant les tests IAM, les conteneurs du SOC ont été arrêtés temporairement :

```bash
docker stop cortex elasticsearch thehive cassandra \
  single-node-wazuh.dashboard-1 single-node-wazuh.manager-1 single-node-wazuh.indexer-1
```

Ils sont relancés indépendamment avec `docker start <nom>` lorsque le projet SOC est repris.
