# Pack Serri : page de commande

Page de vente d'un seul pack : 3 boîtes de 44 cubes et 3 sachets de 10 cubes Serri (harira, poulet, tomate) à 500 DA.

Page en ligne : https://magimixalgerie.com/serri (version allégée, sans l'animation). Elle est envoyée à part sur l'hébergement : un changement fait ici ne la met pas à jour.

Version avec l'animation : https://renolix.github.io/landingpageserri.github.io/

## Recevoir les commandes

Tant que rien n'est réglé, le formulaire est en **mode test** : il fonctionne, mais la commande n'est envoyée nulle part.

Ouvrir `index.html` et modifier le bloc **RÉGLAGES**, tout en haut :

- `whatsapp` : numéro au format international, sans `+` ni espace (exemple : `2135XXXXXXXX`)
- `lienCommandes` : lien d'envoi (Google Sheets, serveur). S'il est rempli, il passe avant WhatsApp.
- `prix` : prix d'un pack, en dinars.

## Fichiers

- `index.html` : la page, les réglages, la liste des 69 wilayas et le formulaire
- `style.css` : l'apparence
- `assets/` : logo, images, animation et police

## Crédits

Produits, photos et marque Serri : Magimix, Oran. Liste des communes : geoalgeria (licence MIT, texte dans `index.html`). Police Rubik : licence OFL (`assets/fonts/OFL.txt`).
