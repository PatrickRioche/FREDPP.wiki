# Registres et directives de flot

La référence historique FRED associe un **registre compteur** `#`, un registre de condition et une famille complète de registres numériques manipulés par la commande `N`.

FREDPP v0.0.17 a introduit un **premier sous-ensemble** des registres numériques historiques. Le support n’est pas encore équivalent à toute la famille `N` décrite dans le manuel FRED.

## Famille `N` historique

La syntaxe historique commence par :

```text
N<registre>:<nombre>
```

pour affecter une valeur à un registre.

La référence historique prévoit également, entre autres :

```text
N<registre>+<nombre>   addition
N<registre>-<nombre>   soustraction
N<registre>*<nombre>   multiplication
N<registre>/<nombre>   division entière
N<registre>%<nombre>   reste
N<registre>=<nombre>   test d’égalité
N<registre><<nombre>   test d’infériorité
N<registre>><nombre>   test de supériorité
N<registre>P           impression du registre
```

> Cette liste décrit la **référence historique**. Consultez `?` et les notes de release pour savoir quelles formes sont effectivement disponibles dans la version courante de FREDPP.

Les valeurs spéciales historiques comprennent notamment :

- `#` : registre compteur ;
- `$` : numéro de la dernière ligne du buffer courant ;
- `.` : numéro de la ligne courante.

## Registre de condition

Plusieurs commandes FRED alimentent un état logique VRAI/FAUX. Les sauts conditionnels de procédure utilisent cet état :

```text
J(label)T
J(label)F
```

## Directives de flot historiques

La référence FRED décrit les directives suivantes :

| Directive | Rôle historique | État général dans FREDPP v0.0.18 |
|---|---|---|
| `\B(buffer)` | Exécuter / insérer le contenu d’un buffer selon le contexte | Disponible pour l’exécution de procédures |
| `\S(buffer)` | Injection littérale sans retours de ligne | Disponible |
| `\C` | Forcer un caractère littéral | Référence historique |
| `\E` | Réutiliser un modèle nommé | Référence historique |
| `\L` | Insérer un buffer avec caractères littéraux | Référence historique |
| `\N` | Insérer la valeur formatée d’un registre | Référence historique |
| `\O` | Forcer la signification spéciale d’un caractère | Référence historique |
| `\R` | Lire une réponse du terminal | Référence historique |
| `\W` | Insérer le nom du fichier associé | Référence historique |

## Pourquoi cette distinction ?

Le Wiki conserve les constructions historiques afin de documenter la cible de compatibilité, mais ne les marque comme « disponibles » qu’après leur implémentation et leur validation dans FREDPP.

Voir [[Procedures-FREDPP]] et [[Reference-historique-FRED]].
