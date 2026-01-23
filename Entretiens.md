## Git

Merge vs rebase

## Travail en équipe

Qu'est ce que tu recherches lors d'une relecture de PR ?

Qu'est ce qui est le plus important ? ton code ou celui des autres ?

## Front

Quelles sont les trois étapes possibles d'une promesse ? (en attente, réalisée, rejetée)

## Java/Spring

Transaction, Spring Batch, DTO, AOP 

Spring Batch  c’est quoi un chunk ? comment on défini sa valeur ? quelles étapes ? (item reader, processor, writer)

Différence entre JRE et JDK

Différence equals et ==

Qu’est ce qui se passe au niveau mémoire quand je modifie une chaîne de caractères ?

Différence entre volatile, synchronized et AtomicInteger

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

### Nouveautés Java

#### 21 
- Pattern Matching sur switch (permet de faire un test selon la classe d'un objet par exemple)
- string template pour faire comme en Python ou TS `String helloWorld  = STR."Hello \{firstName} \{lastName}";`



Records, Multi lignes strings (text block), mot clé var, Jconsole, plus de précision sur les NPE, Virtual threads (plus légers que threads classiques, stockés comme des objets dans la heap)