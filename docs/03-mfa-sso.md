# Authentification multifacteur (MFA) et SSO

## MFA / TOTP sur le compte à privilèges

Le compte `alice.admin` (groupe Admins, rôle admin-access) a été configuré pour exiger une authentification à deux facteurs (TOTP), conformément à la bonne pratique de renforcer la sécurité des comptes à privilèges élevés (ISO 27001 — A.8.5).

### Configuration

1. Utilisateur `alice.admin` → **Required user actions** → ajout de **Configure OTP**
2. Connexion suivante : Keycloak force la configuration d'une application d'authentification (Google Authenticator) via QR code

 `screenshots/13-alice-required-action-otp.png`, `14-mfa-qrcode.png`

### Test de validation

Après configuration initiale, une reconnexion avec `alice.admin` déclenche systématiquement la demande du code OTP à 6 chiffres, avant d'accorder l'accès.

 capture de la reconnexion demandant le code OTP

## SSO (Single Sign-On)

La console self-service Keycloak (`http://192.168.56.10:8080/realms/mini-iam-pfe/account/`) illustre le principe de SSO : une fois authentifié sur le realm, l'utilisateur accède à l'ensemble de ses informations de compte (profil, sécurité du compte, applications liées) sans ré-authentification, et tout client OIDC enregistré sur ce même realm bénéficierait du même principe de session partagée.

## Limite identifiée

Le MFA a été configuré manuellement par utilisateur (Required user action). Pour une mise en production, une politique d'authentification conditionnelle (Conditional OTP, appliquée automatiquement à tous les membres du groupe Admins) serait recommandée — axe d'amélioration documenté.
