# Design Pattern Observer – Java

Ce projet présente une implémentation du **patron de conception Observer** en Java. Un objet observable notifie automatiquement tous ses observateurs abonnés à chaque changement de son état.

Le projet montre également qu'un observateur peut être une classe dédiée ou une simple **expression lambda**, et qu'il est possible de se désabonner à tout moment pendant l'exécution.

## Sommaire

- [Objectif du projet](#objectif-du-projet)
- [Principe du pattern Observer](#principe-du-pattern-observer)
- [Organisation du projet](#organisation-du-projet)
- [Architecture et diagramme de classes](#architecture-et-diagramme-de-classes)
- [Rôle des classes](#rôle-des-classes)
- [Fonctionnement de la notification](#fonctionnement-de-la-notification)
- [Technologies et prérequis](#technologies-et-prérequis)
- [Lancer le projet](#lancer-le-projet)
- [Exemples de test](#exemples-de-test)
- [Ajouter un observateur](#ajouter-un-observateur)

---

## Objectif du projet

L'objectif est de montrer comment un objet (le sujet) peut informer d'autres objets (les observateurs) d'un changement d'état, sans connaître leur implémentation concrète. Chaque observateur réagit à sa manière : l'un affiche la nouvelle valeur, l'autre calcule une moyenne, un troisième effectue un calcul mathématique.

Le sujet et ses observateurs sont **faiblement couplés** : on peut ajouter ou retirer un observateur sans modifier le code de l'observable.

## Principe du pattern Observer

Le pattern **Observer** est un patron comportemental qui consiste à :

1. définir une interface pour le sujet observable (abonnement, désabonnement, notification) ;
2. définir une interface commune pour les observateurs, avec une méthode appelée lors d'un changement ;
3. faire conserver au sujet la liste de ses observateurs ;
4. notifier automatiquement tous les observateurs abonnés à chaque modification de l'état.

Dans ce projet, `Observable` et `Observer` représentent les deux contrats, tandis que `ObservableImpl` détient l'état et prévient ses abonnés.

## Organisation du projet

```text
DesignPattern-Observer/
├── pom.xml
└── src/
    └── main/
        └── java/
            ├── obs/
            │   ├── Observable.java
            │   ├── Observer.java
            │   ├── ObservableImpl.java
            │   ├── ObserverImpl1.java
            │   └── ObserverImpl2.java
            └── org/
                └── moussaoui/
                    └── Main.java
```

## Architecture et diagramme de classes

```mermaid
classDiagram
    class Observable {
        <<interface>>
        +subscribe(Observer o)
        +unsubscribe(Observer o)
        +notifyObservers()
    }
    class Observer {
        <<interface>>
        +update(Observable o)
    }
    class ObservableImpl {
        -List~Observer~ observers
        -int state
        +setState(int state)
        +getState() int
    }
    class ObserverImpl1 {
        +update(Observable o)
    }
    class ObserverImpl2 {
        -List~Integer~ history
        +update(Observable o)
    }

    Observable <|.. ObservableImpl
    Observer <|.. ObserverImpl1
    Observer <|.. ObserverImpl2
    ObservableImpl o--> "*" Observer : notifie
```

## Rôle des classes

| Classe | Responsabilité |
|---|---|
| `Observable` | Interface du sujet : `subscribe()`, `unsubscribe()` et `notifyObservers()`. |
| `Observer` | Interface des observateurs : méthode `update(Observable o)`. |
| `ObservableImpl` | Sujet concret. Contient l'état (`int`) et la liste des observateurs. |
| `ObserverImpl1` | Affiche le nouvel état à chaque notification. |
| `ObserverImpl2` | Mémorise l'historique des états reçus et affiche leur moyenne. |
| `Main` | Crée l'observable, abonne les observateurs, modifie l'état et se désabonne. |

### Relations entre les classes

- `ObservableImpl` implémente `Observable` ; `ObserverImpl1` et `ObserverImpl2` implémentent `Observer`.
- `ObservableImpl` possède une `List<Observer>` et appelle `update(this)` sur chacun d'eux.
- Chaque observateur récupère l'état en testant le type de l'observable avec `instanceof ObservableImpl`.
- `Main` ajoute un troisième observateur directement sous forme de **lambda**, car `Observer` ne contient qu'une seule méthode abstraite.

## Fonctionnement de la notification

Chaque appel à `setState(...)` modifie l'état puis déclenche la notification :

```java
public void setState(int state) {
    this.state = state;
    notifyObservers();
}

public void notifyObservers() {
    for (Observer o : observers) {
        o.update(this);
    }
}
```

Les trois observateurs enregistrés dans `Main` réagissent différemment :

| Observateur | Réaction à chaque notification |
|---|---|
| `ObserverImpl1` | Affiche `New state: <valeur>`. |
| `ObserverImpl2` | Ajoute la valeur à son historique et affiche `Moyenne = <moyenne>`. |
| Lambda (observateur 3) | Calcule et affiche `Res = état × cos(état)`. |

### Schéma du fonctionnement

```mermaid
flowchart TD
    A["observable.setState(valeur)"] --> B["Mise à jour de l'état"]
    B --> C["notifyObservers()"]
    C --> D["Pour chaque observateur abonné"]
    D --> E["observer.update(observable)"]
    E --> F["L'observateur lit getState() et réagit"]
    F --> D
```

## Technologies et prérequis

- **Java 21**
- **Maven** pour la configuration du projet
- Un IDE Java, par exemple IntelliJ IDEA, ou un terminal avec le JDK et Maven installés

Le projet utilise les propriétés Maven `maven.compiler.source` et `maven.compiler.target` configurées sur la version `21`.

## Lancer le projet

Depuis la racine du projet :

```bash
mvn clean compile
```

Lancer ensuite la classe `org.moussaoui.Main` depuis l'IDE, ou depuis le terminal après compilation :

```bash
java -cp target/classes org.moussaoui.Main
```

Le programme s'exécute puis se termine tout seul (`Process finished with exit code 0`).

## Exemples de test

Le scénario de `Main` est toujours le même : abonnement des observateurs, puis `setState(60)`, `setState(80)`, désabonnement de l'observateur 2, et enfin `setState(100)`. Les captures ci-dessous, réalisées dans IntelliJ IDEA, correspondent aux étapes successives du développement.

### Test 1 : deux observateurs

Seuls `ObserverImpl1` et `ObserverImpl2` sont abonnés, et aucun désabonnement n'a encore lieu.

![Capture de l'exécution avec deux observateurs](assets/execution-1-deux-observateurs.png)

- `ObserverImpl1` affiche les états `60`, `80` puis `100`.
- `ObserverImpl2` affiche les moyennes `60.0`, `70.0` puis `80.0`, ce qui correspond à `(60 + 80 + 100) / 3`.

### Test 2 : encadrement de l'affichage de l'observateur 2

Une ligne de séparation est ajoutée avant et après le message de `ObserverImpl2` pour distinguer clairement ses sorties.

![Capture de l'exécution avec l'affichage délimité de l'observateur 2](assets/execution-2-observateur2-delimite.png)

### Test 3 : désabonnement

Après `unsubscribe(o2)`, la dernière modification (`setState(100)`) ne notifie plus que `ObserverImpl1`.

![Capture de l'exécution après le désabonnement de l'observateur 2](assets/execution-3-desabonnement.png)

- Pour `60` et `80`, les deux observateurs réagissent (moyennes `60.0` et `70.0`).
- Pour `100`, seul `ObserverImpl1` affiche `New state: 100` : aucune moyenne n'est calculée.

### Test 4 : ajout d'un troisième observateur (lambda)

Un troisième observateur est abonné directement avec une expression lambda. Il affiche `Res = état × cos(état)`.

![Capture de l'exécution avec le troisième observateur](assets/execution-4-observateur3-lambda.png)

- Pour l'état `60`, le résultat est `Res = -57.14477882490938`.
- Pour l'état `80`, le résultat est `Res = -8.830979507123805`.
- L'état `100` est traité par `ObserverImpl1` et par la lambda, puisque seul l'observateur 2 s'est désabonné.

> Les libellés affichés dans les captures (`OBS Impl 1`, `Obs Impl 2`) viennent de versions intermédiaires du code. Le comportement du pattern reste identique.

## Ajouter un observateur

Pour ajouter un nouvel observateur :

1. Créer une classe `ObserverImpl3` dans le package `obs`.
2. Lui faire implémenter l'interface `Observer`.
3. Implémenter la méthode `update(Observable o)`.
4. L'abonner depuis `Main` avec `observable.subscribe(...)`.

Exemple :

```java
package obs;

public class ObserverImpl3 implements Observer {
    @Override
    public void update(Observable observable) {
        if (observable instanceof ObservableImpl obs) {
            System.out.println("Carré de l'état = " + obs.getState() * obs.getState());
        }
    }
}
```

```java
observable.subscribe(new ObserverImpl3());
```

Aucune modification de `ObservableImpl` n'est nécessaire : l'observable ne connaît que l'interface `Observer`.

---

## Auteur

**Wahiba Moussaoui**

- GitHub : [wahiba155](https://github.com/wahiba155)
- Dépôt du projet : [DesignPattern-Observer](https://github.com/wahiba155/DesignPattern-Observer)
