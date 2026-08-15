# Premiers pas

Cette page présente le fonctionnement interactif minimal de FREDPP.

## Démarrage

Le bandeau de FREDPP v0.0.18 indique notamment :

```text
FREDPP v0.0.18 - Type ? for FRED help; type ?: for FREDPP commands; type Q or QQ to exit.
```

## Comprendre les buffers

FRED travaille avec des **buffers** de lignes. Un buffer possède notamment :

- une ligne courante, notée `.` ;
- une dernière ligne, notée `$` ;
- éventuellement un fichier associé ;
- un état indiquant s’il a été modifié.

La référence historique emploie les conventions suivantes :

```text
.   ligne courante
$   dernière ligne du buffer
(.) commande appliquée à la ligne courante par défaut
(.,.) commande pouvant recevoir une adresse ou une plage
[ ] élément optionnel dans une syntaxe documentaire
```

## Aide

```text
?          index FRED
?:         index FREDPP
?version   version de l’exécutable
```

L’aide détaillée d’une commande FRED s’obtient avec `?commande`, par exemple :

```text
?p
?s
?q
```

## Quelques commandes de base

### Afficher

```text
P
```

`P` imprime la ligne ou la plage désignée.

L’alias historique :

```text
*
```

équivaut à l’affichage de tout le buffer (`1,$P`).

### Ajouter du texte

```text
A texte
```

Ajoute du texte après la ligne courante.

### Insérer du texte

```text
I texte
```

Insère du texte avant la ligne courante.

### Remplacer

```text
C texte
```

Remplace la ou les lignes sélectionnées.

### Supprimer

```text
D
```

Supprime la ligne ou la plage sélectionnée.

### Changer de buffer

```text
B(nom)
```

Sélectionne le buffer indiqué et le crée s’il n’existe pas.

### Substituer dans une ligne

```text
S/ancien/nouveau/
```

La commande `S` remplace les occurrences correspondant au modèle.

## Quitter

```text
Q
```

effectue un arrêt normal et refuse de quitter si un buffer contient des modifications non enregistrées.

```text
QQ
```

force l’arrêt immédiat.

## Effacer l’écran

Extension FREDPP v0.0.18 :

```text
:cls
```

Voir [[Commandes-FRED]] pour la vue d’ensemble complète.
