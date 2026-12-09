# Mini-Projet (6h) — Application Web « Secret Santa »

## 1. Contexte & Objectif

À l'approche des fêtes de fin d'année, vous devez concevoir et développer une Single Page Application (SPA) ludique et interactive permettant d'organiser un **Secret Santa** (Père Noël Secret) entre amis ou collègues sur un seul appareil partagé (mode _Pass & Play_).

## 2. Contraintes Techniques

- **Framework :** React (initialisé avec **Vite**).
- **Styling (au choix) :** **StyleX** (architecture atomique, tokens/thèmes) **ou Tailwind CSS** (classes utilitaires, configuration du thème personnalisé).
- **Animations (au choix) :** **Motion** (`motion/react`), **GSAP** ou **Anime.js**. _Les transitions CSS simples ne suffisent pas : les animations clés doivent être pilotées par la librairie choisie._
- **Persistance (Bonus) :** Sauvegarde de la liste et du tirage dans le `localStorage` pour conserver la session en cas de rechargement de la page.
- **Responsive Design :** L'application doit être utilisable sur mobile et tablette (mode _Pass & Play_).

## 3. Cahier des Charges Fonctionnel

### Écran 1 : Accueil (Landing)

- Présentation du concept avec une identité visuelle soignée (ambiance festive, hivernale ou décalée).
- Animation d'entrée (éléments décoratifs, typographie, apparition du contenu).
- Bouton d'action principal (CTA) permettant d'accéder à la configuration du tirage.

### Écran 2 : Saisie des participants

- Champ d'ajout de prénom avec validation :
- Interdiction d'ajouter un champ vide.
- Interdiction des doublons (insensible à la casse : _"Lucas"_ = _"lucas"_).
- Validation possible via la touche `Entrée` ou un bouton dédié.

- Affichage dynamique de la liste des participants avec possibilité de **supprimer** un nom.
- Animations d'entrée et de sortie lors de l'ajout ou de la suppression d'un participant dans la liste.
- Blocage du lancement tant qu'il n'y a pas **au moins 3 participants**.

### Écran 3 : Tirage & Révélation des combinaisons

- **Algorithme de tirage :** Aucun participant ne peut s'offrir un cadeau à lui-même.
- **Parcours de révélation (Anti-Spoiler) :**
- L'application ne doit **jamais** afficher toutes les paires en clair simultanément par défaut.
- Chaque participant clique sur son nom, déclenche une animation de révélation (carte qui se retourne, enveloppe qui s'ouvre, machine à sous...) pour découvrir à qui il offre un cadeau, puis referme/valide son tour avant de passer l'appareil au suivant.

- **Vue Organisateur (Optionnelle / Protégée) :** Un bouton _"Voir le récapitulatif complet"_ protégé par une confirmation (modale _"Êtes-vous sûr ? Attention aux spoilers"_) permettant d'afficher toutes les combinaisons en cas d'oubli.

## 4. Livrables Attendus

**Dépôt Git** (sans `node_modules`) contenant le code source propre, structuré et commenté + Github Pages ou Vercel pour la démonstration en ligne.

## 5. Barème Indicatif (/20)

| Critère                             | Détails                                                                                                                                 | Points    |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| **Architecture React & Logique JS** | Découpage en composants, gestion des états, validation des formulaires, algorithme de tirage sans auto-attribution.                     | **6 pts** |
| **Intégration & Architecture CSS**  | Maîtrise de **StyleX** ou **Tailwind CSS**, design responsive (mobile-first conseillé pour le mode _Pass & Play_), cohérence graphique. | **5 pts** |
| **Animations & Micro-interactions** | Pertinence et fluidité des animations (transitions d'écrans, liste, révélation du tirage) via la lib choisie.                           | **5 pts** |
| **Expérience Utilisateur (UX)**     | Parcours anti-spoiler fonctionnel, clarté des retours utilisateurs (messages d'erreur, états vides).                                    | **4 pts** |

# Cadeau

[css-wrapped-2026](https://chrome.dev/css-wrapped-2026)
