# Web Performance Optimization — exercice pédagogique

[![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Symfony](https://img.shields.io/badge/Symfony-7-black?logo=symfony)](https://symfony.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## À propos

Ce dépôt est un **fork pédagogique** d'un exercice consacré à l'analyse et à l'optimisation des performances d'une application web PHP/Symfony.

Le projet d'origine est disponible dans le dépôt de son auteur : [deozza/optimisation-performances-web-course-controle-1-EEMI-2025](https://github.com/deozza/optimisation-performances-web-course-controle-1-EEMI-2025).

Je conserve cette attribution afin de distinguer clairement le travail de départ de mes éventuelles contributions personnelles.

## Objectif de l'exercice

Analyser les performances d'une page web, formuler des hypothèses, mesurer les problèmes, proposer des corrections et comparer les résultats avant/après.

## Environnement technique du projet

- PHP
- Symfony 7
- PostgreSQL
- Docker / Docker Compose
- Tailwind CSS

## Démarrage

Prérequis : Docker Engine, Docker Compose et psql.

```bash
git clone https://github.com/Yvi-Beks/optimization-php.git
cd optimization-php
docker compose up -d --build
docker compose exec optimization-php composer install
docker compose exec optimization-php bin/console d:d:c
psql postgres://postgres:password@localhost/guitareboissieres -f app/var/db.sql
docker compose exec optimization-php php -S 0.0.0.0:8000 -t public/
```

L'application de l'exercice est prévue sur http://127.0.0.1:8888/carousel.

## Mes contributions

Cette section doit être complétée au fur et à mesure des travaux personnels réellement effectués.

| Contribution | État | Preuve |
|---|---|---|
| Analyse initiale des performances | À documenter | Rapport à ajouter |
| Mesures avant/après | À réaliser | Résultats Lighthouse / profiler |
| Corrections de performance | À documenter | Commits personnels |
| Tests de non-régression | À réaliser | Tests automatisés |

## Méthode d'analyse envisagée

1. Établir une mesure de référence reproductible.
2. Identifier les goulots d'étranglement côté navigateur, serveur et base de données.
3. Prioriser les corrections selon leur impact mesuré.
4. Comparer les résultats dans les mêmes conditions.
5. Documenter les compromis et les pistes d'amélioration.

## Transparence

Ce dépôt ne doit pas être interprété comme un projet entièrement créé de zéro par moi. Les contributions personnelles seront identifiées par les commits, les rapports et la documentation ajoutés ici.
