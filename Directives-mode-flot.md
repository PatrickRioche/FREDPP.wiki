# Directives mode « flot »

## Présentation

L’interpréteur **FRED** peut travailler à partir des commandes saisies par l’utilisateur, mais également à partir de directives contenues dans un buffer.

Les directives dites de **mode « flot »** permettent de construire dynamiquement l’entrée courante de l’interpréteur à partir de buffers, de registres, de modèles, du terminal ou du fichier associé au buffer courant.

Elles constituent un mécanisme transversal du langage : elles ne doivent pas être implémentées commande par commande. Dans **FREDPP**, leur traitement doit être réalisé par une couche commune d’expansion du flot, utilisable par toutes les commandes historiques présentes et futures lorsque leur syntaxe l’autorise.

> **Principe FREDPP**
>
> Une commande doit recevoir le résultat des expansions de flot applicables avant son interprétation effective.
>
> Exemple :
>
> ```text
> B(\S(nombuf))
> ```
>
> Si le buffer `nombuf` contient `doc1`, l’interpréteur doit traiter l’équivalent de :
>
> ```text
> B(doc1)
> ```

Ce mécanisme de composition dynamique est une caractéristique essentielle de FRED et doit rester une règle architecturale permanente de FREDPP.

---

## Représentation historique des caractères ESCAPE et choix FREDPP

Dans **FRED historique**, plusieurs directives de flot disposaient d'une représentation interne sous forme de caractères de contrôle ASCII. La notation visible `\X` permettait notamment de saisir, sur des terminaux ne disposant pas directement de ces caractères, la valeur de contrôle correspondante.

La documentation historique associe notamment :

| Forme FRED | Valeur historique |
|---|---|
| `\B` | octal `030` / control-x |
| `\C` | octal `036` / control-^ |
| `\E` | octal `026` / control-v |
| `\F` | octal `034` / control-\\ |
| `\L` | octal `031` / control-y |
| `\N` | octal `003` / control-c |
| `\O` | octal `027` / control-w |
| `\R` | octal `035` / control-] |
| `\S` | octal `032` / control-z |
| `\W` | octal `037` |

La documentation prévoit également la forme générale :

```text
\ddd
```

où `ddd` désigne la valeur **octale** d'un caractère ASCII.

### Différence fondamentale avec FREDPP

Les fichiers de procédures **FREDPP** sont des fichiers texte modernes. Ils peuvent donc conserver directement les notations lisibles :

```text
\C
\B
\S
\O
```

FREDPP **ne doit pas imposer une transcription physique** de ces séquences en caractères de contrôle historiques dans les fichiers `.fredpp`.

Par exemple, la séquence :

```text
\C$
```

doit être comprise selon la sémantique historique — le caractère `$` est traité littéralement — sans qu'il soit nécessaire de remplacer physiquement `\C` par le caractère ASCII octal `036`.

> **Principe de compatibilité FREDPP**
>
> FREDPP reproduit la **syntaxe et la sémantique** des caractères ESCAPE de FRED, mais ne dépend pas de leur représentation physique historique en caractères de contrôle ASCII.
>
> Les valeurs octales historiques constituent une information de référence et de compatibilité, et non le format interne imposé à FREDPP.

Le moteur commun de flot doit donc reconnaître les formes textuelles historiques et les convertir vers une représentation interne adaptée à FREDPP, capable notamment de distinguer :

- une directive de flot ;
- un caractère normal ;
- un caractère explicitement littéral via `\C` ;
- un caractère forcé comme spécial via `\O` ;
- une valeur ASCII introduite explicitement par la notation octale `\ddd`.

Il faut éviter toute implémentation reposant directement sur les anciennes valeurs, par exemple une logique équivalente à :

```text
si caractère == octal 036 alors ...
```

