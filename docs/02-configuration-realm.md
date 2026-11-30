# Configuration du Realm, des groupes, rôles et utilisateurs

## 1. Création du Realm

Un realm dédié `mini-iam-pfe` a été créé, séparé du realm `master` (réservé à l'administration de Keycloak lui-même).

`screenshots/01-realm-formulaire.png`, `02-realm-cree.png`

## 2. Groupes

| Groupe | Objectif |
|---|---|
| `Admins` | Comptes à privilèges élevés |
| `Utilisateurs` | Comptes standards |
| `Auditeurs` | Comptes en lecture seule (audit) |

 `screenshots/03-groupes-liste.png`

## 3. Rôles (Realm roles)

| Rôle | Description |
|---|---|
| `admin-access` | Accès administrateur |
| `user-access` | Accès utilisateur standard |
| `audit-readonly` | Accès en lecture seule pour audit |

 `screenshots/04-roles-liste.png`

## 4. Utilisateurs de test

| Utilisateur | Groupe | Rôle hérité |
|---|---|---|
| `alice.admin` | Admins | admin-access |
| `bob.user` | Utilisateurs | user-access |
| `claire.audit` | Auditeurs | audit-readonly |

 `screenshots/05-utilisateurs-liste.png`, `06-user-alice-groupe.png`, `07-user-bob-groupe.png`, `08-user-claire-groupe.png`

## 5. RBAC — Mapping rôle ↔ groupe

Chaque groupe porte son rôle correspondant via **Role mapping** :

- Groupe `Admins` → rôle `admin-access`
- Groupe `Utilisateurs` → rôle `user-access`
- Groupe `Auditeurs` → rôle `audit-readonly`

 `screenshots/09-rbac-admins.png`

## 6. Client OIDC

Un client `mini-iam-app` a été créé pour représenter l'application consommant l'IAM :

- Type : OpenID Connect
- Authentification client : activée (confidential client)
- Standard flow (Authorization Code) : activé
- Valid redirect URIs : `http://localhost:3000/*`

 `screenshots/11-client-cree.png`, `12-client-credentials.png`
