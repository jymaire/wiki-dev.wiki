Pour récupérer seulement quelques champs via Spring Data JPA, on peut utiliser les projections

https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html

(soit en déclarant des interfaces, soit en déclarant des records)


# Thread Local

But : stocker des données pour les traitements effectués dans un thread

Bien penser à déclarer la variable ThreadLocal en static (question de perf) et à nettoyer après

# Validation de données

https://medium.com/googledeveloperseurope/advanced-jakarta-3-0-validation-pretty-little-magic-ull-fall-in-love-with-21969ff3006a

Pour valider des données (par exemple en entrée d'un controleur Rest ou d'un consumer Kafka), on peut ajouter des annotations sur le DTO. Il existe certaines annotations pré codées (@NotNull par exemple) mais il est possible d'en coder des spécifiques avec une classe implémentant ConstraintValidator

# TU, liste

Si on une liste d'objets sur lesquels on veut faire des assertions, par exemple une liste de livres, on peut faire

```
assertThat(books)
.extracting(Book::getTitle, Book::getLanguage, Book::getAuthor)
.containsExactlyInAnyOrder(
tuple("LoTR","English","JRR Tolkien"),
tuple("La nuit des temps", "French", "Barjavel"));

```

# Lecture

https://ivan.canet.dev/blog/2024/10/07/flee-throwable.html

https://medium.com/@wakefulinsomnia/how-does-java-classloader-system-work-82eaf378f73b

https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.typesafe-configuration-properties.relaxed-binding

https://advancedweb.hu/a-categorized-list-of-all-java-and-jvm-features-since-jdk-8-to-21/