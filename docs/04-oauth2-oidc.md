# Flux OAuth 2.0 / OpenID Connect

## Flux testé : Authorization Code

### 1. Requête d'autorisation

```
http://192.168.56.10:8080/realms/mini-iam-pfe/protocol/openid-connect/auth?client_id=mini-iam-app&response_type=code&scope=openid&redirect_uri=http://localhost:3000/callback
```

Après authentification de `bob.user`, Keycloak redirige vers le `redirect_uri` avec un code d'autorisation :

```
http://localhost:3000/callback?session_state=...&iss=...&code=0bfb0e49-9ab8-4978-8e98-832138d0cb1b...
```

 `screenshots/16-oauth-authcode.png`

### 2. Échange du code contre un token

```bash
curl -X POST http://192.168.56.10:8080/realms/mini-iam-pfe/protocol/openid-connect/token \
  -d "grant_type=authorization_code" \
  -d "client_id=mini-iam-app" \
  -d "client_secret=<secret>" \
  -d "code=<code>" \
  -d "redirect_uri=http://localhost:3000/callback"
```

Réponse obtenue : `access_token`, `refresh_token`, `id_token` (JWT), `expires_in: 300`.

### 3. Décodage du token (preuve RBAC)

```bash
echo "<access_token>" | cut -d. -f2 | base64 -d
```

Extrait du payload décodé :

```json
{
  "preferred_username": "bob.user",
  "realm_access": {
    "roles": ["default-roles-mini-iam-pfe", "offline_access", "uma_authorization", "user-access"]
  },
  "email": "bob.user@mini-iam-pfe.local",
  "exp": 1795988814,
  "iat": 1795988514
}
```

➡️ Le rôle `user-access`, hérité du groupe `Utilisateurs`, est bien propagé dans le token JWT — preuve que le RBAC fonctionne de bout en bout.

 `screenshots/18-jwt-decoded.png`

## Test d'accès autorisé / refusé

### Accès autorisé (avec token valide)

```bash
curl -s http://192.168.56.10:8080/realms/mini-iam-pfe/protocol/openid-connect/userinfo \
  -H "Authorization: Bearer <access_token>"
```

Réponse : `200 OK` avec les informations du profil utilisateur.

### Accès refusé (sans token)

```bash
curl -s -i http://192.168.56.10:8080/realms/mini-iam-pfe/protocol/openid-connect/userinfo
```

Réponse : `401 Unauthorized`, en-tête `WWW-Authenticate: Bearer realm="mini-iam-pfe"`.

 `screenshots/19-20-access-tests.png`

## Remarque

Le code d'autorisation OAuth2 est à usage unique et expire en moins d'une minute — tentative avec un code déjà utilisé ou expiré : réponse `{"error":"invalid_grant","error_description":"Code not valid"}`, confirmant le comportement sécurisé attendu par la spécification OAuth2.
