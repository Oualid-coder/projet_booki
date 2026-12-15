# Booki

Intégration HTML/CSS de la page d'accueil de Booki, un site de recherche d'hébergements et d'activités de vacances. La page est entièrement statique.

## Contenu de la page

- En-tête : logo et navigation par ancres (Hébergements, Activités).
- Formulaire de recherche d'une ville et liste de filtres (Économique, Familial, Romantique, Animaux autorisés).
- Section « Hébergements à Marseille » : cartes avec photo, nom, prix par nuit et note en étoiles.
- Encart « Les plus populaires ».
- Section « Activités à Marseille » : vignettes avec légende.
- Pied de page en trois colonnes de liens.

Le formulaire et les liens des cartes sont des éléments de maquette.

## Stack

- HTML5
- CSS3 : mise en page en Flexbox, adaptation aux écrans par media queries (`max-width` : 2185 px, 1748 px, 992 px, 768 px)
- [normalize.css](https://necolas.github.io/normalize.css/) v8.0.1, inclus dans le dépôt
- Icônes Font Awesome, chargées par un script externe (connexion Internet nécessaire pour les afficher)

## Architecture

```
.
├── index.html              # Page unique
├── css/
│   ├── normalize.css       # Remise à zéro des styles navigateur
│   └── style.css           # Styles du site et media queries
└── assets/
    └── images/
        ├── logo/           # Logo Booki
        ├── hebergements/   # Photos, déclinées en small / medium / large / xlarge
        └── activites/      # Photos, déclinées en small / medium / large / xlarge
```

## Installation

Aucune dépendance à installer, aucune étape de compilation.

```bash
git clone https://github.com/Oualid-coder/projet_booki.git
cd projet_booki
```

## Lancement

Ouvrir `index.html` dans un navigateur.
