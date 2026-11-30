# Kasa — Application de location immobilière

## Présentation du projet

Ce projet a été réalisé dans le cadre de ma formation **Développeur Web chez OpenClassrooms**.

L'objectif était de développer l'interface front-end de **Kasa**, une plateforme de location de logements, en utilisant **React** et en respectant les maquettes Figma fournies.

Le back-end n'étant pas encore disponible, les informations des logements proviennent d'un fichier JSON local.

## Technologies utilisées

- **React** — Création de composants réutilisables et gestion des interactions.
- **React Router** — Navigation entre les pages et routes dynamiques.
- **JavaScript (JSX)** — Logique de l'application.
- **Sass / SCSS** — Organisation des styles et responsive design.
- **Vite** — Environnement de développement et génération du build.
- **Git / GitHub** — Gestion des versions du projet.

## Fonctionnalités développées

- Affichage des logements sous forme de cartes sur la page d'accueil.
- Navigation vers une fiche détaillée pour chaque logement.
- Galerie d'images avec navigation circulaire.
- Composant Collapse réutilisable pour afficher et masquer des informations.
- Affichage des équipements, des tags, des informations de l'hôte et des évaluations.
- Gestion des routes inexistantes et des identifiants de logements invalides avec une page 404.
- Interface responsive adaptée aux ordinateurs et aux mobiles.

## Installation et lancement

**1. Cloner le dépôt**

```bash
git clone (https://github.com/matrasit/kasa.git)
cd kasa
```

**2. Installer les dépendances**

```bash
npm install
```

**3. Lancer le serveur de développement**

```bash
npm run start
```

**4. Générer la version de production**

```bash
npm run build
```

## Compétences développées

Ce projet m'a permis de mettre en pratique plusieurs notions essentielles du développement front-end :

- Structurer une application React en pages, composants et layouts.
- Utiliser les props pour transmettre des données entre composants.
- Gérer les interactions avec le hook `useState`.
- Manipuler des données JSON avec les méthodes `.map()` et `.find()`.
- Configurer la navigation avec React Router et les routes dynamiques.
- Développer une interface responsive avec SCSS.
- Organiser et versionner mon travail avec Git et GitHub.

## Contexte

**Formation :** Développeur Web — OpenClassrooms

**Projet :** Kasa — Développement d'une application web avec React

**Statut :** Projet terminé et soutenance validée.
