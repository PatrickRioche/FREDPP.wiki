# Limites et garde-fous de FREDPP

## Présentation

FREDPP cherche à reproduire le comportement utile du FRED historique tout en restant robuste sur un environnement moderne.

Certaines limites sont donc nécessaires pour :

- empêcher les récursions infinies ;
- éviter les expansions de flot non bornées ;
- conserver un comportement déterministe ;
- permettre un retour propre au mode commande en cas d’erreur ;
- éviter d’introduire des limites arbitraires lorsqu’aucune contrainte historique ou technique ne les justifie.

Cette page recense les **limites connues, décidées ou à confirmer** de FREDPP.

> **Principe général**
>
> FREDPP ne doit pas introduire de limite artificielle sans raison.
> Lorsqu’une limite est nécessaire pour la sûreté du moteur, elle doit être :
>
> 1. explicite ;
> 2. documentée ;
> 3. testée ;
> 4. accompagnée d’une erreur contrôlée ;
> 5. cohérente entre les différents sous-systèmes.

---

## Statuts utilisés

| Statut | Signification |
|---|---|
| ✅ | Limite retenue / appliquée |
| 🟡 | Limite ou comportement à homogénéiser avant la v1.0.0 |
| 📜 | Limite issue du comportement ou de la documentation historique |
| ⚪ | Aucune limite fixe documentée à ce jour |

---

# 1. Profondeur du mode « flot »

## Limite retenue : 256 niveaux

La profondeur maximale du moteur de flot FREDPP est fixée à :

```text
256 niveaux
```

Cette limite concerne les empilements et imbrications nécessaires au traitement des directives de flot, notamment :

```text
\B(...)
\S(...)
```

et, à terme, les autres directives utilisant le même mécanisme transversal.

Exemple :

```text
\S(\S(\S(...)))
```

Une expansion nécessitant plus de 256 niveaux doit être interrompue par une erreur contrôlée.

Message recommandé :

```text
error: maximum flow expansion depth exceeded (256)
```

### Pourquoi 256 ?

256 niveaux offrent une marge très supérieure aux besoins normaux d’une procédure FRED tout en empêchant une récursion accidentelle d’épuiser les ressources du processus.

La même valeur doit être utilisée partout où cela est possible afin d’éviter des limites différentes selon le chemin d’exécution.

---

# 2. Imbrication des procédures et `\B`

## Limite retenue : 256 niveaux

L’exécution imbriquée de buffers de procédures est également limitée à :

```text
256 niveaux
```

Exemple :

```text
A -> \B(B)
B -> \B(C)
C -> \B(D)
...
```

Le moteur doit interrompre l’exécution lorsque la profondeur maximale est atteinte.

Le moteur de procédures possède déjà un garde-fou de profondeur et signale actuellement :

```text
maximum procedure buffer-flow depth exceeded
```

À terme, la gestion de la profondeur du moteur de procédures et celle du moteur de flot devront être cohérentes.

---

# 3. Détection des cycles

## Objectif : détecter un cycle avant d’atteindre 256 niveaux

La limite de 256 constitue un **filet de sécurité**, mais elle ne doit pas remplacer une détection explicite des cycles lorsque celle-ci est possible.

Exemple :

```text
A -> \B(B)
B -> \B(A)
```

FREDPP ne devrait pas attendre 256 appels avant de comprendre que la chaîne est circulaire.

Le comportement cible est une erreur du type :

```text
error: recursive flow expansion detected: A -> B -> A
```

Même principe pour :

```text
A -> \B(A)
```

ou toute autre chaîne récursive directement identifiable.

### Règle

- **détection de cycle anticipée** lorsque possible ;
- **limite de 256 niveaux** comme protection générale restante.

---

# 4. Directives imbriquées

Les arguments d’une directive de flot peuvent eux-mêmes dépendre d’une autre expansion lorsque la syntaxe FRED l’autorise.

Exemple :

```text
\S(\S(nom_du_buffer))
```

Si :

```text
nom_du_buffer = doc1
doc1 = BONJOUR
```

le traitement attendu est :

```text
\S(\S(nom_du_buffer))
      ↓
\S(doc1)
      ↓
BONJOUR
```

Cette évaluation compte dans la profondeur générale du flot.

## Littéralité du résultat

Une distinction fondamentale doit être conservée.

Si :

```text
nom_du_buffer = doc1
doc1 = \S(autre)
autre = INTERDIT
```

alors :

```text
\S(\S(nom_du_buffer))
```

doit produire :

```text
\S(autre)
```

et **non** :

```text
INTERDIT
```

car le contenu injecté par `\S` est littéral.

La profondeur doit donc mesurer les **évaluations nécessaires à la résolution des directives**, sans provoquer de seconde expansion du contenu explicitement littéral.

---

# 5. Limite des messages `JM` / `JP`

## Limite historique : 2000 caractères

Les messages `JM` et `JP` utilisent une limite historique de :

```text
2000 caractères
```

Cette limite doit être contrôlée :

