# Singleton

## Description

Le Singleton est un design pattern de création. Il sert à s'assurer qu'une classe n'a qu'une seule instance, et à donner un point d'accès unique à cette instance.

## Utilisation dans le projet

On l'utilise pour la classe `SantaClaus`. Il n'y a qu'un Père Noël dans le village, donc il ne doit pas être possible d'en créer plusieurs.

## Implémentation

```java
public class SantaClaus {

    private static SantaClaus instance;

    private SantaClaus() {
    }

    public static SantaClaus getInstance() {
        if (instance == null) {
            instance = new SantaClaus();
        }
        return instance;
    }
}
```

- Le constructeur est privé, donc on ne peut pas faire `new SantaClaus()` en dehors de la classe.
- L'attribut statique `instance` contient l'unique objet.
- `getInstance()` crée l'objet au premier appel, puis renvoie toujours le même.

Pour récupérer le Père Noël depuis n'importe quelle classe :

```java
SantaClaus santa = SantaClaus.getInstance();
```

## Limites

Le Singleton se comporte un peu comme une variable globale, ce qui peut rendre le code plus difficile à tester. Notre version n'est pas non plus thread-safe, mais le projet n'utilise pas de threads donc ça ne pose pas de problème ici.
