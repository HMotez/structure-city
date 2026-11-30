<div align="center">

# 🏙️ Structure City

**Sept petites histoires pour comprendre les sept patrons de structure du GoF.**

[![Jouer en ligne](https://img.shields.io/badge/Jouer_en_ligne-ff3b5c?style=for-the-badge&logo=vercel&logoColor=white)](https://structure-city-eight.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Sans framework](https://img.shields.io/badge/framework-aucun-2ee6a0)

![Les sept quartiers de Structure City](docs/quartiers.png)

</div>

## À propos

Structure City est un jeu narratif et pédagogique, en français, qui tourne dans le navigateur. Chaque quartier de la ville a un problème du quotidien : une prise qui ne rentre pas, un client perdu, un menu interminable. À chaque fois, une idée simple le règle, et cette idée est un **patron de structure**.

Le jeu s'adresse aux étudiants en génie logiciel et à toute personne qui découvre les design patterns. Aucune connaissance préalable n'est nécessaire.

## Le parcours

> Introduction → Les quartiers → Chapitres 1 à 7 → Récapitulatif

| # | Patron | Histoire | Idée clé |
|:-:|--------|----------|----------|
| 1 | **Adapter** | Le chargeur de voyage | Faire travailler ensemble deux choses incompatibles, sans les modifier |
| 2 | **Facade** | Le serveur du restaurant | Offrir une seule porte d'entrée simple vers un ensemble compliqué |
| 3 | **Decorator** | Le café sur mesure | Ajouter des options en enveloppant l'objet, couche après couche |
| 4 | **Proxy** | La secrétaire du directeur | Placer un intermédiaire devant l'objet réel pour le protéger |
| 5 | **Composite** | Les cartons du déménagement | Traiter de la même façon un élément seul et un groupe |
| 6 | **Bridge** | Les télécommandes | Séparer deux familles qui évoluent chacune de leur côté |
| 7 | **Flyweight** | La forêt du jeu vidéo | Partager ce qui est identique entre des milliers d'objets |

Chaque chapitre se déroule en trois étapes :

1. **Le problème** : une scène animée présente la situation.
2. **La solution** : la scène se transforme quand le patron est appliqué.
3. **Le schéma** : la structure se dessine, avec l'idée à retenir, un exemple logiciel et une transition vers le chapitre suivant.

| La solution | Le schéma |
|:-:|:-:|
| ![Chapitre Facade, étape solution](docs/chapitre.png) | ![Chapitre Composite, étape schéma](docs/schema.png) |

## Fonctionnalités

- Scènes et schémas animés, dessinés en SVG
- Barre de parcours avec les chapitres déjà vus
- Une adresse par page (`#facade/2`), compatible avec les boutons Précédent et Suivant du navigateur
- Interface adaptée à l'ordinateur et au mobile
- Navigation au clavier, plein écran et sons désactivables
- Animations réduites si le système le demande (`prefers-reduced-motion`)

## Commandes

| Action | Clavier | Souris ou tactile |
|--------|---------|-------------------|
| Avancer | `→` (ou `Espace` dans un chapitre) | Bouton principal |
| Revenir | `←` | Bouton de retour |
| Afficher tout le texte | – | Clic sur la bulle |
| Changer de page | – | Barre de parcours en haut |

## Lancer en local

Aucune installation ni compilation :

```bash
git clone https://github.com/HMotez/structure-city.git
cd structure-city
```

Ouvrez ensuite `index.html` dans un navigateur. Une connexion Internet sert uniquement à charger les polices Google Fonts.

## Déployer sur Vercel

```bash
npx vercel --prod
```

Ou importez le dépôt sur [vercel.com/new](https://vercel.com/new) avec le preset **Other**, sans commande de build.

## Structure du projet

```text
structure-city/
├── index.html     # le jeu complet : styles, scènes, histoires et navigation
├── vercel.json    # configuration du déploiement
├── docs/          # captures d'écran du README
└── README.md
```

## Technologies

HTML, CSS et JavaScript natifs, SVG, Web Audio API. Hébergement sur Vercel.

## Auteur

**Moetez Hamzaoui** · [@HMotez](https://github.com/HMotez)
