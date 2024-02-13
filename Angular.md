

# Observables

Si une variable contient un observable, alors la suffixer par un $

https://blog.angular-university.io/rxjs-switchmap-operator/

Les observables HTTP sont dits "froids" => ils ne vont émettre que si on y souscrit. Ils n'émettent qu'une seule valeur puis après ils sont complétés. Du coup pas besoin de se désinscrire car pas de risque de fuite mémoire.

Les observables à longue vie vont continuer à émettre tant qu'on ne se désinscrit pas.

## RxJS

### switchMap

switchMap va retourner un observable.


