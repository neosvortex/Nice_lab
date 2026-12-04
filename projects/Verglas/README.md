# VERGLAS

### Agent IA d'administration Linux contrôlée

VERGLAS est un projet expérimental visant à concevoir un agent intelligent capable d'assister l'administration de systèmes Linux tout en maintenant un contrôle strict sur les opérations exécutées.

Le projet repose sur une architecture séparant les capacités de raisonnement de l'intelligence artificielle des mécanismes de contrôle, d'autorisation et d'exécution du système.

## Objectif

Explorer une approche de l'administration système assistée par l'intelligence artificielle dans laquelle les opérations sont encadrées par des politiques de sécurité et des mécanismes de validation humaine.

## Principes architecturaux

- **Séparation des responsabilités :** aucune exécution directe de commandes shell par le modèle.
- **Contrôle des opérations :** les actions sensibles nécessitent une validation explicite.
- **Protection des secrets :** gestion locale et chiffrée des informations sensibles.
- **Vérification des résultats :** les opérations doivent être contrôlées après leur exécution.
- **Supervision humaine :** l'utilisateur conserve le contrôle des actions importantes.

## Technologies et approche

Le projet utilise Python, des services d'intelligence artificielle accessibles par API et des mécanismes d'administration système Linux.

## État du projet

Projet expérimental en cours de développement.

Certaines fonctionnalités peuvent présenter des limitations ou nécessiter des améliorations. La fiabilité, la sécurité et la cohérence des opérations constituent des axes de développement importants.

## Accéder au projet

**Code source :** [[Lien vers le dépôt VERGLAS](https://github.com/neosvortex/Verglas)]

**Documentation :** disponible dans le dépôt individuel du projet.

---

*L'intelligence artificielle assiste. Le système contrôle. L'humain décide.*