1. sur le message directement fourni ;
2. après expansion du flot.

Exemple :

```text
JM!message!
JP!message!
```

Une expansion telle que :

```text
JM!\S(message)!
```

ne doit pas permettre de contourner la limite en produisant plus de 2000 caractères après expansion.

Messages d’erreur attendus ou équivalents :

```text
J message exceeds historical 2000-character limit
```

et :

```text
expanded J message exceeds historical 2000-character limit
```

Cette limite est conservée pour compatibilité historique.

---

# 6. Taille des buffers

## Aucune limite arbitraire fixée actuellement

FREDPP ne doit pas imposer, sans justification, un nombre maximal de lignes ou de caractères dans un buffer.

Statut :

```text
⚪ aucune limite fonctionnelle fixe documentée
```

Les limites pratiques proviennent actuellement des ressources disponibles sur la machine et des structures de données utilisées par FREDPP.

Si une limite de sécurité devait être introduite ultérieurement, elle devrait :

- répondre à un problème réel ;
- être suffisamment élevée pour ne pas casser les usages historiques ;
- être configurable si cela présente un intérêt ;
- être documentée ici.

---

# 7. Nombre de buffers

## Aucune limite arbitraire fixée actuellement

Aucun plafond fonctionnel fixe ne doit être introduit uniquement pour reproduire les contraintes matérielles de GCOS/TSS si elles n’ont plus de sens dans FREDPP.

Statut :

```text
⚪ aucune limite fixe documentée
```

Le nombre de buffers reste limité en pratique par les ressources disponibles.

Une éventuelle incompatibilité avec une limite historique devra être documentée comme une divergence volontaire.

---

# 8. Longueur des lignes

## Aucune limite moderne arbitraire décidée

FREDPP utilise des chaînes modernes et ne doit pas reproduire automatiquement une ancienne limite de longueur de ligne liée au terminal ou au système GCOS/TSS.

Statut :

```text
⚪ à documenter si une limite historique s’avère fonctionnellement importante
```

Une limite historique ne sera reproduite que si elle affecte réellement :

- la syntaxe ;
- le comportement des procédures ;
- la compatibilité d’un corpus FRED existant.

---

# 9. Taille des fichiers

## Pas de limite FREDPP spécifique actuellement

Les commandes de lecture et d’écriture ne doivent pas imposer de taille maximale arbitraire au seul motif que le FRED historique fonctionnait sur une architecture plus contrainte.

Statut :

```text
⚪ limite pratique dépendante du système et de la mémoire disponible
```

Des protections pourront être ajoutées si des tests montrent un risque réel de consommation excessive de ressources.

---

# 10. Longueur des noms de buffers

## FRED historique : 15 caractères maximum

Le référentiel historique FRED limite le nom d’un buffer à :

```text
15 caractères
```

Cette limite reste la référence de **compatibilité FRED historique**.

## Extension FREDPP : 64 caractères maximum

FREDPP étend volontairement cette limite à :

```text
64 caractères
```

La règle devient donc :

```text
1 à 15 caractères  -> compatible FRED historique
16 à 64 caractères -> extension FREDPP
plus de 64         -> erreur
```

Cette extension permet d’utiliser des noms explicites dans un environnement moderne sans imposer les contraintes matérielles de l’environnement historique.

Exemples :

```text
B(doc1)                                  # compatible FRED
B(buffer_procedure_conversion_fichier)   # extension FREDPP
```

## Validation après expansion du flot

La limite doit être contrôlée sur le **nom effectivement résolu**, et non seulement sur le texte source.

Exemple :

```text
B(\S(nombuf))
```

Si `nombuf` contient un nom de buffer, le résultat de l’expansion doit être contrôlé avant utilisation :

```text
nom résolu <= 64 caractères -> accepté
nom résolu > 64 caractères  -> erreur
```

Même principe pour une expression imbriquée telle que :

```text
\S(\S(nom_du_buffer))
```

La validation porte sur chaque nom de buffer effectivement résolu par le moteur de flot.

Message recommandé :

```text
error: buffer name exceeds FREDPP limit of 64 characters
```

## Compatibilité

Un nom de buffer de 16 à 64 caractères est valide dans FREDPP, mais ne doit pas être présenté comme compatible avec un interpréteur FRED historique.

Cette différence constitue une **extension volontaire FREDPP**.

---

# 10 bis. Longueur des noms de modèles et registres

Les limites des modèles et registres doivent être vérifiées séparément dans le référentiel historique avant de leur appliquer une extension FREDPP.

Statut :

```text
⚪ à confirmer historiquement
```

FREDPP ne doit pas supposer automatiquement que les mêmes limites que pour les buffers s’appliquent à ces objets.

---

# 11. Taille du résultat d’une expansion de flot

## Garde-fou à définir avant la v1.0.0

La profondeur de 256 protège contre une récursion infinie, mais ne protège pas nécessairement contre une **explosion de taille**.

Exemple conceptuel :

```text
A -> très grand contenu
B -> combinaison répétée de A
C -> combinaison répétée de B
```

