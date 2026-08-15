# Structures conditionnelles FRED

Cette page présente une convention d’écriture des structures conditionnelles en FRED.

FRED ne possède pas de mots-clés `SI`, `ALORS`, `SINON` et `FINSI`. La structure est obtenue avec un test qui positionne le registre de condition, puis avec les sauts `J`, `JT` et `JF`.

## Si-Alors-FinSi sur une seule ligne

Lorsque l’action à exécuter tient sur la même ligne :

```text
"
" Si-Alors-FinSi : peut être écrit sur une seule ligne
"
b(buf) *t/contenu/ jf <commande_fred_ou_suite_de_commandes_fred>
```

Lecture logique :

```text
SI contenu est trouvé
ALORS
    exécuter la suite de commandes
FINSI
```

`JF` abandonne le reste de la ligne si le registre de condition est faux. La suite de commandes n’est donc exécutée que lorsque le test est vrai.

## Si-Alors-FinSi sur plusieurs lignes

Dès que le bloc `Alors` nécessite plusieurs lignes, il est plus lisible d’utiliser un label de fin :

```text
"
" Si-Alors-FinSi : écrit sur plusieurs lignes
"
b(buf) *t/contenu/ j(finsi)f

    " Alors
    <commande_fred1>
    <commande_fred2>

@(finsi) " FinSi
```

Lecture logique :

```text
SI contenu est trouvé
ALORS
    commande_fred1
    commande_fred2
FINSI
```

Si le test est faux, `J(finsi)F` saute directement au label de fin.

## Si-Alors-Sinon-FinSi avec Alors sur une seule ligne

Le bloc `Alors` peut rester sur la ligne du test tandis que le bloc `Sinon` occupe plusieurs lignes :

```text
"
" Si-Alors-Sinon-FinSi
" Alors sur une seule ligne
" Sinon sur une ou plusieurs lignes
"
b(buf) *t/contenu/ jf <suite_de_commandes_fred> j(finsi) " Alors

    " Sinon
    <commande_fred1>
    <commande_fred2>

@(finsi) " FinSi
```

Fonctionnement :

- si le test est faux, `JF` abandonne le reste de la ligne et l’exécution continue dans le bloc `Sinon` ;
- si le test est vrai, la suite `Alors` est exécutée puis `J(finsi)` évite le bloc `Sinon`.

## Si-Alors-Sinon-FinSi entièrement multiligne

Pour les blocs plus importants :

```text
"
" Si-Alors-Sinon-FinSi
" Alors sur une ou plusieurs lignes
" Sinon sur une ou plusieurs lignes
"
b(buf) *t/contenu/ j(sinon)f

    " Alors
    <commande_fred1>
    <commande_fred2>
    j(finsi)

@(sinon)
    " Sinon
    <commande_fred1>
    <commande_fred2>

@(finsi) " FinSi
```

Cette forme est généralement la plus lisible lorsque les deux branches comportent plusieurs opérations.

## Recommandations

Préférer des labels contextualisés lorsque plusieurs conditions sont imbriquées :

```text
@(sinon_client)
@(finsi_client)

@(sinon_fichier)
@(finsi_fichier)
```

Éviter si possible d’utiliser plusieurs labels génériques `sinon` ou `finsi` dans une longue procédure.

## Compatibilité FREDPP

Ces constructions reposent notamment sur :

```text
T
J(label)
J(label)T
J(label)F
JT
JF
@(label)
```

La page décrit d’abord la **méthode de programmation FRED**. L’état exact de chaque primitive dans FREDPP doit être vérifié dans [[Commandes-FRED]] et l’aide intégrée.

Voir [[Structures-de-programmation-FRED]] et [[Boucles-FRED]].
