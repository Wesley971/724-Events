# 724 Events

Site vitrine d'une agence événementielle, livré avec des bugs. Ma mission, dans le cadre de la formation OpenClassrooms : les trouver et les corriger, tests à l'appui.

**[Voir le site en ligne](https://wesley971.github.io/P-10-724events/)**

![Accueil de 724 Events : carrousel des événements à la une](docs/screenshots/accueil.jpg)

## Ce que j'ai fait

- **Carrousel** : le carrousel affichait une slide vide, était trié dans le mauvais sens et ses points de pagination ne réagissaient pas. Corrigé.
- **Filtre par catégorie** : la liste des réalisations ne se filtrait pas. Le composant `Select` ne transmettait pas la valeur choisie.
- **Dates** : les mois étaient décalés d'un cran (`getMonth()` commence à 0).
- **Formulaire de contact** : le message de confirmation ne s'affichait jamais.
- **Pied de page** : la dernière prestation ne s'affichait pas, faute de donnée exposée par le contexte.
- **Tests** : chaque correction est vérifiée par les tests unitaires et d'intégration (Jest, React Testing Library). Les 46 tests passent.

![Section Nos réalisations avec le filtre par catégorie](docs/screenshots/realisations.jpg)

## Stack

React 18, Context API, SASS, Jest, React Testing Library.

## Lancer le projet

```bash
yarn install
yarn start   # http://localhost:3000
yarn test
```
