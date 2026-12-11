# Bonne Année 2027 – carte pop-up 3D

Carte de vœux animée au défilement (three.js + GSAP), en une seule page statique.

## Voir la page en local

Les images sont lues par le script : la page doit être servie par un serveur, pas ouverte en `file://`.

```bash
python3 -m http.server 8765
```

Puis ouvrir http://localhost:8765/

## Publier sur GitHub Pages

1. Pousser ce dépôt sur GitHub (dépôt public avec un compte gratuit).
2. Dans **Settings → Pages**, choisir *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Le site est en ligne quelques minutes plus tard sur `https://RedParadox.github.io/Greetings/`.

Une fois l'adresse connue, remplacer dans `index.html` la valeur de `og:image` par l'adresse complète
(`https://<utilisateur>.github.io/<dépôt>/og-image.jpg`) et ajouter `og:url` : sans adresse complète,
l'aperçu du lien n'apparaît pas dans la plupart des messageries et réseaux sociaux.

## Fichiers publiés

Seuls `index.html`, les images `.webp`, `logo.png` et `og-image.jpg` sont suivis par git (voir `.gitignore`).
Les sources (PSD, Clip Studio, EPS) et les anciens exports PNG restent en local dans `assets/` et à la racine.
