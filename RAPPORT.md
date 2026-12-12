# Rapport · Projet TP dirigé LocaPro

**Étudiant :** mattlsl

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base | Mesure obtenue | Limite constatée | Pourquoi passer à la suivante |
| --- | --- | --- | --- | --- |
| 1 | PostgreSQL | 10 locations confirmées pour 10 unités ; 82.1 % de cases vides sur 18 colonnes ; 3 jointures pour 3 critères (3.425 ms en EAV contre 2.367 ms) | Le problème n'est pas la vitesse mais le rangement : la table large est presque vide, et en EAV chaque critère ajoute une jointure | MongoDB : chaque équipement est un document avec seulement ses propres attributs |
| 2 | MongoDB | location naïve : 35 locations pour 10 unités, atomique : 10 ; p95 d'une fiche de 0.526 ms (1 client) à 2.393 ms (16 clients), 11410 lectures par seconde | La latence monte avec la charge : les mêmes fiches sont relues sans cesse alors qu'elles ne changent pas | Redis : il garde les fiches en mémoire, répond plus vite et efface seul les paniers grâce à l'expiration |
| 3 | Redis | fiche à 16 clients : p95 de 2.788 ms (MongoDB) contre 1.514 ms (cache), débit de 9859 contre 19110 par seconde ; tarif périmé 10.0 s ; 38 octets par événement, soit 413 Go par an | Tout doit tenir en mémoire sur une machine, et le cache peut afficher un tarif périmé | Cassandra : elle écrit sur disque et répartit l'historique sur plusieurs machines, avec des copies |
| 4 | Cassandra | 2793 écritures par seconde ; 20 dernières pages en 2.804 ms ; requête hors clé 87.185 ms avec ALLOW FILTERING ; avec un nœud arrêté, ONE et QUORUM répondent, ALL échoue | Une table ne sert qu'une requête et il n'y a pas de jointure | Neo4j : il suit directement les liens entre clients et équipements |
| 5 | Neo4j | recommandation à 2 sauts : 5.512 ms en Cypher contre 54.804 ms en SQL ; à 3 sauts : 31.497 ms contre 1546.669 ms ; 337 équipements pour la terrasse introuvables par le nom | Le graphe ne trouve que ce qui est relié ou nommé, pas le sens d'une demande | pgvector : chercher par le sens, même sans mot commun |
| 6 | pgvector | rappel@10 de 0.838 avec ef_search = 320 ; MRR sur les intentions : mots 0.62, sens 0.64, fusion 0.88 ; MRR sur les références : mots 1.0, sens 0.0 | Le sens rate les références exactes et l'index est approché | Assemblage : aucune base ne fait tout, il faut les faire travailler ensemble |
| 7 | Assemblage | location sur quatre bases : 51.765 ms (directe), 48.28 ms (fiable) ; panne du graphe : directe 7 erreurs sur 20 et 24 incohérences, fiable 0 erreur, 36 incohérences puis 0 après 303.3 ms de rattrapage | Aucune transaction ne couvre quatre bases : elles ne sont d'accord qu'à terme | PostgreSQL fait foi et les autres bases sont mises à jour à partir de la boîte d'envoi |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) : PC Windows avec WSL Ubuntu, 7,6 Go pour Docker, 50 clients simultanés, navigateur ouvert.

## Expériences

### Étape 1 · recherche EAV avec 1 à 4 critères
Temps médians : 3.319 ms (1 critère), 2.329 ms (2), 3.198 ms (3) et 1.454 ms (4), pour 1019, 720, 527 et 120 résultats.
Le temps n'augmente pas régulièrement avec le nombre de critères. Chaque critère ajoute une jointure, mais il filtre aussi : il reste moins de lignes à traiter et à renvoyer. La hausse au 3e critère vient sans doute de la conversion `valeur::int`, car en EAV toutes les valeurs sont stockées en texte. La limite de l'EAV est donc surtout une requête de plus en plus longue à écrire.

### Étape 2 · charge de 1 à 32 clients
p95 : 0.977 ms (1 client), 0.682 (2), 0.984 (4), 1.496 (8), 2.919 (16), 5.319 (32).
Débit par seconde : 2120, 4177, 6143, 8179, 9480, 10739.
Le p95 reste proche de 1 ms jusqu'à 4 clients, puis dépasse le double de sa valeur à 1 client à partir de 16 clients. En même temps le débit n'augmente presque plus : de 16 à 32 clients il gagne peu, alors que le p95 passe de 2.919 à 5.319 ms. La machine sature, sans doute le processeur, partagé entre MongoDB et les clients : les requêtes attendent leur tour.

### Étape 3 · durée du cache et tarif périmé
Tarif périmé : 2.0 s (cache de 2 s), 5.0 s (5 s), 10.0 s (10 s) et 29.6 s (30 s).
Le tarif reste périmé à peu près aussi longtemps que la durée du cache. Je choisirais 10 secondes pour les tarifs de LocaPro. Le compromis : un cache court donne un tarif plus juste, mais il expire plus souvent, donc il y a plus de lectures dans MongoDB ; un cache long soulage MongoDB mais affiche l'ancien prix plus longtemps.

### Étape 4 · une seconde table pour « qui a consulté l'équipement 7 »
Avec ALLOW FILTERING : 87.185 ms. Avec la table consultations_par_equipement : 2.162 ms. Débit d'écriture dans la seconde table : 3051 événements par seconde.
La requête est environ 40 fois plus rapide, car elle lit une seule partition au lieu de toute la table. Le prix : chaque consultation est écrite deux fois (une par table), donc plus d'espace disque et plus d'écritures, et l'application doit garder les deux tables cohérentes.

