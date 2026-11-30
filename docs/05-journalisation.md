# Journalisation des événements

## Configuration

Dans **Realm settings → User events settings** :
- `Save events` activé
- `Save admin events` activé

 `screenshots/21-events-config.png`

## Événements utilisateur observés

| Type d'événement | Description |
|---|---|
| `LOGIN` | Connexion réussie |
| `LOGIN_ERROR` | Tentative de connexion échouée (mot de passe incorrect) |
| `LOGOUT` | Déconnexion |
| `CODE_TO_TOKEN` | Échange réussi du code d'autorisation contre un token |

Chaque événement est horodaté et associé à l'adresse IP source et au client utilisé (`account-console`).

 `screenshots/22-23-events-log.png`

## Événements d'administration

Trace des actions de configuration (ex : modification de `events/config` lors de l'activation de la journalisation elle-même).

 `screenshots/24-admin-events.png`

## Lien avec ISO 27001 — A.8.15

Cette journalisation permet de répondre à l'exigence de traçabilité des accès et des actions d'administration, élément central d'un système de gestion des identités conforme aux bonnes pratiques ISO 27001:2022.

## Limite identifiée

Dans ce labo, la journalisation a été activée après la phase initiale de configuration (création des realms, groupes, rôles) : ces actions ne sont donc pas tracées rétroactivement. Dans un déploiement réel, l'activation des logs devrait précéder toute action de configuration, afin d'assurer une traçabilité complète dès la mise en service.
