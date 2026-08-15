# Boucles FRED

Les boucles FRED peuvent être construites à partir de labels, de sauts conditionnels et de registres numériques.

Les exemples ci-dessous utilisent un buffer principal et déplacent progressivement ses lignes vers un buffer de travail.

> Les syntaxes numériques `N(...)` montrées ici sont des formes de programmation FRED. Leur disponibilité exacte dans la version courante de FREDPP dépend du sous-ensemble de la commande `N` déjà implémenté.

# Tant que

## Tant que simple sur le contenu d’un buffer

```text
"
" Tant que simple sur contenu d'un buffer
"
@(ttqfic)
    b(fic)
    n(fic):$=0
    j(fttqfic)t

    1m(1fic)

    <commande_fred1>
    <commande_fred2>

    j(ttqfic)

@(fttqfic)
```

Lecture logique :

```text
TANT QUE le buffer fic n'est pas vide
    déplacer la première ligne vers 1fic
    exécuter le traitement
FIN TANT QUE
```

Le registre `fic` reçoit la valeur de `$`, c’est-à-dire l’adresse de la dernière ligne du buffer courant. Le test `=0` permet de déterminer si le buffer est vide.

## Tant que imbriqué sur deux buffers

```text
"
" Tant que imbriqué sur contenu de deux buffers
"
@(ttqfic1)
    b(fic1)
    n(fic1):$=0
    j(fttqfic1)t

    1m(1fic1)

    <commande_fred1>
    <commande_fred2>

    @(ttqfic2)
        b(fic2)
        n(fic2):$=0
        j(fttqfic2)t

        1m(1fic2)

        <commande_fred1>
        <commande_fred2>

        j(ttqfic2)

    @(fttqfic2)
    j(ttqfic1)

@(fttqfic1)
```

L’indentation montre immédiatement les deux niveaux de boucle.

# Répéter jusqu’à

Contrairement au `Tant que`, le test est placé **après** le corps de la boucle. Le traitement est donc exécuté au moins une fois.

## Répéter jusqu’à simple sur un buffer

```text
"
" Répéter jusqu'à simple sur contenu d'un buffer
"
@(rptfic)
    b(fic)
    1m(1fic)

    <commande_fred1>
    <commande_fred2>

b(fic)
n(fic):$>0
j(rptfic)t
```

Lecture logique :

```text
RÉPÉTER
    déplacer une ligne de fic
    exécuter le traitement
JUSQU'À ce que fic soit vide
```

Le saut vers `rptfic` est effectué tant que `$ > 0`.

## Répéter imbriqué sur deux buffers

```text
"
" Répéter imbriqué sur contenu de deux buffers
"
@(rptfic1)
    b(fic1)
    1m(1fic1)

    <commande_fred1>
    <commande_fred2>

    @(rptfic2)
        b(fic2)
        1m(1fic2)

        <commande_fred1>
        <commande_fred2>

    b(fic2)
    n(fic2):$>0
    j(rptfic2)t

b(fic1)
n(fic1):$>0
j(rptfic1)t
```

## Choisir entre Tant que et Répéter jusqu’à

Utiliser la forme **Tant que** lorsque le buffer peut être vide avant la première itération et que le corps ne doit alors pas être exécuté.

Utiliser la forme **Répéter jusqu’à** lorsque le traitement doit être lancé avant le premier test.

## Nommage recommandé

Pour rendre les boucles imbriquées faciles à suivre :

```text
@(ttqfic1)
@(fttqfic1)

@(ttqfic2)
@(fttqfic2)
```

ou, avec des noms métier :

```text
@(ttqclients)
@(fttqclients)

@(ttqcommandes)
@(fttqcommandes)
```

Voir [[Structures-de-programmation-FRED]], [[Conditions-FRED]] et [[Registres-et-flot]].
