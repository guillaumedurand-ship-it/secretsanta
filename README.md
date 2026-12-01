# Secret Santa familial

Petite application web statique (un seul fichier `index.html`) pour le Secret Santa de la famille.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt (par ex. `secret-santa`) et ajoute `index.html` à la racine.
2. Dans le dépôt : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Après une minute, la page est en ligne sur `https://<ton-pseudo>.github.io/secret-santa/`.

## Faire le tirage (arbitre)

- Ouvre `https://<ton-pseudo>.github.io/secret-santa/#arbitre`
- Mot de passe : celui que l’arbitre a choisi (il n’est pas écrit dans ce dépôt).
- Appuie sur « Lancer le tirage », puis envoie le **lien famille** (bouton Copier ou WhatsApp).

Le tirage est enregistré **dans le lien** : rien à recommiter sur GitHub. Si tu refais le tirage, renvoie le nouveau lien.

## Pour les participants

Ils ouvrent le lien reçu, tapent leur prénom (accents et majuscules sans importance ; « Papi »/« Michel » et « Mamie »/« Monique » marchent), et le paquet s'ouvre.

## Bon à savoir

- Le mot de passe protège l'accès à la page d'arbitre, pas le tirage : le résultat est simplement encodé dans le lien, et quelqu'un de curieux peut le décoder.
- Pour changer le mot de passe, calcule son SHA-256 (par ex. `printf 'nouveau' | shasum -a 256`) et remplace `ADMIN_HASH` dans `index.html`.
- Participants et couples à exclure : en haut du script, dans `P` et `PAIRS`.