car le source FREDPP contient normalement les caractères `\` et `C`, et non le caractère de contrôle `036`.

Cette séparation entre **représentation historique** et **sémantique du langage** permet de conserver la compatibilité FRED tout en utilisant une représentation textuelle moderne, lisible et portable.

---

## Les directives

| Directive | Fonction historique |
|---|---|
| `\B(nom_buffer)` | En **mode commande**, exécute les commandes contenues dans le buffer. En **mode entrée**, insère le contenu du buffer dans l’entrée courante en conservant les fins de ligne `<nl>`. |
| `\C<caractère>` | Traite le caractère suivant par sa valeur **littérale**, sans interpréter sa signification spéciale. |
| `\E<nom_modèle>` | Insère la chaîne précédemment associée au modèle désigné par une commande `E`. |
| `\L<nom_buffer>` | Insère le contenu du buffer comme si chaque caractère était précédé de `\C` : tout le contenu est donc traité littéralement. Les fins de ligne sont conservées. |
| `\N<nom_registre>` | Insère dans l’entrée courante le contenu du registre désigné, en respectant son format associé. |
| `\O<caractère>` | Force le caractère suivant à être interprété selon sa **signification spéciale**, et non comme un caractère littéral. |
| `\R` | Lit une ligne de réponse depuis le terminal ; chaque caractère reçu est traité littéralement. |
| `\S<nom_buffer>` | Semblable à `\L`, mais supprime les `<nl>` lors de l’insertion du buffer. Les caractères spéciaux du buffer sont traités littéralement. |
| `\W` | Est remplacé par le nom du fichier associé au buffer courant. |

---

## Différence entre `\B`, `\L` et `\S`

Ces trois directives utilisent le contenu d’un buffer, mais leur comportement est différent.

### `\B`

`\B` réinjecte le buffer dans le flot FRED.

En **mode commande**, son contenu doit pouvoir être interprété comme des commandes FRED.

En **mode entrée**, son contenu est inséré dans l’entrée courante avec ses fins de ligne.

Exemple conceptuel :

```text
\B(proc)
```

Si `proc` contient plusieurs commandes FRED, elles sont exécutées en mode commande.

### `\L`

`\L` insère le contenu du buffer **littéralement**.

Conceptuellement :

```text
\L(buffer)
```

revient à considérer que chaque caractère du buffer est protégé par `\C`.

Les caractères spéciaux présents dans le buffer ne doivent donc pas être réinterprétés comme de nouvelles directives FRED.

### `\S`

`\S` fonctionne comme `\L`, mais retire les fins de ligne `<nl>`.

Il est particulièrement important pour construire dynamiquement des arguments de commandes.

Exemple :

```text
R c:/fredpp/library/\S(procedure).fredpp
```

Si le buffer `procedure` contient :

```text
EDT8
```

la commande transmise à `R` doit être équivalente à :

```text
R c:/fredpp/library/EDT8.fredpp
```

Même principe avec :

```text
W c:/fredpp/library/\S(procedure).fredpp
B(\S(nombuf))
```

---

## Principe d’implémentation dans FREDPP

Les directives de flot ne doivent pas être ajoutées individuellement dans `R`, `W`, `B`, `G`, `M`, `ZG` ou dans chaque future commande.

FREDPP doit disposer d’un **moteur commun de traitement du flot**.

Schéma conceptuel :

```text
entrée utilisateur / entrée de procédure
              |
              v
     analyse du flot FRED
              |
              v
 expansion / littéralisation /
 injection de buffers, registres,
 modèles, terminal, nom de fichier
              |
              v
       entrée résultante
              |
              v
    parsing de la commande FRED
              |
              v
           exécution
```

Cette couche doit conserver l’information de contexte nécessaire pour distinguer :

- le **mode commande** ;
- le **mode entrée** ;
- le texte littéral ;
- les caractères forcés comme spéciaux ;
- les données réinjectées dans le flot ;
- les données insérées sans réinterprétation.

Une simple substitution textuelle globale n’est donc pas suffisante pour l’ensemble des directives.

---

## Expansion dans les arguments des commandes

Toutes les commandes FREDPP déjà implémentées et futures doivent pouvoir bénéficier de l’expansion du flot lorsque la syntaxe historique le permet.

Exemples obligatoires :

```text
B(\S(nombuf))
R c:/fredpp/library/\S(procedure).fredpp
W c:/fredpp/library/\S(procedure).fredpp
```

D’autres combinaisons doivent fonctionner sans nécessiter de correctif spécifique dans chaque commande :

```text
G(\S(nom))
M(\S(destination))
ZG(\S(sortie))
```

Ces exemples ne signifient pas que toutes ces formes ont nécessairement la même grammaire historique ; ils illustrent la règle d’architecture : **si une position syntaxique accepte du texte construit dynamiquement, elle doit utiliser le moteur commun de flot**.

---

## Ordre de traitement

L’ordre de traitement est essentiel.

Une directive comme :

```text
\S(buffer)
```

ne doit pas être laissée telle quelle jusqu’au gestionnaire de fichiers ou de buffers.

Comportement attendu :

```text
R c:/fredpp/library/\S(procedure).fredpp
        |
        v
expansion de \S(procedure)
        |
        v
R c:/fredpp/library/EDT8.fredpp
        |
        v
