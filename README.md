# Mini-IAM PFE — Déploiement d'une solution IAM avec Keycloak

## Contexte

Ce projet s'inscrit dans le cadre d'un travail de fin d'études en Master Audit et Sécurité Informatique. Il démontre la conception et le déploiement d'une solution de gestion des identités et des accès (IAM) basée sur **Keycloak**, avec authentification centralisée, contrôle d'accès basé sur les rôles (RBAC), authentification multifacteur (MFA), et protocoles OAuth 2.0 / OpenID Connect. Les contrôles mis en œuvre sont mappés aux bonnes pratiques de la norme **ISO 27001:2022**.

> Ce laboratoire démontre l'application technique de contrôles ISO 27001. Il ne constitue pas une certification.

## Architecture

| Composant | Rôle |
|---|---|
| VirtualBox | Hyperviseur |
| Ubuntu Server 24.10 | Hôte des conteneurs |
| Docker / Docker Compose | Orchestration des services |
| Keycloak 26.0 | Serveur IAM central |
| PostgreSQL 16 | Base de données de Keycloak |
| Réseau host-only (192.168.56.0/24) | Isolation du labo |

```
┌─────────────────────────────────────────┐
│         VM Ubuntu Server (192.168.56.10)  │
│  ┌─────────────┐      ┌────────────────┐ │
│  │  Keycloak   │◄────►│  PostgreSQL    │ │
│  │  (port 8080)│      │  (port 5432)   │ │
│  └─────────────┘      └────────────────┘ │
└─────────────────────────────────────────┘
```

## Objectifs

1. Déployer un serveur IAM centralisé (Keycloak + PostgreSQL)
2. Créer un domaine de sécurité (realm) dédié
3. Gérer utilisateurs, groupes et rôles (RBAC)
4. Mettre en place l'authentification multifacteur (MFA/TOTP)
5. Implémenter et tester les flux OAuth 2.0 / OpenID Connect
6. Vérifier le contrôle d'accès (autorisé vs refusé)
7. Configurer la journalisation des événements
8. Documenter la correspondance avec ISO 27001:2022

## Structure du dépôt

```
├── docker-compose.yml           Déploiement Keycloak + PostgreSQL
├── docs/
│   ├── 01-architecture.md
│   ├── 02-configuration-realm.md
│   ├── 03-mfa-sso.md
│   ├── 04-oauth2-oidc.md
│   ├── 05-journalisation.md
│   └── 06-mapping-iso27001.md
└── screenshots/                 Captures d'écran numérotées
```

## Résumé des résultats

| Fonctionnalité | Statut | Preuve |
|---|---|---|
| Realm, groupes, rôles, utilisateurs | ✅ | `docs/02-configuration-realm.md` |
| RBAC (rôles portés par le token JWT) | ✅ | `docs/04-oauth2-oidc.md` |
| MFA / TOTP | ✅ | `docs/03-mfa-sso.md` |
| Flux OAuth2 Authorization Code | ✅ | `docs/04-oauth2-oidc.md` |
| Test d'accès autorisé / refusé | ✅ | `docs/04-oauth2-oidc.md` |
| Journalisation des événements | ✅ | `docs/05-journalisation.md` |
| Mapping ISO 27001:2022 | ✅ | `docs/06-mapping-iso27001.md` |

## Reproduire ce labo

```bash
git clone <url-du-repo>
cd mini-iam-pfe
docker compose up -d
```

Accès à la console d'administration : `http://<IP-de-la-VM>:8080`

## Auteure

Molka Souissi — Master Audit et Sécurité Informatique
