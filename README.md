# Clip réaction

Outil web pour faire des clips TikTok verticaux (1080×1920) en écran partagé, comme les clips de live repostés : ta caméra en haut (40 %), le film en bas (60 %).

## Deux modes

- **En direct avec la caméra** : choisis le film, le moment où il commence et la durée. Après un compte à rebours de 3 s, le film démarre et la caméra frontale te filme en même temps. Tout s'enregistre ensemble (image + ta voix + son du film).
- **Avec deux vidéos déjà filmées** : assemble ta vidéo de réaction et un extrait de film, avec un décalage réglable.

Réglages : cadrage de chaque moitié (remplir ou image entière, zoom, déplacement, glisser sur l'aperçu), miroir, inverser haut/bas, taille des moitiés, trait de séparation, titre, volumes, 1080p ou 720p.

## Technique

Une seule page HTML, sans serveur : tout se fait dans le navigateur (canvas + MediaRecorder + Web Audio). Rien n'est envoyé en ligne. MP4 sur Safari et Chrome récents, WebM sinon.

La caméra demande une adresse https (ou localhost).