parsing / exécution de R
```

Comportement incorrect :

```text
R
 |
 v
tentative d’ouverture littérale de :
c:/fredpp/library/\S(procedure).fredpp
```

Le même principe vaut pour `W`, `B(...)` et toute autre commande concernée.

---

## Littéral et caractère spécial : `\C` et `\O`

`\C` et `\O` sont complémentaires.

### `\C`

Force le caractère suivant à rester littéral.

Exemple conceptuel :

```text
\C\
```

doit permettre d’introduire un caractère `\` sans qu’il soit interprété comme le début d’une nouvelle directive de flot.

### `\O`

Produit l’effet inverse : il force le caractère suivant à retrouver sa signification spéciale.

Ce mécanisme devient particulièrement important à l’intérieur des contenus introduits littéralement par `\L` ou `\S`.

L’implémentation doit donc être capable de représenter la différence entre :

```text
caractère normal
caractère littéral
caractère forcé spécial
```

sans perdre cette information prématurément.

---

## Modèles : `\E`

`\E<nom_modèle>` dépend de la commande historique `E`.

La commande `E` associe une chaîne de caractères à un modèle ; `\E` permet ensuite de réinjecter cette chaîne dans le flot courant.

L’implémentation complète nécessite donc :

1. le stockage des modèles définis par `E` ;
2. leur recherche par nom ;
3. leur expansion via `\E` ;
4. la définition du comportement en cas de modèle inexistant ;
5. les tests d’utilisation d’un modèle dans les arguments d’autres commandes.

---

## Registres : `\N`

`\N<nom_registre>` insère la valeur d’un registre dans le flot courant.

Contrairement à une conversion naïve en chaîne, cette directive doit respecter le **format associé au registre**.

Elle dépend donc directement de la famille numérique `N` et notamment des fonctions de formatage telles que :

- base numérique ;
- nombre minimum de chiffres ;
- caractère de remplissage ;
- représentation associée au registre.

Exemple conceptuel :

```text
buffer\N(np)
```

doit insérer la représentation formatée de `np`, et non nécessairement sa simple valeur décimale brute.

---

## Lecture terminal : `\R`

`\R` suspend le traitement du flot pour accepter une ligne saisie au terminal.

Tous les caractères lus sont considérés littéralement.

Cette directive doit donc fonctionner aussi pendant l’exécution d’une procédure FRED.

Points à prévoir :

- lecture interactive depuis le terminal ;
- comportement en procédure ;
- traitement de la fin de ligne ;
- EOF ;
- interruption utilisateur ;
- absence de réinterprétation des caractères spéciaux de la réponse ;
- reprise correcte du flot après la lecture.

---

## Nom du fichier courant : `\W`

`\W` est remplacé par le nom du fichier associé au buffer courant.

Exemple conceptuel :

```text
JP!Fichier : \W!
```

L’implémentation nécessite une notion fiable d’association :

```text
buffer courant <-> fichier associé
```

Le comportement doit également être défini lorsqu’aucun fichier n’est associé au buffer.

---

## Récursivité et expansions imbriquées

Le moteur doit prévoir les expansions imbriquées.

Exemple déjà nécessaire :

```text
B(\S(nombuf))
```

Le contenu produit par `\S(nombuf)` devient l’argument de `B`.

Il faut donc définir explicitement :

- le nombre ou la stratégie de passes d’expansion ;
- les expansions autorisées dans le résultat d’une autre expansion ;
- la différence entre contenu réinterprétable et contenu littéral ;
- la détection des récursions infinies.

Exemple de risque :

```text
buffer A -> \B(B)
buffer B -> \B(A)
```

FREDPP doit éviter une récursion non bornée et produire une erreur contrôlée sans quitter brutalement l’interpréteur.

---

## Gestion des erreurs

Une erreur provenant du moteur de flot doit respecter le comportement de débogage prévu pour les procédures FREDPP.

Exemples :

- buffer inexistant ;
- modèle inexistant ;
- registre invalide ;
- récursion excessive ;
- fichier courant inexistant pour `\W` ;
- erreur de lecture terminal pour `\R`.

Lorsqu’une telle erreur survient pendant une procédure :

1. arrêter l’exécution de la procédure courante ;
2. afficher la partie restante pertinente du buffer de procédure ;
3. revenir au mode commande interactif ;
4. conserver les buffers et l’état utiles au débogage.

---

## État d’implémentation FREDPP

Cette table doit être mise à jour avec la matrice de compatibilité officielle.

| Directive | État actuel | Travail restant |
|---|---|---|
| `\B` | 🟡 Partiel | Revalider complètement les différences mode commande / mode entrée et l’intégration au moteur commun. |
| `\C` | ❌ À implémenter | Gestion du caractère suivant comme valeur littérale. |
| `\E` | ❌ À implémenter | Dépend du support complet de la commande `E` et des modèles. |
| `\L` | ❌ À implémenter | Injection littérale complète du buffer en conservant les `<nl>`. |
| `\N` | ❌ À implémenter | Dépend du moteur de registres et de leur formatage. |
| `\O` | ❌ À implémenter | Forçage du caractère suivant comme caractère spécial. |
| `\R` | ❌ À implémenter | Lecture terminal littérale au milieu du flot. |
| `\S` | 🟡 Partiel | Généraliser l’expansion à toutes les positions syntaxiques concernées, notamment arguments de `R`, `W`, `B(...)`, etc. |
| `\W` | ❌ À implémenter | Substitution par le fichier associé au buffer courant. |

---

## Tests minimaux à prévoir

### `\B`

```text
\B(buffer)
```

Tester séparément :

- mode commande ;
- mode entrée ;
- buffer vide ;
- buffer multilignes ;
- commandes multiples ;
- buffer inexistant ;
- imbrication de buffers.

### `\C`

Tester la protection de chaque caractère spécial utilisé par FREDPP.

### `\E`

Tester la définition d’un modèle puis son expansion dans différents arguments de commandes.

### `\L`

Tester un buffer contenant :

- des `\` ;
- des parenthèses ;
- des séparateurs ;
- des caractères spéciaux FRED ;
- plusieurs lignes.

Aucun de ces caractères ne doit être réinterprété.

### `\N`

Tester plusieurs valeurs et plusieurs formats de registre.

### `\O`

Tester le retour volontaire à une interprétation spéciale dans un contexte littéral.

### `\R`

Tester :

- texte simple ;
- caractères spéciaux ;
- ligne vide ;
- EOF ;
- exécution depuis une procédure.

### `\S`

Cas obligatoires de non-régression :

```text
B(\S(nombuf))
R c:/fredpp/library/\S(procedure).fredpp
W c:/fredpp/library/\S(procedure).fredpp
```

Tester également :

- buffer vide ;
- buffer multilignes ;
- suppression de tous les `<nl>` ;
- caractères spéciaux conservés littéralement ;
- plusieurs `\S` dans la même entrée ;
- expansion au début, au milieu et à la fin d’un argument.

### `\W`

Tester :

- chemin Windows ;
- fichier associé au buffer courant ;
- changement de buffer ;
- buffer sans fichier associé.

---

## Tests transversaux

Au-delà des tests unitaires de chaque directive, FREDPP doit disposer d’une batterie de tests démontrant que le moteur de flot est réellement transversal.

Exemples :

```text
B(\S(nombuf))
R c:/fredpp/library/\S(procedure).fredpp
W c:/fredpp/library/\S(procedure).fredpp
```

Puis, lorsque les fonctions correspondantes seront disponibles, tester également `\E`, `\N` et `\W` dans les arguments des différentes familles de commandes.

L’objectif n’est pas de créer une liste de cas spéciaux dans les gestionnaires de commandes, mais de prouver qu’une nouvelle commande FREDPP bénéficie automatiquement du moteur de flot dès lors qu’elle utilise le pipeline standard.

---

## Exigence architecturale pour la v1.0.0

Avant la v1.0.0 :

- les neuf directives historiques doivent être implémentées ou faire l’objet d’une divergence explicitement documentée ;
- le moteur doit être commun à toutes les commandes ;
- les expansions dans les arguments doivent être validées ;
- les contenus littéraux ne doivent jamais être réinterprétés involontairement ;
- les expansions imbriquées doivent être maîtrisées ;
- les erreurs doivent revenir proprement au REPL lorsqu’elles surviennent dans une procédure ;
- les procédures historiques de référence doivent servir de tests d’intégration.

La compatibilité du mode « flot » doit être considérée comme un **critère majeur de compatibilité FRED**, au même titre que la couverture des 103 commandes historiques.

---

## Résumé

Le mode « flot » permet à FRED de construire des commandes à partir de données dynamiques :

```text
buffers
modèles
registres
terminal
fichier courant
```

Cette capacité permet notamment des constructions comme :

```text
B(\S(nombuf))
```

et constitue l’une des forces fondamentales de FREDPP.

Pour cette raison, le moteur de flot doit rester **centralisé, transversal et indépendant des commandes particulières**.