### Étape 5 · équipement très loué et peu loué
Très loué (27 clients) : 6.244 ms en Cypher contre 48.263 ms en SQL. Peu loué (1 client) : 2.737 ms contre 52.483 ms.
L'écart dépend de la popularité. Le temps en Cypher augmente avec le nombre de clients, car Neo4j part de l'équipement et ne suit que ses liens. Le temps en SQL change peu, sans doute parce que PostgreSQL parcourt une grande partie des locations quel que soit l'équipement. L'avantage du graphe est donc le plus grand pour un équipement peu loué.

### Étape 6 · trois requêtes par mots, par le sens et par fusion
« tondeuse à gazon » : les mots ne trouvent rien ; le sens et la fusion proposent des visseuses, donc hors sujet.
« couper des branches en hauteur » : les mots ne trouvent rien ; le sens et la fusion proposent des tronçonneuses, ce qui répond au besoin.
« LN-987 » (référence exacte) : les mots trouvent la monobrosse LN-987 ; le sens propose des enceintes de sonorisation ; la fusion garde la bonne fiche en premier.
Le sens aide quand la demande n'a pas les mots des fiches, mais il répond toujours quelque chose, même faux. La fusion garde la référence exacte, mais ajoute aussi les résultats hors sujet du sens.

Le rappel reste à 0.838, sous l'objectif de 0.95. J'ai gardé ef_search = 320, le plus grand réglage mesuré, comme le demande l'énoncé. L'index HNSW est approché ; les paramètres de construction, que je n'ai pas fait varier, jouent sans doute aussi.

### Étape 7 · durée de la panne du graphe
Panne de 3 locations : 3 événements en attente, rattrapés en 80.6 ms. Panne de 7 locations : 7 événements, 129.9 ms. Panne de 15 locations : 15 événements, 261.8 ms.
Il y a un événement en attente par location faite pendant la panne. Le temps de rattrapage augmente avec leur nombre, car propager() les rejoue un par un, du plus ancien au plus récent. Une longue panne allonge donc le temps pendant lequel les bases ne sont pas d'accord, mais aucune location n'est perdue.

Limites non testées : un événement qui échoue bloque les suivants, et rien ne relance propager() avant le prochain appel. Si deux propagations tournaient en même temps, l'une pourrait écrire dans le classement un total déjà dépassé.

Tout tourne sur une seule machine, clients et bases compris : les temps varient d'une exécution à l'autre et donnent des ordres de grandeur.

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ?
  Ceux où R + W > 3, par exemple (2, 2) soit QUORUM et QUORUM, (1, 3) soit ONE et ALL, ou (3, 1) soit ALL et ONE.
- Pourquoi QUORUM survit-il à la panne d'un nœud, et pas ALL ?
  QUORUM attend 2 copies sur 3 : il en reste 2 quand un nœud tombe. ALL attend les 3, il en manque une.


## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
  PostgreSQL fait foi : il a les transactions et vérifie le stock, sans réservation validée rien ne doit changer ailleurs. Dans la même transaction, la réservation et l'événement existent tous les deux ou aucun : on ne peut pas oublier de propager.
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
  En direct, le client voit une erreur (7 sur 20) alors que sa réservation est passée, et 24 incohérences restent. En fiable, aucune erreur ; 36 incohérences pendant la panne, car les événements attendent, puis 0 après le rattrapage.
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
  Supprimer la fiche, écrire le total du classement, réécrire la même clé dans Cassandra et utiliser MERGE donnent le même résultat une ou deux fois. Sinon le classement compterait double et les relations seraient en double.
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?
  Elle garantit qu'aucun événement n'est perdu et que les bases finiront d'accord. Elle ne garantit pas que ce soit immédiat : le graphe peut ignorer une location pendant toute la panne, jusqu'au prochain appel de propager. Redis, Cassandra et Neo4j ne partagent pas de validation à deux phases, et une base en panne bloquerait toutes les locations.

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | PostgreSQL | 1 | transaction et contraintes, fait foi | 10 locations pour 10 unités |
| Catalogue des équipements | MongoDB | 1 | atomique par document | 82.1 % de cases vides en table large |
| Panier | Redis | 1 (en mémoire) | expire après 30 minutes, peut être perdu | p95 de 1.514 ms en cache |
| Cache des fiches, équipements les plus loués | Redis | recalculable | périmé au plus la durée du cache | 19110 lectures par seconde contre 9859 |
| Historique de navigation | Cassandra | 3 | ONE ou QUORUM | 413 Go par an en mémoire avec Redis |
| Recommandations | Neo4j | 1 (dérivée) | à jour à terme | 5.512 ms contre 54.804 ms en SQL |
| Recherche (mots et sens) | PostgreSQL et pgvector | 1 | approchée | MRR des intentions : 0.88 avec la fusion |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :** PostgreSQL, car toutes les réservations passent par une seule machine et les clients d'un même équipement attendent sur le verrou de la même ligne.

## Avis général
Aucune base ne répond à tous les besoins : chacune est bonne pour une chose et montre vite ses limites ailleurs. Utiliser plusieurs bases améliore les performances de chaque besoin, mais complique le projet : il faut les installer, les garder d'accord et prévoir les pannes. Pour un petit site, PostgreSQL seul pourrait suffire ; les autres bases se justifient quand une mesure montre qu'il ne tient plus.
