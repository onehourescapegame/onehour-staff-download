# One Hour Staff — préversion Android

[Télécharger l’APK v0.9](https://github.com/onehourescapegame/onehour-staff-download/releases/download/v0.9-preview-20261205/OneHour-Staff-v0.9-caisse-debug.apk)

Ouvrir ce lien depuis le téléphone Android, télécharger puis installer le fichier par-dessus la préversion Staff existante, sans désinstaller. Android 8 ou supérieur.

La v0.8 reprend les changements Caisse pour Lepeu et Servan : paiement client (partie, joueur supplémentaire ou autre), salle ou Autre sans créneau, CB ou espèces, sortie pour achat et comptage du soir. GM et heure conservés. Commentaire facultatif même avec écart. Comptage sans billets de 100, 200 ou 500 €.

**Simulation locale uniquement** : fond fictif de 100 € par caisse et Alex comme GM de test. Les CB ne modifient pas les espèces. Essais et brouillons persistent sur le téléphone. « Mes essais sur ce téléphone » permet de relire les écritures fictives. Aucun compte nécessaire pour tester la Caisse ; aucune écriture Caisse envoyée au backoffice.

Aucune mise en production. Envois clients désactivés ; Welcome et Maintenance nécessitent les services serveur non déployés. Wiki, checklists, stocks et mises à jour restent en préparation.

43 tests Android réussis, ainsi que 54 contrôles Caisse et 26 Welcome sur MySQL isolé. Signature debug identique à la v0.6. Aucun jeton ni donnée client intégré. Ce dépôt contient les téléchargements publics et leur notice ; les sources de l’application restent privées.

SHA-256 de l’APK : `5c89ad1f788b68ebd6c3a606b6ddc2b7111feac89dbb8a054eb36845a4240420`.

La v0.8 compacte le formulaire : boutons Espèces / CB, précision facultative repliée sans perdre son brouillon, aides regroupées, motif et salle côte à côte sur écran large. Contrôles tactiles de 48 dp ; champs empilés sur téléphone étroit.

La v0.9 ajoute le GM concerné (Alex, Robin, Sam : GM fictifs), conserve séparément l’auteur réel, colore les actions avant le choix de date, renforce le recomptage et ouvre la précision facultative pour le motif Autre. La liste réelle des utilisateurs nécessite le service backoffice non déployé. Toujours aucune mise en production.
