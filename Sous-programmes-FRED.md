# Sous-programmes FRED

L’exécution d’un sous-programme en FRED revient à **exécuter des commandes contenues dans un buffer**.

La constitution de ce buffer peut être réalisée de deux manières :

1. créer dynamiquement le contenu du buffer dans la procédure principale ;
2. charger le contenu du buffer depuis un fichier contenant les commandes à exécuter.

La directive de flot `\B(buffer)` permet ensuite d’exécuter le buffer comme une suite de commandes.

> Les exemples TSS ci-dessous sont conservés comme exemples de programmation FRED historique. Les noms de fichiers, chemins et commandes système doivent être adaptés à l’environnement hôte dans FREDPP.

## Méthode 1 — Construire dynamiquement le sous-programme

Exemple historique : création d’un buffer `copy` contenant une commande système construite à partir d’un paramètre.

```text
" EX1 - Exemple 1

n(np):$>0
j(param)t

jm!  Syntaxe : FRED EX1 nom_du_fichier  !
qq

@(param)
1k(nomfichier)

b(copy)
a
!copy \c\s(nomfichier) \c\s(nomfichier).old
\f

\b(copy)
qq
```

### Principe

La procédure :

1. vérifie qu’un paramètre a été fourni ;
2. copie ce paramètre dans le buffer `nomfichier` ;
3. construit dynamiquement une commande dans le buffer `copy` ;
4. exécute le contenu de `copy` avec `\B(copy)`.

Représentation logique :

```text
PROCÉDURE PRINCIPALE
    construire le buffer du sous-programme
    exécuter le buffer
FIN
```

Cette approche est utile lorsque les commandes du sous-programme dépendent fortement de valeurs calculées pendant l’exécution.

## Méthode 2 — Charger le sous-programme depuis un fichier

Le sous-programme peut également être stocké dans un fichier ASCII séparé.

Exemple de contenu historique du fichier :

```text
umc/fred/copy =!copy \s(nomfichier) \s(nomfichier).old
```

Procédure principale :

```text
" EX2 - Exemple 2

n(np):$>0
j(param)t

jm!  Syntaxe : FRED EX2 nom_du_fichier  !
qq

@(param)
1k(nomfichier)

b(copy)
r umc/fred/copy

\b(copy)
qq
```

### Principe

La procédure :

1. vérifie la présence du paramètre ;
2. place sa valeur dans le buffer `nomfichier` ;
3. charge le fichier contenant le sous-programme dans le buffer `copy` ;
4. exécute `copy` avec `\B(copy)`.

Cette organisation facilite la réutilisation d’un même sous-programme par plusieurs procédures.

## `\B(buffer)` et exécution d’un buffer

Historiquement, en mode commande :

```text
\B(buffer)
```

correspond à l’exécution des commandes contenues dans le buffer.

En mode entrée, la même directive insère le contenu du buffer dans l’entrée courante avec ses fins de ligne.

Cette dualité fait des buffers un mécanisme central de composition des programmes FRED.

## `\S(buffer)` et insertion littérale

La directive :

```text
\S(buffer)
```

est proche de l’insertion littérale d’un buffer, mais supprime les fins de ligne lors de son insertion dans l’entrée courante.

Elle est particulièrement utile pour construire une commande à partir de fragments stockés dans différents buffers.

## Organisation recommandée

Pour une procédure importante :

```text
B(0)           paramètres de la procédure
B(.)           programme principal
B(nomfichier)  valeur métier
B(copy)        sous-programme ou commande générée
```

Choisir des noms de buffers qui expliquent leur fonction permet de conserver des procédures lisibles malgré la programmation par buffers et sauts.

## Portabilité vers FREDPP

Les exemples historiques utilisent des commandes et chemins TSS. Dans FREDPP :

- la logique de sous-programme par buffer reste pertinente ;
- les commandes du système hôte sont exécutées par `!` lorsqu’elles sont prises en charge ;
- les chemins de fichiers doivent être adaptés à Windows, Linux ou macOS ;
- les programmes `.fredpp` bénéficient du bootstrap moderne décrit dans [[Procedures-FREDPP]].

Voir [[Structures-de-programmation-FRED]], [[Registres-et-flot]] et [[Compatibilite-historique]].
