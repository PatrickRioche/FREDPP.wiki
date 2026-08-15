# Procédures FREDPP

FREDPP permet d’exécuter des procédures inspirées directement des programmes historiques FRED.

## Extension `.fredpp`

Une procédure peut être lancée directement par son nom. Depuis v0.0.16, l’extension `.fredpp` peut être omise.

Exemples :

```text
fredpp exemple.fredpp
fredpp exemple
```

FREDPP recherche la procédure dans le répertoire courant puis dans sa bibliothèque de procédures.

## Arguments : `B(0)`

Les arguments placés après le nom de la procédure sont transmis à `B(0)`, **un argument par ligne**.

```text
fredpp exemple alpha beta gamma
```

construit conceptuellement :

```text
B(0)
alpha
beta
gamma
```

Cette convention reprend le bootstrap historique FRED.

## Buffers système

Au lancement d’une procédure, FREDPP initialise les buffers historiques suivants :

| Buffer | Contenu |
|---|---|
| `B(d)` | date locale au format `MM/DD/YY` |
| `B(t)` | heure locale au format `HH:MM` |
| `B(u)` | identifiant utilisateur |
| `B(0)` | arguments de ligne de commande |
| `B(.)` | procédure principale |

## Initialisation utilisateur

FREDPP peut exécuter un fichier :

```text
.init.fredpp
```

avant la procédure principale. La variable `FREDPP_INIT` permet de surcharger explicitement le fichier d’initialisation utilisé.

## Appeler un buffer comme procédure

La directive de flot :

```text
\B(buffer)
```

exécute le contenu du buffer désigné comme une suite de commandes. Les appels peuvent être imbriqués avec une protection contre une récursion excessive.

## Injecter un buffer littéralement

```text
\S(buffer)
```

injecte le contenu du buffer dans l’entrée courante en supprimant ses retours de ligne et en conservant ses caractères comme littéraux.

Depuis v0.0.17, `\S(buffer)` est également développé dans certains contextes tels que `!`, `ZG` et les modèles de `G`.

## Labels et sauts

Un label de procédure s’écrit :

```text
@(label)
```

Un saut inconditionnel :

```text
J(label)
```

Sauts conditionnels :

```text
J(label)T
J(label)F
```

`T` signifie que le saut dépend de l’état vrai du registre de condition ; `F` correspond à l’état faux.

## Messages

```text
JM/message/
JP/message/
```

`JM` ajoute un retour à la ligne ; `JP` n’en ajoute pas.

Depuis v0.0.17, les délimiteurs historiques arbitraires sont acceptés dans les procédures, par exemple :

```text
JM!message!
JP|message|
```

## Plusieurs commandes sur une ligne

FREDPP v0.0.17 a introduit l’enchaînement de commandes sur une même ligne, conformément au principe historique selon lequel les commandes ne nécessitant pas de fin de ligne peuvent se suivre.

## Erreurs en cours de procédure

Lorsqu’une erreur normale survient pendant l’exécution d’une procédure, FREDPP conserve l’état utile des buffers et rend la main au mode interactif au lieu de terminer brutalement le processus. Cela permet de diagnostiquer et corriger une procédure dans l’esprit du débogage historique de FRED.

## Aide

```text
?:
?procedure
```

Voir aussi [[Registres-et-flot]] et [[Compatibilite-historique]].
