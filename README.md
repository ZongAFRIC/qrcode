# Food Invest Sarl – présentation par QR code

Page : https://zongafric.github.io/qrcode/

Déroulement automatique : carte de visite (15 s) → vidéo → 4 prospectus → contact.

| Fichier | Rôle |
| --- | --- |
| `index.html` | La page complète |
| `assets/carte.jpg` | Carte de visite |
| `assets/logo.png` | Logo A2I, extrait de la carte |
| `assets/video.mp4` | Vidéo (version allégée pour mobile) |
| `prospectus/pN-M.jpg` | Prospectus N, page M |
| `prospectus/prospectus-N.pdf` | Prospectus N à télécharger |
| `qrcode.png` | QR code seul |
| `affiche-qrcode.png` | Affichette avec QR code, prête à imprimer |
| `carte-verso.png` | Verso de carte de visite avec QR code |

Les durées se règlent en haut du script de `index.html` : `DUREE_CARTE` et `DUREE_PAGE` (en secondes).
