# Rapport · Projet TP dirigé LocaPro

**Étudiant :** mattlsl

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités ; 82.1 % de cases vides sur 18 colonnes ; 3 jointures pour 3 critères (3.425 ms en EAV contre 2.367 ms) | Le problème n'est pas la vitesse mais le rangement : la table large est presque vide, et en EAV chaque critère ajoute une jointure | MongoDB : chaque équipement est un document avec seulement ses propres attributs |
| 2 | MongoDB | | | |
| 3 | Redis | | | |
| 4 | Cassandra | | | |
| 5 | Neo4j | | | |
| 6 | pgvector | | | |
| 7 | Assemblage | | | |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : PC Windows avec WSL Ubuntu, 7,6 Go pour Docker, 50 clients simultanés, navigateur ouvert.

## Expériences

### Étape 1 · recherche EAV avec 1 à 4 critères
Temps médians : 3.319 ms (1 critère), 2.329 ms (2), 3.198 ms (3) et 1.454 ms (4), pour 1019, 720, 527 et 120 résultats.
Le temps n'augmente pas régulièrement avec le nombre de critères. Chaque critère ajoute une jointure, mais il filtre aussi : il reste moins de lignes à traiter et à renvoyer. La hausse au 3e critère vient sans doute de la conversion `valeur::int`, car en EAV toutes les valeurs sont stockées en texte. La limite de l'EAV est donc surtout une requête de plus en plus longue à écrire.

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
