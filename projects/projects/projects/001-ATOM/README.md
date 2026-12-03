# 001-ATOM
### Laboratoire de matière programmable en pixels

> Un environnement 2D programmable permettant de créer des entités en pixels, de définir leurs comportements et d'explorer leurs interactions à travers des simulations.

**001-ATOM** est un projet logiciel expérimental consacré à la création d'environnements programmables en 2D. Il vise à fournir un espace de travail dans lequel les utilisateurs peuvent concevoir leurs propres entités, définir leurs propriétés, programmer leurs comportements à l'aide d'un langage spécialisé appelé **ATOM Script**, puis observer leurs interactions dans un monde simulé.

Le projet réunit plusieurs domaines : le pixel art, la conception de langages de programmation, la vie artificielle et la simulation en temps réel.

---

## Présentation

Les simulations traditionnelles proposent souvent des objets et des comportements prédéfinis. 001-ATOM adopte une approche plus personnalisable : l'utilisateur conçoit ses propres entités et définit les règles qui déterminent leur comportement.

L'objectif est de construire un laboratoire de simulation modulaire dans lequel des règles simples peuvent produire des comportements complexes et intéressants.

### Concept fondamental

**Créer → Programmer → Simuler → Observer**

1. Créer des formes personnalisées en pixels.
2. Définir des entités et leurs propriétés.
3. Programmer leurs comportements avec ATOM Script.
4. Exécuter des simulations dans un environnement 2D.
5. Observer les interactions et analyser les résultats.

---

## Fonctionnalités

### 1. Shape Studio — Éditeur de formes

Un éditeur graphique permettant de concevoir des formes personnalisées à partir d'une grille de pixels.

Fonctionnalités prévues :
- Dessin et suppression de pixels.
- Palette de couleurs.
- Édition sur une grille.
- Zoom et navigation.
- Rotation et symétrie.
- Annulation et rétablissement.
- Importation et exportation des formes.

### 2. Entity Designer — Concepteur d'entités

Créer des entités à partir de formes personnalisées et configurer leurs caractéristiques.

Exemples de propriétés configurables :
- Énergie.
- Santé.
- Vitesse.
- Masse.
- Âge.
- Durée de vie.
- État initial.

### 3. ATOM Script — Langage de programmation

Un langage spécialisé (DSL) conçu pour décrire les entités, leurs conditions, leurs interactions et leurs comportements dans une simulation.

Exemple :

```text
PROJECT "First Experiment"

ENTITY BLUE {
    SHAPE "blue.shape"
    ENERGY 100
    SPEED 2
    HEALTH 50
}

ENTITY RED {
    SHAPE "red.shape"
    ENERGY 80
    SPEED 1
    HEALTH 70
}

RULE BLUE_ESCAPE {
    FOR BLUE
    WHEN NEAR(RED, 5)
    THEN MOVE_AWAY(RED)
}

RULE RED_HUNT {
    FOR RED
    WHEN NEAR(BLUE, 8)
    THEN MOVE_TOWARD(BLUE)
}

SIMULATION {
    WORLD 800 600
    SPAWN BLUE 100
    SPAWN RED 50
    RUN
}
```

ATOM Script est conçu pour disposer de sa propre chaîne de traitement du langage, comprenant :

- Analyse lexicale.
- Analyse syntaxique.
- Arbre syntaxique abstrait (AST).
- Validation sémantique.
- Interprétation et exécution.

La syntaxe présentée est un exemple de conception et pourra évoluer pendant le développement.

### 4. Simulation Engine — Moteur de simulation

Le moteur est chargé de mettre à jour le monde simulé et de gérer les interactions entre les entités.

Fonctionnalités prévues :
- Déplacement des entités.
- Détection des collisions.
- Détection de proximité.
- Gestion de l'énergie.
- Interactions entre entités.
- Reproduction.
- Transformation.
- Gestion du cycle de vie.

### 5. Simulation Lab — Laboratoire de simulation

Un environnement interactif permettant d'observer et de contrôler les simulations.

Fonctionnalités prévues :
- Démarrer et mettre en pause.
- Reprendre et réinitialiser.
- Exécuter un seul cycle de simulation.
- Ajuster la vitesse.
- Inspecter les entités.
- Naviguer dans le monde.
- Consulter les statistiques en temps réel.

### 6. Analytics — Analyse des simulations

Des outils destinés à étudier le comportement des simulations.

Indicateurs envisagés :
- Population totale.
- Population par type d'entité.
- Énergie moyenne.
- Nombre de naissances et de morts.
- Évolution de la population.
- Taux de survie.
- Nombre de cycles exécutés.

### 7. Experiment Management — Gestion des expériences

Enregistrer, charger, organiser et exporter les projets de simulation.

Fonctionnalités prévues :
- Création de projets.
- Sauvegarde locale.
- Importation et exportation JSON.
- Duplication des expériences.
- Gestion des configurations.
- Reproductibilité des simulations grâce aux graines aléatoires.

---

## Architecture

001-ATOM repose sur une architecture modulaire afin de faciliter la maintenance et l'évolution de l'application.

```text
001-ATOM
│
├── Interface Studio
│   ├── Tableau de bord
│   ├── Shape Studio
│   ├── Entity Designer
│   └── Éditeur de scripts
│
├── Langage ATOM
│   ├── Lexer
│   ├── Parser
│   ├── AST
│   ├── Analyseur sémantique
│   └── Interpréteur
│
├── Moteur de simulation
│   ├── Gestion du monde
│   ├── Système d'entités
│   ├── Moteur de règles
│   ├── Système d'interactions
│   └── Boucle de simulation
│
├── Moteur de rendu
│   ├── Rendu Canvas
│   └── Rendu des pixels
│
├── Analyse des données
│
└── Gestion des projets
```

