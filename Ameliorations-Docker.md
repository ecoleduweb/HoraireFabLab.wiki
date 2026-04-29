# Proposition : Dockerisation du FabLab

## Résumé
Le but est de démontrer **l'avantage** d'utiliser docker, dans un but éducatif, pratique et cool.
---
## Documents de cette section
1. **[Comparaison avant/après](Ameliorations-Docker-Comparaison)** — Pourquoi le script actuel pose problème et comment Docker règle chacun des points.
2. **[Architecture proposée](Ameliorations-Docker-Architecture)** — Comment structurer les environnements local, dev et prod avec Docker.
3. **[Outils selon le rôle](Ameliorations-Docker-Outils)** — Docker Desktop pour les devs, Dockhand pour les DevOps.
4. **[Guide d'intégration](Ameliorations-Docker-Integration)** — Fichiers Docker prêts à intégrer dans le projet.
---
## Comparaison
| Critère | Avant (SSH) | Après (Docker) |
|---------|------------|----------------|
| Ressemblance local/prod |  Aucunement | Identique |
| Réglage de bug | Tannant | `docker compose` avec image précédente |