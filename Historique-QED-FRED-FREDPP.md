# Histoire et auteurs — QED, FRED et FREDPP

FREDPP s’inscrit dans une filiation d’éditeurs de texte programmables qui remonte à **QED**.

Cette page distingue les **auteurs des logiciels**, les **adaptations successives** et les **travaux de documentation**, afin de ne pas attribuer à une seule personne l’ensemble d’une lignée construite sur plusieurs systèmes et dans plusieurs institutions.

## Filiation générale

```text
QED (Berkeley)
    ↓
QED — variantes Bell Labs / CTSS / Multics / GECOS
    ↓
FRED — University of Waterloo
    ↓
FREDPP — réimplémentation moderne
```

La filiation fonctionnelle retenue par le projet FREDPP reste :

```text
QED → FRED → FREDPP
```

Les variantes CTSS, Multics et GECOS de QED constituent des étapes importantes de cette histoire.

---

## QED

### Création originale

Le **QED Text Editor** a été créé à l’Université de Californie à Berkeley pour le système de temps partagé du **SDS 940**.

**Auteurs originaux :**

- **Butler Lampson**
- **L. Peter Deutsch**

Cette première version est à l’origine de la famille d’éditeurs QED.

### Développements aux Bell Labs

Après avoir utilisé QED à Berkeley, **Ken Thompson** en réalisa une nouvelle version pour **CTSS** aux Bell Labs.

Cette version introduisit notamment l’utilisation des **expressions régulières** pour la recherche et la substitution. Elle conserva aussi des idées essentielles pour la suite de la lignée :

- édition orientée lignes ;
- buffers multiples ;
- déplacement et copie de texte entre buffers ;
- possibilité d’exécuter le contenu d’un buffer comme des commandes.

Ken Thompson réalisa ensuite une version de QED pour **Multics**.

**Dennis Ritchie** développa de son côté une version pour **GE-TSS / GECOS** aux Bell Labs.

QED ne doit donc pas être associé à un seul auteur : son histoire comprend une création originale à Berkeley puis plusieurs réimplémentations majeures.

### Principaux auteurs associés à QED

| Personne | Contribution |
|---|---|
| **Butler Lampson** | Co-auteur du QED original sur SDS 940 |
| **L. Peter Deutsch** | Co-auteur du QED original sur SDS 940 |
| **Ken Thompson** | Réimplémentations CTSS puis Multics ; expressions régulières |
| **Dennis Ritchie** | Version QED pour GE-TSS / GECOS |

Les travaux de QED influencèrent ensuite plusieurs éditeurs Unix, notamment `ed`, puis indirectement `sed`, `ex` et `vi`.

---

## FRED

**FRED** (*FRiendly EDitor*) est un descendant de QED développé à l’**University of Waterloo** pour les environnements Honeywell/GCOS.

Les manuels historiques FRED conservés dans le projet indiquent explicitement que FRED :

- a été écrit à l’Université de Waterloo ;
- a été écrit par **P. J. Fraser** ;
- tire ses origines de QED ;
- doit être considéré comme un **descendant de QED**, et non comme une simple nouvelle version de QED.

### Auteur

**P. J. Fraser — University of Waterloo**

FRED reprend plusieurs idées caractéristiques de la famille QED, notamment :

- les buffers ;
- les commandes orientées lignes ;
- les modèles ;
- les registres ;
- les sauts et labels ;
- les directives de flot ;
- l’exécution de buffers comme programmes.

FRED devient toutefois un langage d’édition suffisamment différent pour posséder sa propre syntaxe, ses propres commandes et son propre environnement de programmation.

### Documentation historique

Les documents conservés dans le projet montrent également plusieurs étapes de transmission documentaire :

- documentation originale et fichiers `EXPL FRED` de l’**University of Waterloo** ;
- copyright University of Waterloo, notamment sur des documents FRED de la fin des années 1980 ;
- supports français **Bull S.A.** de 1992 ;
- certains supports de formation Bull conservés portent la mention **`RIOCHE.P`**.

Il faut distinguer ces travaux de documentation et de formation de la création du logiciel FRED lui-même, attribuée dans les manuels à **P. J. Fraser**.

---

## FREDPP

**FREDPP** est une réimplémentation moderne en **C++20** de l’éditeur FRED historique.

Le projet vise à préserver le comportement historique documenté lorsque celui-ci est pertinent et reproductible, tout en apportant :

- portabilité sur les systèmes modernes ;
- architecture C++ moderne ;
- tests automatisés ;
- documentation intégrée ;
- support moderne des fichiers et encodages ;
- procédures FREDPP compatibles avec la philosophie de programmation historique de FRED.

### Auteur et développement

Le fichier `AUTHORS` officiel du dépôt FREDPP crédite :

- **Patrick Rioche** — *Founder and Lead Developer* ;
- **OpenAI ChatGPT** — assistance aux discussions d’architecture, à la documentation et au support de revue de code.

Cette attribution concerne **FREDPP uniquement**. Elle ne modifie pas l’attribution historique de QED ou de FRED.

---

## Résumé de la filiation et des auteurs

| Projet / étape | Période | Auteurs / contributeurs principaux | Institution / environnement |
|---|---|---|---|
| **QED original** | années 1960 | Butler Lampson, L. Peter Deutsch | Berkeley, SDS 940 |
| **QED CTSS** | années 1960 | Ken Thompson | Bell Labs / MIT CTSS |
| **QED Multics** | années 1960 | Ken Thompson | Bell Labs / Multics |
| **QED GECOS** | fin des années 1960 | Dennis Ritchie | Bell Labs / GE-TSS-GECOS |
| **FRED** | génération suivante | P. J. Fraser | University of Waterloo / Honeywell GCOS |
| **Documentation FRED française conservée** | 1992 | Bull S.A. ; supports portant notamment `RIOCHE.P` | Bull / GCOS8 |
| **FREDPP** | projet moderne | Patrick Rioche | C++20 / Windows, Linux, macOS |
| **Assistance FREDPP** | projet moderne | OpenAI ChatGPT | architecture, documentation, revue de code |

---

## Continuité technique

La continuité entre ces générations ne signifie pas qu’elles soient identiques.

### QED

QED apporte les fondations : édition par lignes, buffers, programmation par commandes et, dans les versions Bell Labs, expressions régulières.

### FRED

FRED reprend cette philosophie mais développe son propre langage d’édition et de programmation, adapté à TSS/GCOS et enrichi de commandes, registres, modèles et directives de flot.

### FREDPP

FREDPP ne cherche pas à émuler matériellement GCOS/TSS. Il cherche à **réimplémenter la sémantique observable de FRED** sur des systèmes modernes, en conservant autant que possible la syntaxe et les comportements historiquement documentés.

---

## Sources historiques utilisées par le projet

La documentation FRED conservée dans le projet constitue la source de référence fonctionnelle pour la compatibilité FREDPP.

Pour QED, une source historique importante est le texte de **Dennis Ritchie, _An incomplete history of the QED Text Editor_**, qui retrace la création du QED original par Butler Lampson et Peter Deutsch ainsi que les versions ultérieures de Ken Thompson et Dennis Ritchie.

Pour FRED, les manuels conservés indiquent explicitement **P. J. Fraser, University of Waterloo** comme auteur.

Pour FREDPP, l’attribution actuelle est conservée dans le fichier `AUTHORS` du dépôt GitHub officiel.

Voir aussi :

- [[Reference-historique-FRED]]
- [[Compatibilite-historique]]
- [[Architecture]]
- [[Procedures-FREDPP]]
