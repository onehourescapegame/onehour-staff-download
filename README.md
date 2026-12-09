# One Hour Staff — APK Android

[Télécharger l’APK v0.18 — Welcome production](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.18-preview-20261209/OneHour-Staff-v0.18-welcome-prod-debug.apk)

Installer par-dessus Staff sans désinstaller, sur Android 8 ou supérieur. Même application et même signature debug ; données et brouillons conservés. Design sombre v0.17 conservé.

1. Ouvrir Profil depuis l’icône en haut à droite.
2. Se connecter avec son compte backoffice habituel.
3. Revenir dans Welcome : connexion au backoffice de production, sans dépendance au Mac ni au même Wi-Fi.

La connexion est mémorisée avec un token chiffré sur l’appareil ; le mot de passe n’est pas enregistré. Une reconnexion reste nécessaire si le serveur invalide le compte ou le token. Les emails saisis dans Welcome concernent les vraies réservations.

La Caisse reste une simulation locale. Envois photo et Slack et modifications Maintenance conservent leurs protections de préversion. Aucun serveur modifié pendant cette publication.

62 tests Android réussis ; service Welcome actif vérifié en HTTPS. Connexion avec le compte réel à valider sur téléphone. Aucun identifiant ni token intégré dans l’APK. Validation TLS normale.

Version Android 1.18-staff-preview (code 19). Gradle 6.7.1, AGP 4.2.2, SDK 30 et Build Tools 30.0.2 conservés.

SHA-256 : `f567f33c1f1e3e4daa30592b37559f8843e54cb6cf46d39e152ac470a95bb01b`.
