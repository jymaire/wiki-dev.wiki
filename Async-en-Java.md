## Création d'un pool de thread

Pour cela on va utiliser une des méthodes de [Executors](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Executors.html), par exemple _newFixedThreadPool_ si on souhaite avoir un pool de thread fixe.

## Appel du code asynchrone

On va utiliser soit du [Callable<T>](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Callable.html) soit du Runnable. Puis on va utiliser la méthode [submit](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ExecutorService.html#submit(java.lang.Runnable)) pour lui passer notre code.

## Pièges classiques

Il faut bien penser à supprimer le pool de thread à l'extinction de l'application, sinon la JVM ne va pas s'arrêter.

Certaines variables ne sont pas partagées entre les différents threads.

## Tests

Mockito possède une méthode timeout qui permet d'attendre qu'une méthode soit appelée.

## Bonus

Aller jeter un oeil dans les classes du package java.util.concurrent
