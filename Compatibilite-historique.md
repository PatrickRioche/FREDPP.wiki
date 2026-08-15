# Compatibilité historique

FREDPP vise à reconstruire FRED de manière moderne sans effacer son langage ni sa logique d’utilisation.

## Filiation

```text
QED → Multics QED → FRED → FREDPP
```

Les manuels historiques sont documentés **avant** l’implémentation et restent la source de vérité pour le comportement attendu.

## Principes

### 1. Préserver la syntaxe FRED

Lorsque cela est possible, FREDPP reprend les mêmes formes :

```text
A
B(buffer)
1,$P
S/modele/chaine/
JM/message/
J(label)T
```

### 2. Ne pas inventer une compatibilité

Une fonction décrite par le manuel mais non encore implémentée doit rester signalée comme historique / future.

### 3. Distinguer les extensions modernes

Les extensions FREDPP sont séparées du langage FRED. Exemple :

```text
WU
```

pour écrire en UTF-8 sans BOM.

De même, l’index `?:` est réservé aux outils propres à FREDPP.

### 4. Adapter les dépendances disparues

Certaines constructions originales dépendaient de TSS, GCOS ou de formats BCD. FREDPP peut reconnaître la syntaxe tout en indiquant qu’un comportement historique n’a pas d’équivalent portable.

Exemple : `WB` est reconnu mais le format GCOS/BCD n’est pas implémenté.

### 5. Conserver le mode de travail historique

Les buffers, `.`, `$`, les plages, les procédures, les registres, les labels et le registre de condition sont des concepts centraux à préserver.

## Exemple : programmes FRED

Le manuel historique décrit déjà :

- le lancement d’un programme avec des arguments ;
- le placement des arguments dans `B(0)` ;
- la procédure principale dans `B(.)` ;
- la date dans `B(d)` ;
- l’heure dans `B(t)` ;
- l’utilisateur dans `B(u)` ;
- une phase d’initialisation avant le programme principal.

FREDPP v0.0.16 a précisément réintroduit cette logique de bootstrap dans un environnement multiplateforme.

## Documentation historique et aide embarquée

Les fichiers historiques sous `docs/fr/reference/commandes/` sont conservés sans être réécrits par le build.

FREDPP n’embarque dans `?` que la documentation des commandes effectivement disponibles.

Cette séparation permet de conserver simultanément :

- la référence historique complète ;
- une aide utilisateur qui ne promet pas des fonctions absentes.

Voir [[Reference-historique-FRED]].
