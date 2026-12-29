# Pack Serri : page de commande

Page de vente d'un seul pack : 3 boîtes de 44 cubes et 3 sachets de 10 cubes Serri (harira, poulet, tomate) à 500 DA.

- Page officielle : https://magimixalgerie.com/serri
- Copie : https://renolix.github.io/landingpageserri.github.io/

La page officielle est envoyée à part sur l'hébergement : un changement fait ici ne la met pas à jour.

## Réglages

Dans `index.html`, tout en haut, bloc **RÉGLAGES** :

- `prix` : prix d'un pack, en dinars.
- `lienCommandes` : adresse du serveur qui reçoit les commandes. Il répond `{"ok": true}` quand la commande est enregistrée.
- `whatsapp` : à la place du serveur, un numéro WhatsApp au format international, sans `+` ni espace (exemple : `2135XXXXXXXX`). Laisser alors `lienCommandes` vide.

Si les deux sont vides, le formulaire est en **mode test** : la commande n'est envoyée nulle part, et la page le dit.

## Fichiers

- `index.html` : la page, les réglages, la liste des 69 wilayas et le formulaire
- `style.css` : l'apparence
- `assets/` : logo, images, animation et police

## Crédits

Produits, photos et marque Serri : Magimix, Oran. Liste des communes : geoalgeria (licence MIT, texte dans `index.html`). Police Rubik : licence OFL (`assets/fonts/OFL.txt`).
