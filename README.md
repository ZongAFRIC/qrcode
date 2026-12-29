# SELLIGH DISTRIBUTION – présentation par QR code

Page : https://zongafric.github.io/qrcode/

Déroulement automatique : carte de visite (15 s) → vidéo → prospectus page par page.

| Fichier | Rôle |
| --- | --- |
| `index.html` | La page complète |
| `assets/carte.jpg` | Carte de visite |
| `assets/video.mp4` | Vidéo (version allégée pour mobile) |
| `prospectus.pdf` | Prospectus A5, 6 pages, à imprimer ou envoyer |
| `qrcode.png` | QR code seul |
| `affiche-qrcode.png` | Affichette avec QR code, prête à imprimer |

Les durées se règlent en haut du script de `index.html` : `DUREE_CARTE` et `DUREE_PAGE` (en secondes).
