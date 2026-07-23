# Avis clients (témoignages vidéo)

Dossier pour les vidéos "avis client" affichées en bas du site.

## Ajouter un nouvel avis

1. Dépose la vidéo ici, format vertical **9:16** conseillé (ex: `prenom-nom.mp4`).
2. (Optionnel) Dépose une image de couverture du même nom (ex: `prenom-nom.jpg`) — évite d'afficher une image noire avant lecture.
3. Ouvre `index.html`, cherche le commentaire `Avis clients (témoignages vidéo)` dans le `<script>` en bas de page, et ajoute une ligne dans le tableau `testimonials` :

```js
{ name: 'Prénom Nom', role: 'Objectif atteint / discipline', video: 'avis/prenom-nom.mp4', poster: 'avis/prenom-nom.jpg' },
```

C'est tout — pas d'autre modification nécessaire. Au-delà de 6 avis, un bouton "Voir plus d'avis" apparaît automatiquement.
