# One Hour Staff — préversion Android

[Télécharger l’APK v0.14 — nouveau design](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.14-preview-20261206/OneHour-Staff-v0.14-design-debug.apk)

Installer par-dessus Staff sans désinstaller, sur Android 8 ou supérieur. Signature identique aux versions précédentes.

## Design One Hour harmonisé

Fonds clairs, violet profond et cuivre, titres et polices communs. Chaque rubrique possède un code couleur stable : Photo violet, Welcome sarcelle, Maintenance orange, Mises à jour rose, Caisse vert, Wiki bleu, Checklists prune, Stocks bronze. Les icônes et les libellés restent distincts.

Le logo ramène à l’accueil. Les retours redondants sont supprimés des pages principales ; les retours utiles aux étapes de saisie restent présents. Contrastes, formulaires, fenêtres de dialogue, parcours photo et paramètres harmonisés.

## Test local

Welcome s’ouvre directement sans login sur le serveur local du Mac, comme en v0.12. Téléphone et Mac sur le même Wi-Fi, Mac et serveurs locaux actifs requis. Il conserve les fiches par salle, créneaux, alertes, commentaires et saisie des emails dans la base locale.

La Caisse reste une simulation locale. Les autres rubriques restent des préversions ou des fonctions en préparation. Le service Welcome de production n’est pas encore déployé ; cette publication ne modifie aucun serveur de production. Aucun compte, jeton ou clé privée dans l’APK. TLS vérifié.

54 tests Android réussis, notamment contraste, petit écran et navigation par le logo. Compilation et signature vérifiées ; téléphone physique à valider par l’utilisateur. Configuration Gradle 6.7.1 / AGP 4.2.2 / SDK 30 / Build Tools 30.0.2 conservée.

Sources dans le dépôt privé appli-photo ; ce dépôt contient uniquement les téléchargements et leur notice publique.

SHA-256 : `fbb7c385bfe54c74a605d4d97879859aec9529eaa71b13fde014f5b6e129bdd6`.
