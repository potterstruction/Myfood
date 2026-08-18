# Myfood
MyFood
# MyFood — commande de table pour restaurants (PWA)

Application complète : espace client (menu, panier, suivi de commande, avis) + tableau de bord
restaurateur (commandes en direct, gestion de carte, statistiques, profil, QR codes), déployée
sur **Vercel** (serverless) avec **Supabase** (Postgres + temps réel) comme backend de données.

## Stack technique

- **Hébergement** : Vercel (fonction serverless unique qui sert l'API et les fichiers statiques)
- **Base de données** : Supabase Postgres
- **Temps réel** : Supabase Realtime — le navigateur écoute directement les changements Postgres
  (INSERT/UPDATE) via la clé publique "anon". Quand un client envoie une commande, elle apparaît
  instantanément dans le dashboard, et le client voit son statut évoluer en direct.
- **Frontend** : HTML/CSS/JS modulaire, servi comme PWA installable (manifest + service worker)

> Pourquoi pas Socket.io comme dans une version précédente de ce projet ? Les fonctions
> serverless de Vercel ne maintiennent pas de connexions WebSocket longue durée — chaque requête
> tourne dans une instance éphémère. Supabase Realtime contourne le problème : c'est Supabase qui
> tient la connexion, pas notre backend.

## Structure du projet

```
myfood-pwa/
├── vercel.json              # route tout le trafic vers la fonction serverless unique
├── package.json             # dépendances (à la racine, requis par Vercel)
├── .env.example              # variables d'environnement à renseigner
├── api/
│   └── index.js              # point d'entrée Vercel → importe backend/app.js
├── backend/
│   ├── app.js                # l'app Express (API + fichiers statiques), sans app.listen()
│   ├── server.js             # lancement local uniquement (npm run dev)
│   ├── db/
│   │   ├── supabase.js       # client Supabase (clé service_role, contourne les RLS)
│   │   └── seed.js           # jeu de données de démonstration (npm run seed)
│   └── routes/               # menu.js, orders.js, reviews.js, restaurant.js, events.js,
│                              # alerts.js, tables.js (QR codes), stats.js
├── supabase/
│   └── schema.sql             # à exécuter une fois dans Supabase → SQL Editor
└── public/                    # tout ce qui est servi au navigateur (= le PWA)
    ├── index.html / dashboard.html
    ├── manifest.json / sw.js
    ├── css/ (tokens, client, dashboard)
    ├── js/  (api.js — REST + Realtime — client.js, dashboard.js)
    └── icons/
```

## Déploiement — étape par étape

### 1. Créer le projet Supabase

1. Sur [supabase.com](https://supabase.com), créez un nouveau projet (choisissez une région
   proche de vos utilisateurs).
2. Allez dans **SQL Editor** → **New query**, collez le contenu de `supabase/schema.sql`, et
   cliquez **Run**. Cela crée toutes les tables, les règles de sécurité (RLS), active le temps
   réel sur les bonnes tables, et insère un profil restaurant + une carte + 12 tables de
   démonstration.
3. Allez dans **Project Settings → API** et notez trois valeurs :
   - **Project URL** → `SUPABASE_URL`
   - **anon / public key** → `SUPABASE_ANON_KEY`
   - **service_role key** → `SUPABASE_SERVICE_ROLE_KEY` (⚠️ secrète, ne jamais l'exposer côté
     navigateur ni la committer)

### 2. Déployer sur Vercel

**Option A — via l'interface web (le plus simple)**
1. Poussez `myfood-pwa` sur un dépôt GitHub.
2. Sur [vercel.com](https://vercel.com) → **Add New → Project** → importez le dépôt.
3. Vercel détecte `vercel.json` automatiquement, rien à configurer côté build.
4. Dans **Environment Variables**, ajoutez les trois variables Supabase notées à l'étape 1.
5. **Deploy**. Vercel fournit une URL en HTTPS immédiatement (`https://xxx.vercel.app`).

**Option B — via la CLI**
```bash
npm install -g vercel
cd myfood-pwa
vercel login
vercel link
vercel env add SUPABASE_URL
vercel env add SUPABASE_ANON_KEY
vercel env add SUPABASE_SERVICE_ROLE_KEY
vercel --prod
```

### 3. Vérifier après déploiement

- Ouvrez `https://votre-projet.vercel.app` (espace client) et `.../dashboard.html` (dashboard)
- Passez une commande côté client, confirmez qu'elle apparaît **en direct** dans le dashboard
  sans recharger la page (c'est Supabase Realtime qui fait le travail)
- **Régénérez les QR codes** depuis le dashboard une fois en ligne : ceux du seed pointent vers
  aucune URL fixe (ils sont générés à la volée à partir du domaine de la requête), donc pas
  d'action nécessaire ici — mais vérifiez qu'ils s'affichent et pointent bien vers votre domaine
  Vercel

## Développement local

```bash
cd myfood-pwa
cp .env.example .env        # renseignez vos identifiants Supabase dedans
npm install
npm run seed                 # une fois, pour peupler votre projet Supabase
npm run dev
```
- Espace client : http://localhost:3000
- Dashboard : http://localhost:3000/dashboard.html

Le développement local pointe vers le **même** projet Supabase que la production, sauf si vous
créez un second projet Supabase dédié aux tests.

## Fonctionnalités livrées

**Espace client**
- Saisie du numéro de table (ou pré-remplissage automatique via QR code scanné)
- Menu / Boissons / Autre avec photos, prix, ajout au panier
- Panier avec note pour la cuisine, envoi de commande
- Suivi de commande en direct (Reçue → En préparation → Servie)
- Avis avec notation en étoiles, visible en fil d'actualité

**Tableau de bord**
- Commandes en direct façon ticket de cuisine, changement de statut en un clic
- Gestion de la carte : ajout/retrait d'articles avec photo, nom, prix, description, disponibilité
- Alertes en temps réel (nouvelles commandes, avis, etc.)
- Statistiques jour/semaine/mois calculées à partir des vraies commandes enregistrées
- Profil du restaurant (nom, logo, contacts, réseaux, localisation)
- Événements spéciaux (bonus, réductions, recrutement)
- Génération de QR codes par table, prêts à imprimer (SVG), qui ouvrent le menu avec la table
  pré-remplie

## Installer l'app (PWA)

Depuis Chrome/Edge (Android ou desktop) ou Safari (iOS), ouvrez l'URL Vercel puis
« Ajouter à l'écran d'accueil » / « Installer l'application ». HTTPS est fourni automatiquement
par Vercel, donc l'installation fonctionne dès le premier déploiement. Le service worker met en
cache l'interface pour un chargement instantané et une utilisation partielle hors-ligne (les
données en direct — commandes, menu à jour — nécessitent une connexion).

## À faire avant une mise en production réelle

Ce projet est fonctionnel de bout en bout, mais certains points méritent votre attention avant
d'ouvrir l'accès au public :

1. **Authentification du dashboard.** Il n'y a aujourd'hui aucune protection sur
   `/dashboard.html` ni sur les routes `/api/*` d'administration (ajout de plats, changement de
   statut, etc.) — quiconque connaît l'URL peut y accéder et modifier vos données. Le schéma
   Supabase autorise volontairement la **lecture publique** (nécessaire pour que le dashboard et
   le temps réel fonctionnent sans compte), mais les **écritures** passent déjà exclusivement par
   vos routes `/api/*` côté serveur (clé `service_role`, jamais exposée au navigateur) — donc
   ajouter une authentification revient à protéger l'accès à `/dashboard.html` et à vérifier une
   session/un token au début de chaque route d'écriture dans `backend/routes/`.
2. **Hébergement des images.** Les photos de plats sont actuellement des URLs externes. Pour la
   production, envisagez **Supabase Storage** (bucket public, upload depuis le dashboard) plutôt
   que de coller des liens.
3. **Sauvegardes.** Supabase effectue des sauvegardes automatiques selon votre plan (vérifiez la
   rétention incluse dans votre offre) — pensez à vérifier ce qui est couvert et à activer des
   sauvegardes à la demande si besoin avant un événement important.
4. **Multi-restaurants.** La structure actuelle gère un seul restaurant (table `restaurant` à une
   seule ligne, `id = 1`). Pour proposer MyFood à plusieurs établissements, il faudra introduire
   une notion de compte/tenant, ajouter une colonne `restaurant_id` aux tables concernées, et
   adapter les policies RLS en conséquence.
5. **Limites du plan gratuit Supabase.** Le projet se met en pause après une période d'inactivité
   sur le plan gratuit — la première requête après une pause peut prendre quelques secondes.
   Passez à un plan payant avant une mise en production réelle si c'est un problème pour vous.

## Régénérer les icônes si le logo change

```bash
cd myfood-pwa
python3 -c "
from PIL import Image
src = Image.open('public/img/logo-source.png').convert('RGBA')
for s in [72,96,128,144,152,192,384,512]:
    src.resize((s,s), Image.LANCZOS).save(f'public/icons/icon-{s}.png')
"
```
(voir aussi les variantes *maskable* et *apple-touch-icon*, générées de la même façon)
