# Clip réaction

Outil web pour faire des clips TikTok verticaux (1080×1920) en écran partagé, comme les clips de live repostés : ta caméra en haut (40 %), le film en bas (60 %).

## Deux modes

- **En direct avec la caméra** : choisis le film, le moment où il commence et la durée. Après un compte à rebours de 3 s, le film démarre et la caméra frontale te filme en même temps. Tout s'enregistre ensemble (image + ta voix + son du film).
- **Avec deux vidéos déjà filmées** : assemble ta vidéo de réaction et un extrait de film, avec un décalage réglable.

Effets (chacun s'active ou non) : miroir du film, zoom lent sur le film, bords sombres, couleur du film (chaude, froide, contraste, noir et blanc), badge LIVE, barre de progression, titre en rebond, zoom réaction pendant l'enregistrement, couleur du trait.

Son : le film baisse un peu (sans se couper) quand tu parles, et ta voix est nettoyée (grondement grave enlevé, volume égalisé).

Réglages : cadrage de chaque moitié (remplir ou image entière, zoom, déplacement, glisser sur l'aperçu), miroir, inverser haut/bas, taille des moitiés, trait de séparation, titre, volumes, 1080p ou 720p.

## Technique

Une seule page HTML, sans serveur : tout se fait dans le navigateur (canvas + MediaRecorder + Web Audio). Rien n'est envoyé en ligne. MP4 sur Safari et Chrome récents, WebM sinon.

La caméra demande une adresse https (ou localhost).

## Installer comme une app

- iPhone (Safari) : Partager, puis « Sur l'écran d'accueil ».
- Android (Chrome) : bouton « Installer l'app » sur la page, ou menu ⋮ puis « Installer l'application ».

L'app s'ouvre en plein écran et reste utilisable sans réseau une fois ouverte une première fois (sw.js garde une copie).
