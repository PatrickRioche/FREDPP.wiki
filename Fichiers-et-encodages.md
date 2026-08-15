# Fichiers et encodages

FREDPP modernise les entrées-sorties de FRED tout en conservant les commandes historiques principales.

## Lire un fichier : `R`

`R` est disponible pour lire un fichier dans le cadre actuellement pris en charge par FREDPP.

Le lecteur sait détecter notamment :

- ASCII ;
- UTF-8 ;
- BOM UTF-8.

Les formes historiques avancées de `R`, notamment certaines listes de fichiers et variantes d’adressage, restent à compléter.

## Écrire : `W`

```text
W
```

écrit le buffer ou la plage selon le contexte et le fichier associé.

### Forcer l’ASCII : `WA`

```text
WA
```

force une sortie ASCII et refuse les caractères qui ne peuvent pas être représentés.

### Écrire en UTF-8 : `WU`

```text
WU
```

est une **extension FREDPP** : elle écrit en UTF-8 sans BOM.

### `WB`

`WB` garde sa signification historique d’écriture BCD/GCOS. FREDPP reconnaît cette forme mais l’indique explicitement comme non prise en charge sur les plateformes modernes actuelles.

## Fin de ligne et réécriture

FREDPP conserve, lors d’une réécriture complète prise en charge :

- `LF` ou `CRLF` ;
- la présence ou l’absence de fin de ligne finale ;
- l’association du fichier au buffer ;
- son encodage connu ;
- l’état propre / modifié du buffer.

## Quitter en sécurité

```text
Q
```

refuse de quitter lorsqu’un buffer contient des modifications non enregistrées.

```text
QQ
```

force la sortie immédiate.

## Fonctions historiques encore à compléter

Parmi les éléments historiques ou avancés encore suivis :

- `WX` et ses statistiques ;
- listes avancées de fichiers pour `R` ;
- encodages historiques autres qu’ASCII ;
- sous-systèmes GCOS/TSS qui n’ont pas d’équivalent direct moderne.

Voir aussi [[Compatibilite-historique]].
