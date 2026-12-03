---
title: Limites connues
description: Ce que les générateurs, les modules, les contrôles et la couche IA de daroms ne font pas encore, ce qui n'est pas mesuré, et quoi faire dans chaque cas.
---

daroms accélère une app classique (comptes, listes, détails, formulaires, abonnement, chat IA) et la garde dans un cadre vérifié. Cette page dit où ce cadre s'arrête, pour décider en connaissance de cause. Elle est mise à jour à chaque version.

## Générateurs

| Générateur | Ce qu'il produit | Ce qu'il ne fait pas | Quoi faire |
|---|---|---|---|
| `g screen` | un écran mince, ses 4 états (`QueryView` ou `List`), ses clés FR et EN, un test | une mise en page sur mesure (tableau de bord dense, éditeur, carte interactive, graphique avancé) | partir de l'écran généré et le composer avec le catalogue ; voir [Interfaces sur mesure](#interfaces-sur-mesure) |
| `g table` | migration, RLS « chaque utilisateur ne voit que ses lignes », schéma zod, `api.ts` avec TanStack Query | relations entre tables, partage entre utilisateurs, lecture publique, rôles (admin, équipe), multi-tenant | migration écrite à la main d'après les recettes de [Données et sécurité](/explications/donnees-et-securite/), puis tester les règles avec plusieurs comptes |
| `g table --local` | la même API sur l'appareil (MMKV), sans compte | synchronisation avec le cloud, résolution de conflits, multi-appareil ; passer à Supabase ne migre pas les données déjà sur l'appareil | rester local pour une app sans compte ; pour l'hors ligne synchronisé, il n'y a pas encore de moteur dans le cœur |
| `g feature` | le dossier d'une fonctionnalité | la logique métier | à écrire, test d'abord pour une logique nouvelle |

## Modules

- **Expo Go** : `payments` et `push` demandent un build de développement (`bun daroms build development`) ; dans Expo Go, ils sont limités.
- **Backend** : Supabase seulement. Un backend existant (API REST, Firebase) s'appelle depuis `features/<x>/api.ts` avec TanStack Query et zod, sans les générateurs de tables ni la RLS.
- **Edge Functions** (`ai-chat`, suppression de compte) : déployées par vous ; leurs limites (quota de messages, authentification) sont dans le code du module, à relire avant la production.

## Interfaces sur mesure

Les hooks refusent les bibliothèques d'interface tierces (react-native-paper, native-base, jeux d'icônes autres que Lucide), pas les composants de l'app. Un composant propre à l'app se range dans `src/features/<x>/components/`, construit avec les primitives Tamagui et les tokens. Pour une bibliothèque native spécialisée (graphiques Skia, éditeur riche, carte avancée), il n'existe pas encore de voie documentée : l'isoler dans un composant de l'app et noter l'exception dans `app.spec.md`.

## Ce qui n'est pas mesuré

- **Performances** : aucun chiffre publié pour le démarrage à froid, la mémoire, la taille de l'app, la fluidité des listes longues ou un Android d'entrée de gamme. Les composants suivent les bonnes pratiques (FlashList, expo-image, Reanimated), sans preuve chiffrée.
- **Rendu natif** : `daroms shot` et les mesures de goût passent par la version web de l'app. Un écart de rendu iOS ou Android reste possible ; vérifier sur un téléphone (Expo Go ou build).
- **Tests de bout en bout** : les flows Maestro (`bun daroms e2e`) existent mais ne tournent pas en intégration continue.
- **Couche IA** : l'apport des hooks et du pilote n'a pas été mesuré en comparant la même app avec et sans eux.

## Couche IA

- **Conçue pour Claude Code** : hooks, skills, sous-agents et pilote reposent sur ses mécanismes. Un autre agent (Cursor, Copilot, Codex) peut lire les règles en Markdown et utiliser la CLI, sans les verrous ni le pilote.
- **Garde-fous, pas barrière** : les hooks arrêtent un agent qui se trompe (couleur en dur, `core/` modifié, push sur `main`, paquet inventé). Un script écrit pour les contourner ne serait pas arrêté. La protection de `main` côté serveur se règle sur GitHub.
- **Juge** : la grille de `daroms-designer` est un avis de modèle, ancré mais subjectif ; les mesures de `daroms shot` sont des comptes, pas un jugement.

## Design

- **Illustrations** : 10 scènes intégrées, aux couleurs de chaque marque ; d'une app à l'autre, les compositions se ressemblent. `daroms art` génère des images propres à l'app avec votre clé (OpenAI ou Recraft) ; l'appel aux API n'a pas encore été vérifié en conditions réelles.
- **Directions** : 4 (`clean`, `editorial`, `soft`, `vivid`). Une identité très particulière demande des composants de l'app en plus.

## Délais

Une app classique peut aller de l'idée au build de test en peu de temps. Une app prête pour des milliers d'utilisateurs demande en plus : tests sur appareils, revue de sécurité des règles et des fonctions, bêta externe, et le temps de revue des stores (souvent 1 à 3 jours chez Apple, 14 jours de test fermé chez Google pour un compte personnel récent).
