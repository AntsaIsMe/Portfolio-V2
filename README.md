# Portfolio-V2

Projet React (JavaScript) démarré avec Vite et stylé avec Tailwind CSS v4.

## Prérequis

- Node.js >= 20.19 (ou >= 22.12)
- npm

## Démarrage

```bash
npm install
npm run dev
```

Le serveur de développement est disponible sur l'URL affichée par Vite (par défaut http://localhost:5173).

## Commandes

| Commande | Description |
| --- | --- |
| `npm run dev` | Lance le serveur de développement |
| `npm run build` | Génère la version de production dans `dist/` |
| `npm run preview` | Prévisualise la version de production |
| `npm run lint` | Vérifie le code avec ESLint |

## Structure

- `src/main.jsx` — point d'entrée React
- `src/App.jsx` — composant racine
- `src/index.css` — import de Tailwind (`@import "tailwindcss"`) et thème personnalisé
- `vite.config.js` — plugins React et Tailwind
- `eslint.config.js` — configuration ESLint (plate, JS/JSX)
