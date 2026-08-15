# Référence historique FRED

Cette page résume l’organisation du **Sommaire de référence FRED** historique utilisé comme source de compatibilité pour FREDPP.

Elle décrit la **cible historique**, pas uniquement les fonctions déjà implémentées.

## Règles de syntaxe

La référence définit notamment :

```text
(.)     commande appliquée à la ligne courante par défaut
(.,.)   commande appliquée à une ligne ou une plage
<bl>    espace
<nl>    ligne suivante / Enter
<cr>    retour chariot
.       ligne courante
$       dernière ligne du buffer
[ITEM]  élément optionnel
A|B     choix entre plusieurs formes
```

Les commandes ne nécessitant pas de `<nl>` peuvent historiquement être placées les unes à la suite des autres sur la même ligne.

## Commandes principales historiques

| Famille | Syntaxe / rôle historique |
|---|---|
| `A` | Append : insertion après la ligne courante |
| `B` | Positionnement sur un buffer |
| `C` | Change : remplacement de lignes |
| `D` | Delete : suppression |
| `E` | Définition d’un modèle |
| `F` | Facts : informations diverses |
| `G` | Global |
| `I` | Insertion avant la ligne courante |
| `J` | Jumps et messages |
| `K` | Copie de lignes vers un buffer |
| `L` | Liste d’un fichier |
| `M` | Move : déplacement vers un buffer |
| `N` | Registres numériques |
| `O` | Options |
| `P` | Print |
| `Q` | Quit |
| `R` | Read |
| `S` | Substitution |
| `T` | Test de modèle |
| `U` | Until / répétition |
| `V` | Void / annulation |
| `W` | Write |
| `Y` | Why : description de la dernière erreur |
| `Z` | Famille Zap |

## Famille `J`

La référence décrit notamment :

```text
JM message
JP message
JE message
JO[T|F]
JB[T|F]
J<label>[T|F]
J[T|F]
```

FREDPP implémente déjà `JM`, `JP`, les labels `@(label)` et les sauts `J(label)`, `J(label)T/F`. Les autres formes restent à suivre selon la progression du projet.

## Famille `N`

La référence historique comprend les affectations, opérations arithmétiques, opérations bit à bit, tests, formatage et accès à `.` ou `$`.

FREDPP v0.0.17 a commencé cette famille avec un premier sous-ensemble.

## Famille `Z`

La référence historique contient notamment :

```text
Z
ZA
ZB
ZC
ZD
ZG
ZI
ZK
ZL
ZM
ZO
ZP
ZR
ZS
ZT
ZU
ZV
ZW
```

FREDPP dispose actuellement de `Z` et de `ZG`; les autres sous-commandes doivent être considérées comme historiques tant qu’elles ne sont pas explicitement annoncées comme disponibles.

## Commandes spéciales historiques

Le manuel décrit également :

```text
!     commande système
"     commentaire
#     impression du registre compteur
=     numéro de ligne courante
:     impression d’une fenêtre
\     attente
```

FREDPP implémente déjà `!` et `"`. Attention : `:cls` est une commande **FREDPP moderne** et non la commande `:` historique ci-dessus.

## Directives de flot

La référence historique contient :

```text
\B
\C
\E
\L
\N
\O
\R
\S
\W
```

FREDPP prend actuellement en charge `\B(buffer)` et `\S(buffer)` dans son moteur de procédures.

## Modèles

La référence historique décrit notamment :

- `^` et `$` pour les limites de ligne ;
- `.` pour un caractère ;
- `+` et `*` pour les répétitions ;
- `|` pour l’alternative ;
- `( )` pour les groupes ;
- `[ ]` pour les classes ;
- `{ }` pour les captures utilisées par la substitution ;
- `//` pour le dernier modèle rencontré.

Le niveau exact de prise en charge doit être vérifié commande par commande dans FREDPP.

## Adresses de ligne

La référence reconnaît notamment :

```text
nombre
$
.
+nombre
-nombre
/modele/
-/modele/
adresse+nombre
adresse-nombre
^
*
&
```

FREDPP possède un parseur d’adresses dédié et implémente progressivement cette grammaire historique.

## Programmes FRED

Le bootstrap historique prévoit :

- un nom de programme et des arguments ;
- `B(0)` pour les arguments ;
- `B(.)` pour le programme ;
- `B(d)` pour la date ;
- `B(t)` pour l’heure ;
- `B(u)` pour l’utilisateur ;
- une phase d’initialisation avant l’exécution principale.

Cette structure constitue la base du moteur moderne de procédures FREDPP.

## Limites historiques

Le manuel original mentionne des contraintes propres à son environnement, comme une longueur maximale de ligne et des particularités TSS/GCOS. FREDPP ne doit pas reproduire artificiellement une limite devenue inutile sauf lorsqu’elle est nécessaire à la compatibilité observable.

Voir [[Compatibilite-historique]] et [[Commandes-FRED]].
