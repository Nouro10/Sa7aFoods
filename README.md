# Sa7aFoods

Application de livraison de repas sains à Boussaâda (Algérie) — menus prise de masse / sèche / maintien,
avec suivi des macros, commande invité ou client, personnalisation des plats et espaces staff
(gérant, cuisine, livraison).

## Démarrage

```bash
npm install
npm run db:migrate   # applique les migrations Prisma
npm run seed         # repas, zones, comptes démo
npm run dev          # http://localhost:3000
```

Autres scripts utiles :

```bash
npm run build        # build de production
npm run demo         # génère 80 commandes de démonstration (chiffre d'affaires / bénéfice)
npm run backfill     # recalcule les coûts matière des repas et des commandes
npm run cleanup      # referme les commandes de démo trop anciennes et nettoie les comptes de test
npm run test:api     # batteries de tests API + pages (le serveur doit tourner sur :3000)
```

## Comptes démo (mot de passe : `password123`)

| Rôle     | E-mail                  |
| -------- | ----------------------- |
| Gérant   | manager@sa7afoods.dz    |
| Cuisine  | chef@sa7afoods.dz       |
| Livreur  | delivery@sa7afoods.dz   |
| Client   | client@sa7afoods.dz     |

Depuis la page de connexion, des boutons « Entrer comme … » permettent de se connecter en un clic.

## Fonctionnalités

- **Client** : compte, calcul des besoins (Mifflin-St Jeor → BMR/TDEE + objectif), macros cibles,
  panier, commande invité ou connectée, personnalisation des plats avec recalcul en direct des macros,
  suivi de commande en temps réel, historique.
- **Gérant** : tableau de bord avec chiffre d'affaires, **bénéfice brut et marge** (coût matière par
  plat), panier moyen, revenu 14 jours, répartition des commandes, plats les plus vendus et leur
  marge, zones, modes de paiement, équipe, création/modification de la carte et des zones.
- **Cuisine** : tableau de production temps réel (nouvelles / en préparation / prêtes), minuteurs par
  ticket, allergies et notes en évidence, fiche de préparation agrégée.
- **Livraison** : tournées assignées, encaissement à signaler, itinéraire et appel en un tap,
  passage récupéré → livré.
- **i18n** : français, anglais, arabe (RTL), monnaie en DZD.

## Science

Calcul BMR (Mifflin-St Jeor), TDEE, ajustement selon l'objectif, macros selon le poids et l'objectif
(prise de masse : surplus modéré ~+10-20 % et 1,6-2,2 g/kg de protéines ; sèche : déficit ~15-25 %
en gardant les protéines hautes).

## Stack

Next.js 16 (App Router) · TypeScript · Tailwind CSS 4 · Prisma 7 (SQLite) · JWT (`jose`, cookie
httpOnly `sa7a_session`) · bcryptjs.
