## Git

Merge vs rebase

## Travail en équipe

Qu'est ce que tu recherches lors d'une relecture de PR ?

Qu'est ce qui est le plus important ? ton code ou celui des autres ?

## Front

Quelles sont les trois étapes possibles d'une promesse ? (en attente, réalisée, rejetée)

Qu'est ce qu'une closure ?

Les scopes d'une variable en JS ?

## Java/Spring

Diff vieux nouveau Java https://javaevolved.github.io/language/flexible-constructor-bodies.html 

Transaction, Spring Batch, DTO, AOP 

Interface vs classe abstraite

Spring Batch  c’est quoi un chunk ? comment on défini sa valeur ? quelles étapes ? (item reader, processor, writer)

Différence entre JRE et JDK

Différence equals et ==

Qu’est ce qui se passe au niveau mémoire quand je modifie une chaîne de caractères ?

Différence entre volatile, synchronized et AtomicInteger

Les différents niveaux de cache dans Hibernate

Utilisation de logger ? quoi logger ? quand ?

IoC : inversion de contrôle, on délégue à un framwork le flux d'exécution du code

DI : injection de dépendances, c'est une implémentation de l'IoC où les dépendances sont injectées dans la classe au lieu d'être créées directement par elle

Transaction Propagation:

REQUIRED: default propagation. If a transaction exists, it will join it; otherwise, a new transaction will be created.

REQUIRES_NEW: Suspends the current transaction and creates a new one.

SUPPORTS: Runs with a transaction if one exists; otherwise, it runs non-transactionaly.

NOT_SUPPORTED: Runs the method non-transactionaly and suspends any existing transaction.

MANDATORY: Requires an existing transaction; throws an exception if none is present.

NEVER: Runs without a transaction; throws an exception if one exists.

NESTED: Runs within a nested transaction if one exists; otherwise, it starts a new transaction.

Transaction Isolation
Transaction isolation defines how data integrity is maintained when multiple transactions occur concurrently.

DEFAULT: Uses the database's default isolation level.

READ_UNCOMMITTED: Allows reading uncommitted changes made by other transactions, leading to dirty reads.

READ_COMMITTED: Ensures no dirty reads but still allows non-repeatable reads and phantom reads.

REPEATABLE_READ: Prevents dirty and non-repeatable reads but allows phantom reads.

SERIALIZABLE: The most restrictive level, preventing dirty reads, non-repeatable reads, and phantom reads. Ensures complete isolation but may reduce concurrency.

###M Misc

Transient : pour dire qu'un champ ne sera pas sérialisé

Final : 
- sur une variable : création d'une constante
- sur une méthode : ne sera pas surchargé
- sur une classe : n'aura pas de classe "fille"

### Nouveautés Java

https://javapro.io/2026/01/20/25-versions-in-30-years-a-brief-history-of-the-java-language/

#### 21 
- Pattern Matching sur switch (permet de faire un test selon la classe d'un objet par exemple)
- string template pour faire comme en Python ou TS `String helloWorld  = STR."Hello \{firstName} \{lastName}";`



Records, Multi lignes strings (text block), mot clé var, Jconsole, plus de précision sur les NPE, Virtual threads (plus légers que threads classiques, stockés comme des objets dans la heap)

## Pattern

Responsabilité unique (Single responsibility principle)

une classe, une fonction ou une méthode doit avoir une et une seule unique raison d'être. Cela favorise la modularité et facilite la maintenance en évitant les classes surchargées de responsabilités.


Ouvert/fermé (Open/closed principle)

une entité applicative (classe, fonction, module ...) doit être fermée à la modification directe mais ouverte à l'extension. L'objectif est de permettre l'ajout de nouvelles fonctionnalités sans altérer le code existant.


Substitution de Liskov (Liskov substitution principle)

une instance de type T doit pouvoir être remplacée par une instance de type G, tel que G sous-type de T, sans que cela ne modifie la cohérence du programme. Cela garantit que les sous-classes peuvent être utilisées de manière interchangeable avec leurs classes de base.


Ségrégation des interfaces (Interface segregation principle)

préférer plusieurs interfaces spécifiques pour chaque client plutôt qu'une seule interface générale. Cela évite aux classes de dépendre de méthodes dont elles n'ont pas besoin, réduisant ainsi les couplages inutiles.


Inversion des dépendances (Dependency inversion principle)

il faut dépendre des abstractions, pas des implémentations. Cela favorise la modularité, la flexibilité et la réutilisabilité en réduisant les dépendances directes entre les modules.