Une chaîne d’expansions valide peut donc générer un volume de texte très important sans dépasser 256 niveaux.

Statut :

```text
🟡 garde-fou à étudier
```

Avant la v1.0.0, il faudra décider si FREDPP doit disposer :

- d’une taille maximale d’expansion ;
- d’un budget cumulé de caractères produits ;
- ou uniquement d’une protection basée sur les ressources disponibles.

Aucune valeur arbitraire n’est fixée tant que ce besoin n’a pas été mesuré.

---

# 12. Nombre de commandes sur une même entrée

## Pas de plafond arbitraire défini

Lorsque la grammaire permet l’enchaînement de plusieurs commandes, FREDPP ne doit pas fixer un nombre maximal artificiel sans raison historique ou technique.

Statut :

```text
⚪ pas de limite fixe documentée
```

Les mécanismes normaux de profondeur et de taille restent applicables.

---

# 13. Erreurs et dépassement de limite dans une procédure

Atteindre une limite ne doit jamais provoquer une fermeture brutale de FREDPP.

Lorsqu’un dépassement survient pendant une procédure, le comportement cible est :

1. arrêter l’exécution de la procédure courante ;
2. signaler précisément la limite atteinte ;
3. afficher le contexte restant utile au diagnostic ;
4. revenir au mode commande interactif ;
5. conserver les buffers et l’état nécessaires au débogage.

Exemple :

```text
error: maximum flow expansion depth exceeded (256)
```

puis retour au prompt FREDPP.

---

# 14. Limites communes plutôt que limites locales

Une même notion ne doit pas posséder des limites différentes selon les commandes.

À éviter :

```text
\S dans G      -> profondeur 32
\S dans R      -> profondeur 64
\S dans JM     -> profondeur 128
\B             -> profondeur 256
```

Architecture cible :

```text
moteur de flot commun
        |
        +-- limite de profondeur commune : 256
        +-- détection des cycles
        +-- suivi de la littéralité
        +-- gestion commune des erreurs
```

Cette règle vaut pour les commandes actuelles comme pour les commandes futures.

---

# 15. Tableau récapitulatif

| Élément | Limite / politique | Statut |
|---|---:|---|
| Profondeur du moteur de flot | 256 niveaux | ✅ |
| Imbrication de procédures / `\B` | 256 niveaux | ✅ |
| Cycle récursif identifiable | Détection anticipée | 🟡 |
| `JM` / `JP` | 2000 caractères | 📜 |
| `JM` / `JP` après expansion | 2000 caractères | 📜 |
| Nombre de buffers | Pas de limite fixe FREDPP | ⚪ |
| Taille d’un buffer | Pas de limite fixe FREDPP | ⚪ |
| Longueur d’une ligne | Pas de limite moderne fixée | ⚪ |
| Taille d’un fichier | Pas de limite FREDPP spécifique | ⚪ |
| Nom de buffer | 15 caractères historique / 64 FREDPP | ✅ |
| Nom de modèle | À vérifier historiquement | ⚪ |
| Nom de registre | À vérifier historiquement | ⚪ |
| Taille totale d’une expansion | À étudier avant v1.0.0 | 🟡 |
| Nombre de commandes enchaînées | Pas de plafond arbitraire | ⚪ |

---

# 16. Règle de compatibilité historique

Les limites historiques doivent être classées en deux catégories.

## Limites sémantiques

Elles influencent le comportement du langage et doivent normalement être conservées.

Exemple :

```text
limite historique des messages JM / JP
```

## Limites matérielles historiques

Elles provenaient uniquement de l’environnement GCOS/TSS ou du matériel de l’époque.

Elles ne doivent pas être reproduites automatiquement dans FREDPP.

Exemples possibles :

```text
taille mémoire disponible
taille physique d’un périphérique
contraintes propres à un terminal ancien
```

Une différence de ce type doit être documentée comme une **modernisation volontaire**, et non comme une incompatibilité accidentelle.

---

# 17. Critère avant la v1.0.0

Avant la publication de FREDPP v1.0.0 :

- toutes les limites réellement imposées par le code doivent être recensées ;
- chaque limite doit avoir un test de frontière ;
- chaque dépassement doit produire une erreur contrôlée ;
- les limites de flot doivent être centralisées ;
- la profondeur maximale commune doit être de 256 ;
- la détection des cycles doit être mise en œuvre lorsqu’elle est fiable ;
- la politique concernant la taille maximale d’une expansion doit être décidée ;
- aucune limite héritée de GCOS/TSS ne doit être reproduite sans justification ;
- la limite des noms de buffers doit rester 15 caractères pour la compatibilité historique et 64 caractères pour FREDPP ;
- les divergences volontaires doivent être documentées.

---

## Voir aussi

- [Directives mode « flot »](Directives-mode-flot)
- [Compatibilité historique](Compatibilite-historique)
- [Procédures FREDPP](Procedures-FREDPP)
- [Registres et flot](Registres-et-flot)
