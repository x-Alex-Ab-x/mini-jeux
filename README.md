# 🎮 Mini-Jeux

**Mini-Jeux** est un site web personnel que j'ai imaginé, conçu et développé moi-même.

Les mini-jeux présents sur ce site sont principalement inspirés des projets que j'ai réalisés durant ma formation en **AEC – Programmeuse-analyste informatique**. J'ai repris ces réalisations, les adapter, les personnaliser et les réunir dans un projet reflétant ma vision d'un site web de "Mini-Jeux".

Ce que j'ai fait:

- la programmation des jeux
- la structure des pages
- le design des interfaces
- le choix des couleurs
- les animations
- la sélection et la mise en page de la musique sur la page d'accueil

## 🌐 Essayer le site

**[Accéder au site Mini-Jeux](https://x-alex-ab-x.github.io/mini-jeux/)**

Le site est accessible directement depuis un navigateur web, sans installation ni création de compte.

## 🕹️ Jeux et applications disponibles

| Jeu / Application            | Description                                                                                        | Accès                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **Trouve-Couleurs**          | Deviner une combinaison secrète de trois couleurs en cinq tentatives.                              | [Jouer](https://x-alex-ab-x.github.io/mini-jeux/jeux/trouve-couleurs.html)     |
| **Tic-Tac-Toe**              | Jouer à deux, saisir les noms des joueurs et suivre les scores.                                    | [Jouer](https://x-alex-ab-x.github.io/mini-jeux/jeux/tic-tac-toe.html)         |
| **Calculatrice**             | Effectuer des additions, soustractions, multiplications et divisions, avec validation des entrées. | [Utiliser](https://x-alex-ab-x.github.io/mini-jeux/jeux/calculatrice.html)     |
| **DanBreakoid**              | Jeu de casse-briques avec balle, raquette, score, vies, niveaux et bonus.                          | [Jouer](https://x-alex-ab-x.github.io/mini-jeux/jeux/danbreakoid.html)         |
| **Roche – Papier – Ciseaux** | Affronter l'ordinateur et conserver les scores dans le navigateur.                                 | [Jouer](https://x-alex-ab-x.github.io/mini-jeux/jeux/roche-papier-ciseau.html) |

## 🛠️ Langage web utilisées

| Technologie                    | Utilisation                                                               |
| ------------------------------ | ------------------------------------------------------------------------- |
| **HTML5**                      | Structure des pages et éléments interactifs.                              |
| **CSS3**                       | Mise en forme, couleurs, arrière-plans et animations visuelles.           |
| **JavaScript**                 | Logique des jeux, gestion des événements et interactions, sans framework. |
| **Canvas API**                 | Affichage et animation du jeu DanBreakoid.                                |
| **Web Storage (localStorage)** | Sauvegarde locale des scores.                                             |
| **Anime.js**                   | Bibliothèque externe utilisée pour une animation de DanBreakoid.          |
| **Git**                        | Gestion des versions du code source.                                      |
| **GitHub**                     | Hébergement et gestion du dépôt de code source.                           |
| **GitHub Pages**               | Publication et hébergement du site web.                                   |

### Description des dossiers et fichiers

- **index.html :** page d'accueil et accès aux différentes activités.
- **jeux/ :** pages HTML des jeux et applications.
- **css/ :** feuilles de style de la page d'accueil et des différentes activités.
- **js/ :** scripts JavaScript responsables de la logique des jeux, des interactions et du contrôle musical.
- **images/ :** ressources visuelles, illustrations et arrière-plans.
- **sound/ :** ressources audio utilisées sur le site.
- **lib/ :** bibliothèque d'animation externe.

Chaque jeu possède sa propre page HTML et sa propre feuille de style CSS. La logique JavaScript est séparée du contenu HTML afin de faciliter l'organisation et la maintenance du code.

Pour le jeu **DanBreakoid**, le code JavaScript est réparti dans plusieurs fichiers selon leurs responsabilités : la logique du jeu, les fonctions utilitaires et les animations.
