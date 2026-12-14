# Curling en 3D

Projet de Licence 2 Informatique-Électronique (module Info3B), 2025-2026.

Un jeu de curling en 3D qui tourne directement dans le navigateur : une mène complète avec cinq lancers par équipe, construite avec **Three.js**.

![Visée](captures/curling-visee.jpg)

## Fonctionnalités
- Pierres construites par surfaces de révolution, raccordées sans cassure (continuité G1)
- Balai modélisé à partir de formes simples combinées
- Tir droit ou courbe, calculé avec des courbes de Bézier
- Menu de tir interactif, collisions entre pierres et score en direct

## Lancer le projet
Les modules JavaScript doivent être servis par un petit serveur local :
```
python -m http.server
```
puis ouvrir http://localhost:8000/html/index.html

**Technologies :** JavaScript, Three.js, lil-gui, HTML, CSS

## Droits

© 2026 Sophia Mounoki. Tous droits réservés.
Ce code est publié pour présenter mon travail. Il ne peut pas être copié ni réutilisé sans mon accord.
