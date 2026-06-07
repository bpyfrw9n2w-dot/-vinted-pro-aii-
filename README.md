# Vinted Pro AI ✨

Assistant IA complet pour vendre plus vite et plus cher sur Vinted.

## Fonctionnalités

- **✨ Annonce** — Analyse ta photo par IA et génère titre, description, marque, prix et tags SEO parfaits
- **🖼️ Image IA** — Améliore ta photo ou crée une photo produit studio depuis zéro
- **💰 Compta** — Suivi de tes achats/ventes avec calcul automatique des marges et coefficients
- **📊 Dashboard** — Graphiques et stats de tes performances
- **🎁 Surprise** — Coach IA Vinted + citation motivante du jour

## Déploiement sur Vercel

### Option 1 — Via l'interface Vercel (recommandé)

1. Va sur [vercel.com](https://vercel.com) et connecte-toi
2. Clique sur **"Add New Project"**
3. Clique sur **"Upload"** (ou glisse ce dossier)
4. Vercel détecte automatiquement le projet statique
5. Clique **Deploy** → ton site est en ligne en 30 secondes !

### Option 2 — Via CLI

```bash
npm i -g vercel
cd vinted-pro-ai
vercel
```

### Option 3 — Depuis GitHub

1. Push ce dossier sur un repo GitHub
2. Importe le repo sur Vercel
3. Deploy automatique à chaque push

## Clé API Anthropic

Le site appelle directement l'API Anthropic depuis le navigateur.
Pour la production, ajoute une **clé API** dans le fichier `index.html` :

Cherche la ligne :
```javascript
headers: { 'Content-Type': 'application/json' }
```
Et ajoute :
```javascript
headers: { 'Content-Type': 'application/json', 'x-api-key': 'ta-clé-api' }
```

> ⚠️ Pour la sécurité en production, utilise un backend (Vercel Serverless Function) pour masquer ta clé API.

## Stack technique

- HTML / CSS / JavaScript vanilla (zéro dépendance)
- Claude Sonnet 4 (Anthropic API)
- Pollinations.ai (génération d'images gratuite)
- Déployable sur Vercel, Netlify, GitHub Pages…
