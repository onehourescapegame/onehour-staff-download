# One Hour Staff — APK Android

[Télécharger l’APK v0.20 — Correctif Welcome et connexion](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.20-preview-20261209/OneHour-Staff-v0.20-welcome-session-debug.apk)

Installer par-dessus Staff sans désinstaller, sur Android 8 ou supérieur. Même application, même signature debug et design sombre conservé.

La Caisse utilise le compte déjà connecté dans Profil et le même service que le backoffice : utilisateurs autorisés, soldes Lepeu/Charonne et Servan/Voltaire, règlements CB ou espèces, achats et comptages du soir. Historique complet, corrections et initialisation réservés aux administrateurs selon les droits serveur. Welcome production reste actif.

Les écritures confirmées sont réelles et partagées avec le site. Les anciens essais et brouillons de simulation ne sont pas envoyés. Les CB ne modifient pas les espèces ; une ligne Caisse ne marque pas une commande client payée.

Une confirmation est demandée avant chaque écriture. Si la connexion coupe, Vérifier cette écriture reprend le même identifiant pour éviter un doublon. Brouillons et confirmations isolés par serveur, enseigne et compte.

Le module Caisse et ses tables doivent être installés côté backoffice. Si le service manque ou refuse le compte, son erreur est affichée sans solde fictif. La lecture des données réelles avec le compte de l’utilisateur reste à valider sur téléphone.

75 tests Android réussis avec un transport de recette. Aucune écriture de production effectuée pendant le développement. Aucun serveur ni SQL modifié par cette publication. Même signature debug et TLS normal. Version Android 1.20-staff-preview (code 21).

SHA-256 : `f0bc5191e34b9a4ffa72e5487fac966e33cf8298e32488352099555d9c2c1ccc`.

Welcome passe par le même service authentifié que Profil et Caisse. Une connexion initiale est nécessaire puis mémorisée chiffrée. Les réponses tardives d’une ancienne session ne peuvent plus supprimer une reconnexion, même avec le même jeton serveur. Si l’ancienne version a effacé le compte, se reconnecter une fois dans Profil après installation.
