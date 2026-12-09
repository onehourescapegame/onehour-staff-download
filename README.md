# One Hour Staff — APK Android

[Télécharger l’APK v0.19 — Caisse partagée](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.19-preview-20261209/OneHour-Staff-v0.19-caisse-prod-debug.apk)

Installer par-dessus Staff sans désinstaller, sur Android 8 ou supérieur. Même application, même signature debug et design sombre conservé.

La Caisse utilise le compte déjà connecté dans Profil et le même service que le backoffice : utilisateurs autorisés, soldes Lepeu/Charonne et Servan/Voltaire, règlements CB ou espèces, achats et comptages du soir. Historique complet, corrections et initialisation réservés aux administrateurs selon les droits serveur. Welcome production reste actif.

Les écritures confirmées sont réelles et partagées avec le site. Les anciens essais et brouillons de simulation ne sont pas envoyés. Les CB ne modifient pas les espèces ; une ligne Caisse ne marque pas une commande client payée.

Une confirmation est demandée avant chaque écriture. Si la connexion coupe, Vérifier cette écriture reprend le même identifiant pour éviter un doublon. Brouillons et confirmations isolés par serveur, enseigne et compte.

Le module Caisse et ses tables doivent être installés côté backoffice. Si le service manque ou refuse le compte, son erreur est affichée sans solde fictif. La lecture des données réelles avec le compte de l’utilisateur reste à valider sur téléphone.

67 tests Android réussis avec un transport de recette. Aucune écriture de production effectuée pendant le développement. Aucun serveur ni SQL modifié par cette publication. Même signature debug et TLS normal. Version Android 1.19-staff-preview (code 20).

SHA-256 : `ca8583549a8c24dba080ae6462597674ab2f7cab477ee05b8403a224380c271a`.
