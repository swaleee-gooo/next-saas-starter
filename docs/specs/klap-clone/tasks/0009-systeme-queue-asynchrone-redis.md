# Task 2.4: Système de Queue Asynchrone Redis

## Description
Implémenter le système de queue avec Bull/Redis pour traitement asynchrone

## Critères d'Acceptation
- [ ] Configuration Redis avec persistance
- [ ] Queues séparées par type de job (transcribe, analyze, clip_generation)
- [ ] Priorité basée sur plan utilisateur (free < basic < pro)
- [ ] Workers avec concurrence configurable
- [ ] Dashboard de monitoring des queues

## Référence Requirements
Architecture de queue du document design

## Dépendances
- Redis installé
- Tâches précédentes complètes

## Tests
- Traitement concurrent
- Gestion des échecs

## Complexité
Élevée (3-4 jours)

## Phase
Phase 2: Pipeline de Traitement Vidéo (Semaines 3-5)