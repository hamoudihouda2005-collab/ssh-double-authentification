# Authentification SSH à double facteur (TOTP et PAM)

Projet réalisé en L3 Informatique (Systèmes et Réseaux), Université d'Évry Paris-Saclay, 2026-2027.

## Objectif
Configurer plusieurs méthodes d'authentification SSH avec PAM et Google Authenticator, puis comparer leur résistance à des scénarios d'attaque.

## Maquette
Deux machines Debian sur le même réseau virtuel : `station1` (client) et `station2` (serveur SSH).

## Configuration du serveur
Après avoir généré la clé avec la commande `google-authenticator`, deux fichiers sont modifiés : `/etc/ssh/sshd_config` et `/etc/pam.d/sshd`.

Réglages communs dans `sshd_config` :

```
UsePAM yes
KbdInteractiveAuthentication yes
```

| Méthode | Réglage dans `/etc/pam.d/sshd` |
|---|---|
| Mot de passe seul | configuration par défaut |
| Mot de passe et TOTP | `auth required pam_google_authenticator.so` |
| TOTP seul | même ligne, `@include common-auth` en commentaire, et `PasswordAuthentication no` dans `sshd_config` |
| Mot de passe ou TOTP | `auth sufficient pam_google_authenticator.so` |

Après chaque modification : `systemctl restart ssh`.

## Comparaison

| Méthode | Mot de passe fuité | Téléphone volé | Clé TOTP compromise |
|---|---|---|---|
| Mot de passe seul | vulnérable | protégé (1) | protégé |
| Mot de passe et TOTP | protégé | protégé (1) | protégé |
| TOTP seul | protégé | vulnérable | vulnérable |
| Mot de passe ou TOTP | vulnérable | vulnérable | vulnérable |

(1) Sauf si le mot de passe est aussi accessible sur le téléphone.

## Conclusion
La méthode « mot de passe et TOTP » est la plus résistante des quatre : un seul élément compromis ne suffit pas.

## Ce que j'ai appris
- Configurer l'authentification SSH avec `sshd_config` et PAM.
- Comprendre le principe du TOTP : un code temporaire calculé à partir d'une clé secrète partagée et de l'heure.
- Comprendre que le fichier `.google_authenticator` contient la clé secrète et des codes de secours, et doit être protégé.
- Différencier les mots-clés `required`, `requisite` et `sufficient`, et comprendre l'importance de l'ordre des lignes.
- Comparer des méthodes d'authentification face à trois scénarios d'attaque.
- Utiliser un gestionnaire de mots de passe (Proton Pass) et comprendre comment l'absence de remplissage automatique peut signaler un hameçonnage.
