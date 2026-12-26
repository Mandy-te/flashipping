# Flashipping — PWA Livraison

Les livraisons à domicile. Une seule application, deux usages :

- **l'équipe** (agent, responsable, direction, service client) voit les
  demandes, encaisse, confie la course ;
- **le livreur** voit ses courses, ouvre l'itinéraire, et remet les colis
  contre le code à quatre chiffres du client.

Elle parle au projet Apps Script interne, fichier `Livraison.gs`. Comme les
autres, elle ne contient aucun secret ni aucune donnée : positions et photos
restent dans le classeur et dans un dossier Drive privé.

## Hors ligne

Le livreur garde ses courses en cours et leurs photos sur le téléphone. Une
remise notée sans réseau part au retour du réseau, et le code est vérifié à ce
moment-là. S'il est faux, l'écran le dit et la course revient. Quand une course
n'est plus la sienne, son adresse et ses photos s'effacent du téléphone.

## Après une modification

Change `VERSION` en haut de `sw.js`, sinon les téléphones gardent l'ancienne
version.
