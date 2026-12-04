# Choisir le bon magasin de données Azure : Stockage Blob vs. Azure SQL Database vs. Azure Cosmos DB

Un guide de décision pour aider à sélectionner le service de données Azure approprié pour une charge de travail donnée. Toutes les recommandations sont fondées sur la documentation officielle de Microsoft (liens fournis dans la section [Références](#références)). Dernière validation par rapport à Microsoft Learn le **15 juillet 2026**.

---

## 1. Résumé exécutif

Il n'existe pas de magasin de données « meilleur » unique — le bon choix dépend de la **forme de vos données**, de la **façon dont vous les interrogez**, et de vos exigences en matière d'**échelle, de cohérence, de latence et de coût**. Microsoft recommande explicitement la *persistance polyglotte* : utiliser une combinaison de technologies de magasins de données, chacune adaptée à un besoin spécifique au sein d'une même solution.

| | **Stockage Blob Azure** | **Azure SQL Database** | **Azure Cosmos DB** |
|---|---|---|---|
| **Catégorie** | Stockage d'objets | Base de données relationnelle (PaaS / DBaaS) | Base de données NoSQL distribuée (multi-modèle) |
| **Modèle de données** | Non structuré (blobs texte/binaires) | Tables relationnelles structurées (prend aussi en charge JSON, graphe, vecteur, spatial) | Documents JSON sans schéma (aussi clé-valeur, graphe, famille de colonnes) |
| **Schéma** | Aucun | Schéma à l'écriture (schéma fixe) | Flexible / sans schéma |
| **Langage de requête** | API REST / SDK (get/put par clé) | T-SQL (jointures riches, agrégations) | Requête de type SQL sur JSON, plus d'autres API |
| **Transactions** | Pas un moteur de transactions relationnelles ; les opérations sont à portée d'objet | ACID complet avec intégrité relationnelle | Cohérence ajustable ; transactions ACID au sein d'une partition logique |
| **Idéal pour** | Fichiers, médias, sauvegardes, journaux, lacs de données | OLTP, applications métier nécessitant ACID + relations | Applications mondiales, à faible latence et à grande échelle avec schéma évolutif |
| **Atout principal** | Stockage hiérarchisé rentable pour de grandes données binaires | Moteur relationnel mature, forte cohérence, jointures | Distribution mondiale clé en main, latence de quelques millisecondes, mise à l'échelle élastique |

---

## 2. La première question : quelle est la forme de vos données ?

Les recommandations de Microsoft pour la sélection d'un magasin de données conseillent de commencer par classifier vos données et votre modèle d'accès :

- **Format des données** — Structurées (tables), semi-structurées (JSON, XML, clé-valeur) ou non structurées (images, documents, vidéo).
- **Objectif** — OLTP (transactionnel) vs. OLAP (analytique), et si vous avez besoin de recherche ou de magasins spécialisés (vecteur, graphe).
- **Relations entre données** — Avez-vous besoin de jointures, de structures hiérarchiques ou de parcours de graphe ?
- **Cohérence** — Avez-vous besoin de garanties ACID strictes, ou pouvez-vous échanger la cohérence contre l'échelle et la disponibilité ?
- **Échelle et distribution** — Une seule région vs. mondiale ; débit prévisible vs. élastique.

Les trois services correspondent à trois réponses fondamentalement différentes :

```mermaid
flowchart TD
    A[Quel type de données ?] --> B{Fichiers/binaires non structurés ?<br/>images, vidéo, sauvegardes, journaux}
    B -- Oui --> BLOB[Stockage Blob Azure]
    B -- Non --> C{Fortement relationnel avec<br/>jointures + ACID strict ?}
    C -- Oui --> SQL[Azure SQL Database]
    C -- Non --> D{Schéma JSON flexible,<br/>faible latence mondiale, échelle élastique ?}
    D -- Oui --> COSMOS[Azure Cosmos DB]
    D -- Non --> SQL
```

---

## 3. Stockage Blob Azure — stockage d'objets pour données non structurées

**Ce que c'est :** La solution de stockage d'objets de Microsoft pour le cloud, optimisée pour stocker d'énormes quantités de données *non structurées* — des données qui n'adhèrent pas à un modèle ou à une définition de données particuliers, comme du texte ou des données binaires.

**Structure :** Un compte de stockage contient des *conteneurs*, et chaque conteneur contient des *blobs*. Les objets sont adressés par URL et accessibles via HTTP/HTTPS grâce à l'API REST, aux SDK (.NET, Java, Node.js, Python, Go) et à Azure CLI/PowerShell. SFTP et NFS 3.0 sont également disponibles pour les types de comptes et les configurations pris en charge, notamment avec l'espace de noms hiérarchique activé.

**Conçu pour (selon Microsoft) :**
- Servir des images ou des documents directement à un navigateur.
- Stocker des fichiers pour un accès distribué.
- Diffuser en continu de la vidéo et de l'audio.
- Écrire dans des fichiers journaux.
- Sauvegarde et restauration, reprise après sinistre et archivage.
- Stocker des données pour analyse par un service local ou hébergé sur Azure.

**Capacités clés :**
- **Stockage hiérarchisé** — Les niveaux d'accès Hot, Cool, Cold et Archive permettent d'optimiser les coûts selon la fréquence d'accès et la durée de conservation. Le niveau Archive est hors connexion et exige une réhydratation avant toute lecture ou modification. Le niveau Smart peut déplacer automatiquement les données prises en charge entre les niveaux de capacité Hot, Cool et Cold selon leur utilisation.
- **Échelle d'objets massive avec niveaux à faible coût** — Conçu pour de grands volumes de données non structurées, sous réserve des cibles d'évolutivité du Stockage Azure et des limites de compte.
- **Data Lake Storage Gen2** — Le Stockage Blob prend en charge un espace de noms hiérarchique pour les charges de travail d'analytique de mégadonnées.
- **Hébergement de site web statique** — Servir directement du contenu HTML/CSS/JS statique.

**Quand choisir le Stockage Blob :**
- Vous stockez des fichiers, des médias, des documents, des sauvegardes ou des données de télémétrie/journaux.
- Les données sont lues/écrites comme des objets entiers, et non interrogées avec des filtres riches ou des jointures.
- Vous avez besoin d'une fondation de lac de données pour l'analytique (avec Data Lake Storage Gen2).
- Le stockage hiérarchisé rentable pour de grandes données non structurées est une priorité.

**Quand NE PAS le choisir :**
- Vous devez interroger *à l'intérieur* des enregistrements, exécuter des transactions, appliquer des relations ou effectuer un filtrage riche — utilisez plutôt une base de données.

---

## 4. Azure SQL Database — base de données relationnelle gérée

**Ce que c'est :** Un moteur de base de données relationnelle entièrement géré de type Plateforme en tant que service (PaaS), toujours exécuté sur la dernière version stable du moteur SQL Server. Azure gère les mises à niveau, les correctifs, les sauvegardes et la surveillance sans intervention de l'utilisateur.

**Modèle de données :** Tables relationnelles avec un schéma fixe (schéma à l'écriture), garanties **ACID** complètes, jointures et intégrité référentielle. Azure SQL Database moderne est également *multi-modèle* — il peut stocker des données relationnelles ainsi que non relationnelles, notamment JSON, XML, graphe, spatial, vecteur et paires clé-valeur.

**Capacités clés :**
- **Forte cohérence et transactions** — Garanties ACID pour les charges de travail transactionnelles (OLTP).
- **T-SQL** — Langage de requête riche avec jointures, agrégations, procédures stockées et un écosystème d'outils mature (SSMS, éditeur de requêtes du portail Azure).
- **Modèles de déploiement** — *Base de données unique* (isolée, idéale pour les microservices), *Pool élastique* (ressources partagées entre plusieurs bases de données) et *Sans serveur* (mise à l'échelle automatique du calcul ; la pause/reprise automatique est actuellement prise en charge dans le niveau Usage général).
- **Échelle** — Les limites de calcul et de stockage dépendent du modèle d'achat, du niveau de service, du matériel et de la région. Dans le modèle vCore, les configurations actuellement documentées atteignent 128 vCores dans les niveaux Usage général et Critique pour l'entreprise, et 192 vCores dans le niveau Hyperscale ; **Hyperscale** prend en charge des bases de données jusqu'à 128 To.
- **Sécurité d'entreprise** — Chiffrement transparent des données (au repos), TLS (en transit), Always Encrypted (en cours d'utilisation), découverte et classification des données, et intégration à Microsoft Entra ID avec MFA.
- **Haute disponibilité** — SLA de disponibilité de classe entreprise, supérieur avec la redondance de zone.

**Quand choisir Azure SQL Database :**
- Vos données sont fortement structurées et relationnelles, avec le besoin de jointures et d'intégrité référentielle.
- Vous exigez des garanties transactionnelles ACID strictes (par exemple, dossiers financiers, inventaire, commandes).
- Votre équipe possède une expertise SQL Server / T-SQL et souhaite un DBaaS entièrement géré.
- Vous modernisez ou migrez des charges de travail SQL Server existantes vers le cloud.

**Quand NE PAS le choisir :**
- Votre schéma change constamment ou les données sont profondément imbriquées/semi-structurées à grande échelle — un magasin NoSQL peut mieux convenir.
- Vous avez besoin d'écritures actives-actives multi-régions clé en main avec une latence garantie de quelques millisecondes dans le monde entier.
- Vous stockez de grands fichiers binaires — conservez-les dans le Stockage Blob et ne stockez que les références/métadonnées dans SQL.

---

## 5. Azure Cosmos DB — base de données NoSQL distribuée mondialement

**Ce que c'est :** Une base de données NoSQL (et vectorielle) multi-modèle, entièrement gérée et distribuée mondialement, pour le développement d'applications modernes, y compris les applications d'IA. Conçue pour une faible latence prévisible, une mise à l'échelle horizontale élastique et une disponibilité mondiale.

**Modèle de données :** Documents JSON sans schéma — Azure Cosmos DB indexe automatiquement les données par défaut, tout en permettant de personnaliser les stratégies d'indexation. Il prend en charge les modèles document, clé-valeur, graphe et famille de colonnes au moyen d'API telles que NoSQL, MongoDB, Cassandra, Gremlin et Table. Les capacités varient selon l'API ; par exemple, l'indexation et la recherche vectorielles intégrées sont documentées pour Azure Cosmos DB for NoSQL.

**Capacités clés :**
- **Distribution mondiale clé en main** — Répliquez les données dans les régions Azure prises en charge que vous sélectionnez ; ajoutez ou supprimez des régions sans redéployer ni suspendre l'application. Les comptes Azure Cosmos DB sans serveur sont limités à une seule région.
- **Écritures multi-régions (actives-actives)** — Chaque région peut servir à la fois les lectures et les écritures, permettant des applications réactives à l'échelle mondiale.
- **Performance garantie (couverte par SLA)** — Azure Cosmos DB documente des lectures et écritures servies en moins de 10 ms au 99e centile et jusqu'à **99,999 %** de disponibilité en lecture et en écriture pour les configurations d'écriture multi-régions, sous réserve du SLA, du niveau de cohérence et de la configuration du compte applicables.
- **Cohérence ajustable** — Cinq niveaux de cohérence bien définis permettent d'arbitrer entre cohérence, latence et disponibilité.
- **Mise à l'échelle élastique** — Mettez à l'échelle indépendamment le débit et le stockage ; le modèle d'unités de requête (RU) offre un débit et un coût prévisibles.
- **Prêt pour l'IA** — Azure Cosmos DB for NoSQL fournit une indexation et une recherche vectorielles intégrées pour les charges de travail d'IA/agent et de recherche sémantique.

**Quand choisir Azure Cosmos DB :**
- Vous avez besoin d'une réponse rapide partout dans le monde, avec une distribution mondiale multi-régions.
- Vous avez besoin d'une mise à l'échelle élastique et quasi illimitée du débit et du stockage.
- Vos données sont semi-structurées/JSON avec un schéma évolutif (IoT, catalogues de commerce électronique, réseaux sociaux, jeux, profils d'utilisateurs, télémétrie).
- Vous créez des applications en temps réel, toujours actives, à haut débit, ou des applications d'IA nécessitant une recherche vectorielle.

**Quand NE PAS le choisir :**
- Votre charge de travail est fortement relationnelle avec des jointures multi-tables complexes et un ACID strict entre entités — Azure SQL Database convient mieux.
- Vous avez seulement besoin de stocker de grands fichiers/binaires — utilisez le Stockage Blob.
- Votre application est petite, à région unique et prévisible — une base de données relationnelle peut être plus simple et moins coûteuse.

---

## 6. Comparaison côte à côte

| Critère | **Stockage Blob** | **Azure SQL Database** | **Azure Cosmos DB** |
|---|---|---|---|
| **Type de données** | Non structuré (binaire/texte) | Structuré / relationnel (+ multi-modèle) | JSON semi-structuré (multi-modèle) |
| **Schéma** | Aucun | Fixe (schéma à l'écriture) | Flexible / sans schéma |
| **Requête** | Get/put d'objet par clé (REST/SDK) | T-SQL riche : jointures, agrégations | Type SQL sur JSON ; plusieurs API |
| **Transactions / cohérence** | Opérations à portée d'objet ; pas un moteur de transactions relationnelles | ACID complet, forte cohérence | 5 niveaux de cohérence ajustables ; ACID au sein d'une partition logique |
| **Relations / jointures** | Non | Oui (fortes) | Limitées (dénormaliser / imbriquer) |
| **Modèle de mise à l'échelle** | Capacité d'objets massive, sous réserve des limites de compte de stockage/blob | Vertical + Hyperscale (jusqu'à 128 To) | Horizontal, élastique, mondial |
| **Distribution mondiale** | Réplication géo-redondante | Réplicas de lecture / groupes de basculement | Multi-régions actives-actives clé en main |
| **Latence** | Dépend du niveau | Faible (région unique) | Quelques millisecondes au p99, mondialement |
| **SLA de disponibilité** | Élevé (SLA de stockage) | Classe entreprise (supérieur avec redondance de zone) | Jusqu'à 99,999 % avec écritures multi-régions |
| **Facteur de coût relatif** | $/Go stocké (hiérarchisé) | Calcul (vCore/DTU) + stockage | RU provisionnées/consommées + stockage |
| **Cas d'usage typiques** | Fichiers, médias, sauvegardes, journaux, lac de données | OLTP, applications métier, inventaire, finance | Applications mondiales, IoT, catalogues, profils, IA/vecteur |

---

## 7. Ils sont souvent utilisés ensemble (persistance polyglotte)

Ces services sont **complémentaires, et non mutuellement exclusifs**. Les recommandations d'architecture de Microsoft encouragent leur combinaison. Un modèle courant :

- Stocker les **grands fichiers** (images, PDF, vidéo) dans le **Stockage Blob**, de manière rentable et à grande échelle.
- Stocker les **enregistrements transactionnels et relationnels** (commandes, inventaire, comptes) dans **Azure SQL Database** pour l'intégrité ACID.
- Stocker un **catalogue de produits flexible ou des données de profil d'utilisateur** qui doivent être rapides à l'échelle mondiale et évolutifs de manière élastique dans **Azure Cosmos DB**.
- Ne conserver que les **références/métadonnées** (par exemple, une URL de blob) à l'intérieur de la base de données plutôt que le binaire lui-même.

Exemple tiré des recommandations de Microsoft : *un catalogue de produits pourrait aller dans une base de données de documents (Cosmos DB) pour un schéma flexible, tandis que l'inventaire des produits va dans une base de données SQL parce que ces données nécessitent des garanties ACID — et les images du catalogue résident dans le Stockage Blob.*

```mermaid
flowchart LR
    User([Utilisateur / Application]) --> SQL[(Azure SQL Database<br/>commandes, inventaire — ACID)]
    User --> COSMOS[(Azure Cosmos DB<br/>catalogue, profils — mondial, flexible)]
    User --> BLOB[(Stockage Blob Azure<br/>images, vidéo, documents)]
    SQL -. stocke l'URL du blob .-> BLOB
    COSMOS -. stocke l'URL du blob .-> BLOB
```

---

## 8. Liste de contrôle rapide pour la décision

Posez ces questions dans l'ordre :

1. **Est-ce un fichier ou un objet binaire (image, vidéo, document, sauvegarde, journal) ?** → **Stockage Blob**.
2. **Les données sont-elles fortement relationnelles, nécessitant des jointures et des transactions ACID strictes ?** → **Azure SQL Database**.
3. **Nécessite-t-il un schéma JSON flexible/évolutif, un accès à faible latence mondiale et une mise à l'échelle massive élastique ?** → **Azure Cosmos DB**.
4. **Avez-vous un investissement SQL Server existant / des compétences d'équipe ?** → **Azure SQL Database** (chemin de migration le plus facile).
5. **Est-ce une application d'IA nécessitant une recherche vectorielle à l'échelle mondiale ?** → **Azure Cosmos DB** (ou la prise en charge vectorielle d'Azure SQL pour les charges de travail relationnelles).
6. **En cas de doute pour une solution complexe ?** → Utilisez **plus d'un** — associez chaque type de données au magasin le mieux adapté.

---

## Références (sources officielles de Microsoft)

**Choisir un magasin de données**
- [Se préparer à choisir un magasin de données dans Azure](https://learn.microsoft.com/azure/architecture/guide/technology-choices/data-stores-getting-started)
- [Comprendre les modèles de magasins de données](https://learn.microsoft.com/azure/architecture/data-guide/technology-choices/understand-data-store-models)
- [Choix technologiques pour les solutions Azure — Choisir un magasin de données](https://learn.microsoft.com/azure/architecture/guide/technology-choices/technology-choices-overview)
- [Stratégies d'architecture pour concevoir en vue de la simplicité (sélectionner le bon magasin de données)](https://learn.microsoft.com/azure/well-architected/reliability/simplify)
- [Données SQL vs. NoSQL](https://learn.microsoft.com/dotnet/architecture/cloud-native/relational-vs-nosql-data)

**Stockage Blob Azure**
- [Introduction au Stockage Blob Azure](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-introduction)
- [Qu'est-ce que le Stockage Blob Azure ?](https://learn.microsoft.com/azure/storage/blobs/storage-blobs-overview)
- [Niveaux d'accès pour les données blob](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)
- [Optimiser les coûts du Stockage Blob Azure avec le niveau Smart](https://learn.microsoft.com/azure/storage/blobs/access-tiers-smart)
- [Prise en charge des fonctionnalités Blob dans les comptes Stockage Azure](https://learn.microsoft.com/azure/storage/blobs/storage-feature-support-in-storage-accounts)
- [Bonnes pratiques d'architecture pour le Stockage Blob Azure](https://learn.microsoft.com/azure/well-architected/service-guides/azure-blob-storage)
- [Introduction au Stockage Azure](https://learn.microsoft.com/azure/storage/common/storage-introduction)
- [Cibles d'évolutivité et de performance pour le Stockage Blob](https://learn.microsoft.com/azure/storage/blobs/scalability-targets)

**Azure SQL Database**
- [Qu'est-ce qu'Azure SQL Database ?](https://learn.microsoft.com/azure/azure-sql/database/sql-database-paas-overview)
- [Qu'est-ce qu'Azure SQL ?](https://learn.microsoft.com/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview)
- [Modèle d'achat vCore et limites de ressources des niveaux de service](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-sql-database-vcore)
- [Niveau de calcul sans serveur pour Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/serverless-tier-overview)
- [Vue d'ensemble de la migration : SQL Server vers Azure SQL Database](https://learn.microsoft.com/data-migration/sql-server/database/overview)

**Azure Cosmos DB**
- [Qu'est-ce qu'Azure Cosmos DB pour NoSQL ?](https://learn.microsoft.com/azure/cosmos-db/overview)
- [Distribuer vos données mondialement avec Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/distribute-data-globally)
- [Niveaux de cohérence dans Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/consistency-levels)
- [Transactions et contrôle d'accès concurrentiel optimiste dans Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/database-transactions-optimistic-concurrency)
- [Recherche vectorielle dans Azure Cosmos DB for NoSQL](https://learn.microsoft.com/azure/cosmos-db/vector-search)
- [Cas d'usage courants d'Azure Cosmos DB](https://learn.microsoft.com/azure/cosmos-db/use-cases)
- [Comprendre les bases de données NoSQL distribuées](https://learn.microsoft.com/azure/cosmos-db/distributed-nosql)
