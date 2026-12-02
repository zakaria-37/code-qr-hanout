# Maria Bag — Plaque NFC / QR des points de vente

- `index.html` : page blanche (écriture noire) ouverte par la plaque : 4 points de vente (Google Maps), Instagram, Facebook, TikTok, Telegram.
- `plaque.html` : plaque carrée 100 × 100 mm (+ 3 mm de fond perdu) avec QR personnalisé.
- `plaque-15x20.html` : même plaque au format 150 × 200 mm (portrait).
- `plaque-20x15.html` : même plaque au format 200 × 150 mm (paysage).
- `pdf/` : PDF prêts à imprimer (boutons « Télécharger le PDF »).
- `intro.mp4`, `logo.png`, `logo-white.png` : vidéo d'intro et logos.

En ligne : https://code-qr-hanout.onrender.com (Render, Static Site, redéploiement automatique à chaque commit sur `main`).

## Programmer la puce NFC de la plaque

1. Appli **NFC Tools** → **Écrire** → **Ajouter un enregistrement** → **URL** : `https://code-qr-hanout.onrender.com`
2. **Écrire**, approcher la plaque, tester avec un autre téléphone.
3. (Optionnel) **Autres → Verrouiller la puce** — irréversible.
