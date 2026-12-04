# Assistant IA Artisan

Application web installable (PWA) qui accompagne le « Kit Assistant IA pour Artisans & PME de services » vendu sur ArtisanEase (Shopify), Gumroad et Etsy.

## Ce que fait l'app
- 63 prompts en français pour artisans et PME de services, classés par catégorie (Répondre, Devis, Relances, Réseaux sociaux, Avis, Par métier…) : les 50 du kit + 13 « Par métier » (plomberie, chauffage, électricité, peinture, jardin, nettoyage, menuiserie, toiture). L'en-tête affiche « 50 prompts … » puis « + 13 prompts bonus par métier » (calculé tout seul : les prompts de catégorie `met` comptent comme bonus).
- Ajouter un prompt : une ligne `[catégorie, titre, sous-titre, texte avec [champs]]` à la fin du tableau `P` (ne pas insérer au milieu : les favoris, récents et liens `#p12` utilisent la position).
- « Mon entreprise » : l'utilisateur renseigne son entreprise une fois et les prompts se remplissent automatiquement.
- Boutons pour ouvrir le prompt directement dans ChatGPT ou Claude.
- Favoris (★), Récents (8 derniers), recherche sans accents, champs déjà saisis réutilisés pendant la session.
- Messages prêts : ouverture directe dans WhatsApp, la messagerie ou le partage du téléphone.
- Transfert vers un autre appareil (« Mon entreprise » → Changer d'appareil) : lien `#import=…` contenant le profil et les favoris.
- Thème automatique, clair ou sombre (lien en bas de page).
- Lien direct vers un prompt : `#p0` à `#p62` (prompts, numéro affiché moins 1), `#m0` à `#m7` (messages prêts).
- Fonctionne hors ligne après la première visite (service worker) et s'installe sur l'écran d'accueil.

## Structure
- `index.html` : toute l'app (HTML, CSS et JS dans un seul fichier).
- `sw.js` : service worker (cache hors ligne). **Changez `CACHE` (ex. `ia-artisan-v2`) à chaque mise en ligne**, sinon les utilisateurs gardent l'ancienne version.
- `manifest.webmanifest` + `icon-*.png` : installation sur téléphone.
- `fonts/` : polices Barlow hébergées localement (pas de Google Fonts, pour le mode hors ligne).

## Réglages
- `DEMO_URL` (dans `index.html`) : lien du bouton « Demander une démonstration gratuite ». Vide = ligne masquée.

## Règles
- Pas de build : HTML/CSS/JS statique, déployé tel quel sur Netlify (assistant-ia-artisan.netlify.app).
- Interface et textes en français.
- Mobile d'abord (testez à 390 px de large).
- Les exemples restent génériques : ne jamais citer EcoSolutions ni un client réel.

## Tester en local
```
python3 -m http.server 8000
```
puis ouvrir http://localhost:8000
