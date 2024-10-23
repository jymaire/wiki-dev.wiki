Pour récupérer seulement quelques champs via Spring Data JPA, on peut utiliser les projections

https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html

(soit en déclarant des interfaces, soit en déclarant des records)


# Thread Local

But : stocker des données pour les traitements effectués dans un thread

Bien penser à déclarer la variable ThreadLocal en static (question de perf) et à nettoyer après