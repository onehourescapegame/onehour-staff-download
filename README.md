# One Hour Staff — préversion Android

[Télécharger l’APK v0.12 Welcome sans login](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.12-preview-20261206/OneHour-Staff-v0.12-welcome-direct-debug.apk)

Installer par-dessus Staff sans désinstaller, sur Android 8 ou supérieur. Même signature debug que v0.9.

## Welcome connecté au backoffice local

Ouvrir directement Welcome : aucun identifiant, mot de passe, compte GM ni réglage de profil requis. La préversion se connecte automatiquement au serveur HTTPS Welcome local du Mac. Téléphone et Mac sur le même Wi-Fi, serveurs locaux actifs. Aucun compte ni mot de passe n’est embarqué dans l’APK.

Welcome reprend aujourd’hui/demain, local, salle, créneaux, équipes, paiements/options, langue/commentaires et emails participants. Le proxy de recette lit les disponibilités du calendrier local déjà utilisé par Welcome. La v0.11 affiche le bandeau promotionnel comme le site et remplace la liste par des fiches illustrées par salle, avec créneau courant et créneaux à venir, états et alertes. Présentation native adaptée au téléphone. Sans réponse du calendrier, la disponibilité reste explicitement à confirmer.

La connexion utilise HTTPS avec validation du certificat, une autorité de recette publique incluse seulement en debug pour les hôtes locaux prévus. Aucun contournement TLS, aucune clé privée dans l’APK. Welcome utilise une session dédiée créée automatiquement ; aucun identifiant ni jeton Staff ne lui est transmis. Les droits Caisse/Maintenance/admin restent protégés. Les paramètres et URLs de production restent inchangés.

## Caisse et autres rubriques

La Caisse reste une simulation locale : 100 € fictifs par caisse, Alex/Robin/Sam comme GM fictifs, auteur réel distinct du GM concerné. Actions colorées, alerte de recomptage, précision facultative ouverte pour Autre. Envois clients désactivés ; les autres rubriques restent en préparation ou nécessitent leur service serveur.

52 tests Android et 19 contrôles anonymes HTTPS locaux réussis. Téléphone physique à valider par l’utilisateur. Aucune mise en production ni migration SQL. Sources privées ; ce dépôt contient uniquement les téléchargements et leur notice publique.

SHA-256 : `18a95c739199fc3133b2ac518c1885b72e2d6ea9acce5a03381e48a4e120705f`.

Dans la v0.11, chaque créneau change le panneau de sa salle indépendamment des autres. Alertes paiement sur place, anglais, solo Expédition, options payées/vidéo/personnalisation et team building ; accès emails/commentaire, saisie de plusieurs emails validés et dédupliqués. Les sélections survivent à la rotation. Le bandeau promotionnel est informatif : aucun paiement ni remise appliquée par cette préversion.

La v0.12 utilise WelcomeApi.php, limité à Welcome sans login, avec enseigne fixée côté serveur, session distincte, protection de saisie automatique, vérification des réservations et limitation des écritures. L’API Staff authentifiée n’est pas modifiée. Nouvelle API installée uniquement en recette locale, aucune mise en production.
