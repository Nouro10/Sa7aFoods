# 🚀 Sa7aFoods — Déploiement sur Vercel (Guide étape par étape)

Ce guide vous montre comment mettre votre application en ligne gratuitement, sans Play Store, sans Apple Store. Vos clients l'installeront directement sur leur écran d'accueil (PWA).

---

## ÉTAPE 1 : Mettre votre code sur GitHub (obligatoire)

Vercel a besoin de votre code sur GitHub pour le déployer.

1. Allez sur **[github.com](https://github.com)** et créez un compte gratuit (ou connectez-vous).
2. Cliquez sur **"+" → "New repository"** en haut à droite.
3. Nommez le dépôt : `sa7afoods`
4. Choisissez **Public** (gratuit) ou **Private** (gratuit aussi).
5. Cliquez sur **"Create repository"**.
6. Vous verrez une page avec des instructions. Ne les suivez pas — on va faire plus simple.

### Mettre vos fichiers sur GitHub (méthode simple)

1. Sur la page de votre nouveau dépôt, cliquez sur **"uploading an existing file"**.
2. Glissez-déposez **tout le dossier `sa7afoods`** (sauf `node_modules`, `.next`, `prisma/dev.db`).
   - Si vous ne pouvez pas glisser tout le dossier, faites-le par sous-dossiers : `src`, `prisma`, `public`, puis les fichiers à la racine (`package.json`, `next.config.ts`, `vercel.json`, etc.)
3. En bas, écrivez un message comme "Initial commit" et cliquez sur **"Commit changes"**.

> 💡 Votre code est maintenant sur GitHub. L'adresse ressemble à : `https://github.com/VOTRE-NOM/sa7afoods`

---

## ÉTAPE 2 : Créer un compte Vercel

1. Allez sur **[vercel.com](https://vercel.com)**.
2. Cliquez sur **"Sign Up"**.
3. Choisissez **"Continue with GitHub"** (le plus simple).
4. Autorisez Vercel à accéder à votre compte GitHub.
5. Vous êtes connecté.

---

## ÉTAPE 3 : Importer et déployer Sa7aFoods

1. Sur votre tableau de bord Vercel, cliquez sur **"Add New..." → "Project"**.
2. Vous verrez vos dépôts GitHub. Trouvez `sa7afoods` et cliquez sur **"Import"**.
3. Vercel détecte automatiquement que c'est un projet Next.js.
4. Laissez les paramètres par défaut :
   - **Framework Preset** : Next.js
   - **Build Command** : `node ./node_modules/next/dist/bin/next build` (ou laissez vide, Vercel détecte)
   - **Output Directory** : `.next`
   - **Install Command** : `npm install` (ou laissez vide)
5. Cliquez sur **"Deploy"**.

> ⏳ Attendez 2-3 minutes. Vous verrez des lignes de construction défiler. À la fin, vous aurez une URL comme : `https://sa7afoods-xxx.vercel.app`

---

## ÉTAPE 4 : Configurer les variables d'environnement (très important)

Sans ces variables, l'application ne fonctionnera pas (connexion, base de données, etc.).

1. Dans votre projet Vercel, cliquez sur l'onglet **"Settings"** en haut.
2. Puis sur **"Environment Variables"** dans le menu de gauche.
3. Ajoutez ces 3 variables une par une :

| Nom | Valeur | Environnement |
|-----|--------|---------------|
| `DATABASE_URL` | `file:./prisma/prod.db` | Production, Preview, Development |
| `JWT_SECRET` | `sa7afoods-secret-key-2026-change-this` | Production, Preview, Development |
| `NEXT_PUBLIC_SITE_URL` | `https://VOTRE-URL.vercel.app` | Production, Preview, Development |

   - Remplacez `VOTRE-URL.vercel.app` par l'URL réelle que Vercel vous a donnée.
   - Pour `JWT_SECRET`, vous pouvez mettre n'importe quelle chaîne longue (au moins 32 caractères).

4. Après avoir ajouté les 3 variables, cliquez sur **"Redeploy"** en haut à droite pour redémarrer l'application avec les nouvelles variables.

---

## ÉTAPE 5 : Initialiser la base de données (une seule fois)

Vercel ne peut pas exécuter `prisma migrate` automatiquement sur SQLite. Vous devez le faire une fois.

**Option A : Depuis votre ordinateur (le plus simple)**

1. Ouvrez un terminal PowerShell dans le dossier `sa7afoods`.
2. Créez un fichier `.env.production.local` à la racine avec ce contenu :
   ```
   DATABASE_URL="file:./prisma/prod.db"
   JWT_SECRET="sa7afoods-secret-key-2026-change-this"
   NEXT_PUBLIC_SITE_URL="https://VOTRE-URL.vercel.app"
   ```
3. Exécutez :
   ```cmd
   node ./node_modules/prisma/build/index.js migrate deploy
   node ./node_modules/tsx/dist/cli.mjs prisma/seed.ts
   node ./node_modules/tsx/dist/cli.mjs prisma/inventory.ts
   ```
4. Cela crée la base de données avec les zones, les repas, les comptes démo et le stock.

**Option B : Depuis le terminal Vercel**

1. Dans votre projet Vercel, cliquez sur l'onglet **"Deployments"**.
2. Cliquez sur le déploiement le plus récent, puis sur le bouton **"..."** → **"Open in CLI"** ou utilisez "Vercel CLI" si vous l'avez installé.

---

## ÉTAPE 5 (suite) : Vérifier que tout fonctionne

1. Ouvrez votre URL Vercel dans le navigateur : `https://VOTRE-URL.vercel.app`
2. Vous devriez voir la page d'accueil de Sa7aFoods.
3. Testez la connexion :
   - Allez sur `/login`
   - Cliquez sur "Entrer comme Manager" (email: `manager@sa7afoods.dz`, mot de passe: `password123`)
   - Vous devez arriver sur le tableau de bord avec les chiffres (CA, profit, etc.)

---

## ÉTAPE 6 : Installer sur les téléphones (iOS et Android)

### Android (Chrome)
1. Ouvrez `https://VOTRE-URL.vercel.app` dans **Chrome**.
2. Appuyez sur le menu (3 points en haut à droite).
3. Appuyez sur **"Installer l'application"** ou **"Ajouter à l'écran d'accueil"**.
4. Sa7aFoods apparaît sur l'écran d'accueil comme une vraie application.

### iPhone (Safari)
1. Ouvrez `https://VOTRE-URL.vercel.app` dans **Safari**.
2. Appuyez sur le bouton **Partager** (carré avec flèche vers le haut, en bas).
3. Faites défiler vers le bas et appuyez sur **"Sur l'écran d'accueil"**.
4. Confirmez le nom "Sa7aFoods" et appuyez sur "Ajouter".

> ✅ Vos clients peuvent maintenant utiliser l'application comme une application native, sans passer par le Play Store ou l'App Store.

---

## 📱 Comptes démo pour tester

| Rôle | Email | Mot de passe |
|------|-------|--------------|
| Gérant | `manager@sa7afoods.dz` | `password123` |
| Chef | `chef@sa7afoods.dz` | `password123` |
| Livreur | `delivery@sa7afoods.dz` | `password123` |
| Client | `client@sa7afoods.dz` | `password123` |

---

## 🔧 Si quelque chose ne fonctionne pas

| Problème | Solution |
|----------|----------|
| Page blanche ou erreur 500 | Vérifiez que les 3 variables d'environnement sont bien configurées dans Vercel Settings → Environment Variables |
| Connexion impossible | Vérifiez que `JWT_SECRET` est identique partout et que vous avez redéployé après l'ajout |
| Base de données vide | Exécutez `prisma migrate deploy` et `prisma seed` (Étape 5) |
| Images de repas qui ne s'affichent pas | Les photos sont optionnelles, l'application fonctionne sans |
| PWA ne propose pas l'installation | L'URL doit être en **HTTPS** (Vercel le fait automatiquement) |

---

## 🎯 C'est tout !

Votre application Sa7aFoods est maintenant en ligne, accessible sur iPhone et Android, avec :
- ✅ Calculateur de macros
- ✅ Commande en ligne (client + invité)
- ✅ Tableaux de bord gérant / chef / livreur
- ✅ Communication en temps réel entre rôles
- ✅ Gestion du stock et ingrédients
- ✅ 10 zones de livraison de Boussaâda
- ✅ 3 langues (français, arabe, anglais)
- ✅ Factures, évaluations, mot de passe oublié
- ✅ Installation sur écran d'accueil (PWA)

Partagez l'URL `https://VOTRE-URL.vercel.app` avec vos utilisateurs à Boussaâda !
