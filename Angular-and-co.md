

à lire https://books.ninja-squad.com/angular 

# Observables

Si une variable contient un observable, alors la suffixer par un $

https://blog.angular-university.io/rxjs-switchmap-operator/

Les observables HTTP sont dits "froids" => ils ne vont émettre que si on y souscrit. Ils n'émettent qu'une seule valeur puis après ils sont complétés. Du coup pas besoin de se désinscrire car pas de risque de fuite mémoire.

Les observables à longue vie vont continuer à émettre tant qu'on ne se désinscrit pas.

## RxJS

### switchMap

switchMap va retourner un observable.

## Signals

source : https://angular.dev/guide/signals 

Il y a deux types de signaux : les "writables" et les "computed"

### Writable signals

On peut écrire leur valeur directement. Il y a une valeur d'init puis on peut la changer avec un .set() ou un .update() si on a besoin d'utiliser la valeur précédente. Ils sont de type WritableSignal

### Computed signals

Ils sont en lecture seule et sont dérivés d'autres signaux

```
const count: WritableSignal<number> = signal(0);
const doubleCount: Signal<number> = computed(() => count() * 2);
```

Les valeurs ne sont pas forcement recalculées à chaque fois. Il y a un cache, qui est invalidé si nécessaire. C'est lors de l'appel suivant que la valeur est recalculée.

## NGXS

Le store est un gestionnaire d'état global qui "dispatche" les actions que les conteneurs d'états écoutent. Il fournit une manière de choisir des tranches de données depuis un état global.

WIP : Qu'est ce qu'un "conteneur d'états" ?

# Misc JS

https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Array/splice

https://www.trevorlasn.com/blog/javascript-nullish-coalescing-assignment-operator

https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Global_Objects/Intl

# Cypress

https://filiphric.com/cypress-basics-check-attributes-value-and-text

# Pipe

Pour afficher des données dans le template d'une variable, mettre `{{ maVariable | json }}` avec un import de `JsonPipe` dans la section `imports` de `@Component`
