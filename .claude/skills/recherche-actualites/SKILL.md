---
name: recherche-actualites
description: Recherche et synthèse d'actualités filtrées selon le contexte personnel de l'utilisateur. Utilisée automatiquement avec /morning ou quand l'utilisateur demande les actualités du jour.
---

# Skill : Recherche d'Actualités Contextualisées

Cette skill effectue une veille intelligente des actualités, filtrée selon le contexte personnel de l'utilisateur.

## Déclenchement

Cette skill s'active quand :
- L'utilisateur lance la commande `/morning`
- L'utilisateur demande "les actualités du jour", "fais-moi un point sur les news", "quoi de neuf aujourd'hui", ou toute formulation similaire

## Étapes

### 1. Charger le contexte utilisateur

Lis `context/CONTEXT.md` pour extraire :
- Les projets en cours
- Les objectifs actuels
- Les outils et technologies utilisés
- Le secteur d'activité / domaine

### 2. Construire les requêtes de recherche

À partir du contexte, construis des requêtes de recherche ciblées. Exemples :
- Si l'utilisateur travaille sur un site e-commerce beauté : chercher "actualités e-commerce beauté", "tendances cosmétiques"
- Si l'utilisateur vend des bijoux en corail : chercher "bijoux corail tendances", "artisanat bijoux actualités"
- Si l'utilisateur utilise Shopify : chercher "Shopify actualités", "Shopify nouvelles fonctionnalités"
- Adapter les requêtes aux projets et objectifs spécifiques

Utilise l'outil WebSearch pour effectuer les recherches. Fais entre 2 et 4 recherches différentes pour couvrir les différents aspects du contexte.

### 3. Filtrer et classer

Parmi tous les résultats :
- **Garder** : les actualités directement liées aux projets, objectifs ou domaine de l'utilisateur
- **Garder** : les tendances qui pourraient impacter ses activités
- **Ignorer** : les actualités génériques sans lien avec son contexte
- **Ignorer** : les contenus promotionnels ou sans valeur informationnelle

Classer par pertinence (du plus au moins pertinent pour l'utilisateur).

### 4. Présenter les résultats

Format de sortie :
- Maximum 5 actualités
- Pour chaque actualité : titre, résumé en une phrase, lien entre cette actualité et le contexte de l'utilisateur
- Ton : informatif, direct, sans fioriture

### 5. Cas où le contexte est vide

Si `context/CONTEXT.md` contient encore des champs [À remplir] ou est insuffisant :
- Signaler à l'utilisateur que la veille ne peut pas être personnalisée
- Proposer de remplir le contexte via `/update`
- En attendant, proposer une veille générale basée sur le contenu du workspace (e-commerce, beauté, bijoux)
