# Secret Santa familial

Petite application web statique (un seul fichier `index.html`) pour le Secret Santa de la famille.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt (par ex. `secret-santa`) et ajoute `index.html` à la racine.
2. Dans le dépôt : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Après une minute, la page est en ligne sur `https://<ton-pseudo>.github.io/secret-santa/`.

## Faire le tirage (arbitre)

- Ouvre `https://<ton-pseudo>.github.io/secret-santa/#arbitre`
- Mot de passe : celui que l’arbitre a choisi (il n’est pas écrit dans ce dépôt).
- Appuie sur « Lancer le tirage ». Les résultats restent cachés (bouton « Voir tous les résultats » si besoin).
- Envoie à chacun **son lien personnel** (boutons Copier ou WhatsApp en face de chaque prénom).

Chaque lien ne contient que le destinataire de la personne concernée : rien à recommiter sur GitHub. Le tirage complet n'est gardé que sur l'appareil de l'arbitre. Si tu refais le tirage, renvoie les nouveaux liens.

## Pour les participants

Chacun ouvre son lien personnel, appuie sur « Ouvrir mon paquet » et découvre à qui il offre un cadeau.

## Bon à savoir

- Le mot de passe protège l'accès à la page d'arbitre. Un curieux qui décode son propre lien n'y trouve que son destinataire à lui, jamais ceux des autres.
- Pour changer le mot de passe, calcule son SHA-256 (par ex. `printf 'nouveau' | shasum -a 256`) et remplace `ADMIN_HASH` dans `index.html`.
- Participants et couples à exclure : en haut du script, dans `P` et `PAIRS`.
- Budget (25-30 € max) et règles affichées sur la page d’accueil : dans la fonction `participant` de `index.html`.