La logique de simulation et le rendu graphique sont conçus pour rester indépendants. Cela permettra d'améliorer le moteur de simulation sans devoir modifier inutilement l'interface.

---

## Technologies utilisées

| Technologie | Utilisation |
|---|---|
| TypeScript | Logique principale et moteur de simulation |
| React | Interface utilisateur |
| HTML Canvas 2D | Rendu graphique en pixels |
| ImageData | Manipulation optimisée des pixels |
| Web Workers | Calculs en arrière-plan si nécessaire |
| JSON | Sérialisation des projets |
| Vite | Environnement de développement |
| Vitest | Tests automatisés |
| Git et GitHub | Gestion du code source |

La première version privilégie le rendu 2D et les calculs légers plutôt que l'utilisation obligatoire d'un moteur graphique 3D.

---

## Installation

### Prérequis

L'environnement de développement devra disposer de :

- Node.js (version LTS recommandée).
- npm.
- Git.

### Récupération du projet

```bash
git clone https://github.com/VOTRE_IDENTIFIANT/001-ATOM.git
```

Accéder au dossier :

```bash
cd 001-ATOM
```

Installer les dépendances :

```bash
npm install
```

Démarrer le serveur de développement :

```bash
npm run dev
```

Ouvrir ensuite l'adresse locale affichée dans le terminal.

**Remarque :** ces commandes décrivent le fonctionnement de développement prévu. Elles seront pleinement utilisables une fois la configuration et le code de l'application mis en place.

---

## Structure du projet

Organisation prévisionnelle du code source :

```text
001-ATOM/
│
├── public/
├── src/
│   ├── app/
│   ├── editor/
│   │   ├── shape-editor/
│   │   ├── entity-editor/
│   │   └── script-editor/
│   │
│   ├── language/
│   │   ├── lexer/
│   │   ├── parser/
│   │   ├── ast/
│   │   ├── semantic/
│   │   └── interpreter/
│   │
│   ├── engine/
│   │   ├── world/
│   │   ├── entities/
│   │   ├── rules/
│   │   └── simulation/
│   │
│   ├── renderer/
│   ├── analytics/
│   ├── projects/
│   ├── workers/
│   └── utils/
│
├── tests/
├── examples/
├── docs/
├── README.md
├── package.json
└── vite.config.ts
```

---

## Feuille de route

001-ATOM sera développé progressivement.

- [ ] Mise en place des fondations et de l'architecture.
- [ ] Création du monde de simulation avec Canvas.
- [ ] Développement du Shape Studio.
- [ ] Développement de l'Entity Designer.
- [ ] Déplacement des entités.
- [ ] Systèmes de collision et de proximité.
- [ ] Spécification du langage ATOM Script.
- [ ] Implémentation du lexer et du parser.
- [ ] Construction de l'AST et validation sémantique.
- [ ] Développement de l'interpréteur ATOM Script.
- [ ] Interactions entre entités pilotées par les règles.
- [ ] Contrôles de simulation.
- [ ] Statistiques et analyses.
- [ ] Sauvegarde et chargement des projets.
- [ ] Optimisation des performances.
- [ ] Tests automatisés.
- [ ] Documentation et publication.

---

## Principes de conception

Le développement de 001-ATOM repose sur plusieurs principes fondamentaux.

**Modularité** — chaque système doit avoir une responsabilité clairement définie.

**Performance** — les calculs de simulation doivent être efficaces et séparés du rendu graphique.

**Extensibilité** — l'ajout de nouvelles propriétés, règles et comportements ne doit pas nécessiter une refonte complète de l'application.

**Reproductibilité** — les configurations et les graines aléatoires doivent permettre de reproduire les expériences lorsque cela est possible.

**Sécurité** — ATOM Script doit uniquement exécuter les instructions autorisées et ne doit pas permettre une exécution arbitraire au niveau du système.

**Transparence** — les règles de simulation doivent être compréhensibles, observables et documentées.

---

## Inspirations et fondements scientifiques

001-ATOM s'inspire de plusieurs domaines informatiques et scientifiques :

- Automates cellulaires.
- Vie artificielle.
- Modélisation à base d'agents.
- Systèmes émergents.
- Matière programmable.
- Langages de programmation spécialisés.

Le projet constitue une implémentation indépendante et une exploration de ces concepts. Il ne prétend pas inventer les automates cellulaires, la vie artificielle ou les simulations programmables.

Son objectif est de réunir la création d'entités personnalisées en pixels, un langage de programmation spécialisé et un environnement interactif de simulation.

---

## État du projet

**Statut : En développement**

001-ATOM est actuellement en phase de conception et de développement.

Les fonctionnalités présentées dans ce document constituent les objectifs du projet et ne doivent pas être considérées comme déjà opérationnelles.

---

## Contributions

Les suggestions, contributions et discussions techniques sont les bienvenues à mesure que le projet évolue.

Les domaines de contribution possibles comprennent :

- Algorithmes de simulation.
- Conception de langages de programmation.
- Optimisation du rendu.
- Interface utilisateur.
- Tests et documentation.

Pour toute modification importante, il est recommandé d'ouvrir une discussion avant de soumettre une demande de fusion (*Pull Request*).

---

## Licence

La licence du projet reste à définir.

Un fichier de licence sera ajouté avant la distribution publique afin de préciser les conditions d'utilisation, de modification et de redistribution du code source.

---

## Auteur

**001-ATOM** — Projet indépendant de conception et de développement logiciel.

*Explorer l'intersection entre langages de programmation, systèmes en pixels et vie artificielle.*

---

**Crée tes entités. Définis leurs règles. Observe ce qui émerge.**
