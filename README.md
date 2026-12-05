# One Hour Staff — préversion Android

[Télécharger l’APK v0.10 Welcome local](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.10-preview-20261206/OneHour-Staff-v0.10-welcome-local-debug.apk)

Installer par-dessus Staff sans désinstaller, sur Android 8 ou supérieur. Même signature debug que v0.9.

## Welcome connecté au backoffice local

Dans Profil et paramètres, utiliser explicitement le backoffice local puis connecter le compte GM de recette fourni en privé. Téléphone et Mac sur le même Wi-Fi, serveurs locaux actifs. Aucun compte ni mot de passe n’est embarqué dans l’APK.

Welcome reprend aujourd’hui/demain, local, salle, créneaux, équipes, paiements/options, langue/commentaires et emails participants. Le proxy de recette lit les disponibilités du calendrier local déjà utilisé par Welcome. Promotions et présentation écran mural du site ne sont pas encore reproduites à l’identique. Sans réponse du calendrier, la disponibilité reste explicitement à confirmer.

La connexion utilise HTTPS avec validation du certificat, une autorité de recette publique incluse seulement en debug pour les hôtes locaux prévus. Aucun contournement TLS, aucune clé privée dans l’APK. Les identifiants sont chiffrés sur le téléphone et liés à leur serveur. Les paramètres et URLs de production restent inchangés.

## Caisse et autres rubriques

La Caisse reste une simulation locale : 100 € fictifs par caisse, Alex/Robin/Sam comme GM fictifs, auteur réel distinct du GM concerné. Actions colorées, alerte de recomptage, précision facultative ouverte pour Autre. Envois clients désactivés ; les autres rubriques restent en préparation ou nécessitent leur service serveur.

45 tests Android et 20 contrôles HTTPS avec compte GM local réussis. Téléphone physique à valider par l’utilisateur. Aucune mise en production ni migration SQL. Sources privées ; ce dépôt contient uniquement les téléchargements et leur notice publique.

SHA-256 : `eb6cb3e8efe325e9fb5f69b007411ef584d522dc37ceca12dbc5c4d1417f0705`.
