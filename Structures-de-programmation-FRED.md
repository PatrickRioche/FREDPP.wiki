# Structures de programmation FRED

FRED ne fournit pas des mots-clés structurés tels que `SI`, `ALORS`, `SINON`, `TANT QUE` ou `RÉPÉTER`.

Ces structures sont construites à partir des primitives du langage FRED : tests de modèles, registre de condition, registres numériques, labels et sauts.

Cette page présente une **normalisation d’écriture des procédures FRED** destinée à améliorer la lisibilité et la maintenance des programmes.

> Ces exemples décrivent des idiomes de programmation FRED. Ils ne signifient pas que chaque forme utilisée est nécessairement déjà prise en charge intégralement par la version courante de FREDPP. Consultez l’aide intégrée et [[Compatibilite-historique]].

## Principes d’écriture

Une procédure FRED peut rester maintenable même lorsqu’elle utilise des sauts et des buffers, à condition d’adopter quelques règles simples :

- ajouter des commentaires pour expliciter le rôle des blocs ;
- donner aux buffers des noms clairs et évocateurs ;
- donner aux registres des noms liés à leur fonction ;
- choisir des labels explicites ;
- indenter visuellement les blocs conditionnels et les boucles ;
- séparer les grandes étapes d’une procédure ;
- éviter les noms cryptiques lorsqu’un nom fonctionnel est possible.

Exemple :

```text
"
" Traitement des lignes du buffer fic
"
@(ttqfic)
    b(fic)
    n(fic):$=0
    j(fttqfic)t

    1m(1fic)
    <traitement>

    j(ttqfic)

@(fttqfic)
```

L’indentation n’ajoute pas une nouvelle sémantique au langage : elle sert avant tout à rendre la structure logique immédiatement visible.

## Primitives utilisées

Les structures présentées dans cette section reposent principalement sur :

| Construction | Rôle |
|---|---|
| `T/modèle/` | tester la conformité à un modèle |
| `J(label)` | saut inconditionnel vers un label |
| `J(label)T` | saut si le registre de condition est vrai |
| `J(label)F` | saut si le registre de condition est faux |
| `JT` / `JF` | abandon conditionnel du reste de la ligne |
| `@(label)` | label de procédure utilisé par FREDPP pour représenter les étiquettes FRED |
| `N(registre):...` | affectation, calcul ou comparaison numérique |
| `B(buffer)` | sélectionner un buffer |
| `\B(buffer)` | exécuter les commandes contenues dans un buffer |
| `\S(buffer)` | injecter littéralement le contenu d’un buffer sans ses fins de ligne |

## Pages de cette section

- [[Structures conditionnelles FRED|Conditions-FRED]] — `Si-Alors-FinSi` et `Si-Alors-Sinon-FinSi`.
- [[Boucles FRED|Boucles-FRED]] — `Tant que` et `Répéter jusqu’à`.
- [[Sous-programmes FRED|Sous-programmes-FRED]] — exécution de commandes stockées dans un buffer.

## Convention générale de labels

Pour faciliter la lecture, les exemples utilisent des préfixes cohérents :

```text
finsi      fin d'un bloc conditionnel
sinon      branche alternative
ttq        début d'un Tant que
fttq       fin d'un Tant que
rpt        début d'un Répéter
frpt       fin éventuelle d'un Répéter
```

Dans une procédure réelle, il est préférable d’ajouter le nom de l’objet traité :

```text
@(ttqfic)
@(fttqfic)

@(ttqclients)
@(fttqclients)
```

Voir aussi [[Procedures-FREDPP]], [[Registres-et-flot]] et [[Reference-historique-FRED]].
