# Correspondance avec ISO 27001:2022

| Contrôle ISO | Intitulé | Application dans le projet |
|---|---|---|
| A.5.15 | Contrôle d'accès | RBAC implémenté via les groupes (Admins, Utilisateurs, Auditeurs) et rôles (admin-access, user-access, audit-readonly) assignés dans Keycloak |
| A.5.16 | Gestion des identités | Création et gestion centralisée des identités (alice.admin, bob.user, claire.audit) dans un realm dédié |
| A.5.17 | Informations d'authentification | Mots de passe gérés via Keycloak Credentials ; politique de mot de passe configurable (non activée dans ce labo, à mentionner comme axe d'amélioration) |
| A.5.18 | Droits d'accès | Attribution des droits par groupe/rôle, vérifiable dans le payload du token JWT (`realm_access.roles`) |
| A.8.5 | Authentification sécurisée | MFA/TOTP activé pour le compte `alice.admin` (compte à privilèges) ; token à durée de vie limitée (300s) |
| A.8.15 | Journalisation | Activation de `User events` et `Admin events` dans Keycloak ; traçabilité des connexions réussies/échouées et des actions d'administration |

## Limites identifiées

- Le mode `start-dev` de Keycloak ne chiffre pas les échanges (HTTP, pas HTTPS) — en production, TLS serait obligatoire (renforce A.8.5)
- Les logs ne sont pas exportés vers un SIEM externe dans ce labo (amélioration possible : intégration avec le projet SOC Wazuh)
- Aucune politique de complexité de mot de passe n'a été configurée (axe d'amélioration pour A.5.17)
