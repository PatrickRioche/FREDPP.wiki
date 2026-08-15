# FREDPP — Wiki officiel

![FREDPP](https://raw.githubusercontent.com/PatrickRioche/FREDPP/main/logoFredpp.png)

**FREDPP** est une réimplémentation moderne en **C++20** de l’éditeur de texte historique **FRED**, avec pour objectifs la compatibilité historique, la portabilité et la validation automatisée.

> **État documenté : FREDPP v0.0.18**
> Pour connaître l’identité exacte de votre exécutable, lancez `?version` dans FREDPP.

## Filiation

**QED → Multics QED → FRED → FREDPP**

FREDPP conserve la syntaxe et les comportements historiques lorsqu’ils sont documentés et reproductibles sur des systèmes modernes. Les manuels historiques restent la référence fonctionnelle ; les extensions propres à FREDPP sont explicitement distinguées.

## Commencer

- [[Installation]] — télécharger ou compiler FREDPP.
- [[Premiers-pas]] — ouvrir l’éditeur et exécuter les premières commandes.
- [[Commandes-FRED]] — vue d’ensemble des commandes actuellement disponibles.
- [[Procedures-FREDPP]] — scripts `.fredpp`, buffers système, labels et sauts.
- [[Fichiers-et-encodages]] — lecture, écriture, ASCII et UTF-8.
- [[Registres-et-flot]] — registres numériques et directives de flot.

## Programmation FRED

- [[Structures-de-programmation-FRED]] — conventions d’écriture et structures de base.
- [[Conditions-FRED]] — `Si-Alors-FinSi` et `Si-Alors-Sinon-FinSi`.
- [[Boucles-FRED]] — `Tant que` et `Répéter jusqu’à`.
- [[Sous-programmes-FRED]] — exécution de commandes contenues dans un buffer.

## Documentation de référence

- [[Reference-historique-FRED]] — organisation de la référence historique FRED.
- [[Compatibilite-historique]] — principes de compatibilité et différences assumées.
- [[Architecture]] — architecture interne de FREDPP.
- [[Developpement-et-tests]] — compilation, tests et politique de release.
- [[FAQ]] — réponses rapides aux questions fréquentes.

## Aide intégrée

Dans FREDPP v0.0.18 :

```text
?             index des commandes et options FRED disponibles
?commande     documentation détaillée d’une commande FRED
?:            commandes, outils et informations propres à FREDPP
?version      version, commit Git et état des sources
?procedure    aide sur les procédures FREDPP
?wu           extension d’écriture UTF-8 de FREDPP
```

L’aide interactive utilise un pager dans un terminal : `Page Up`, `Page Down`, puis `Q` pour revenir à FREDPP.

## Important : historique ≠ implémenté

La référence FRED décrit davantage de commandes que FREDPP n’en implémente actuellement. Une construction présentée dans la page de référence historique n’est donc **pas automatiquement disponible** dans la version courante.

Le Wiki indique autant que possible si une fonctionnalité est :

- **disponible** dans FREDPP ;
- **partiellement disponible** ;
- **historique / à implémenter** ;
- ou une **extension FREDPP**.

## Liens du projet

- Dépôt : `github.com/PatrickRioche/FREDPP`
- Releases : `github.com/PatrickRioche/FREDPP/releases`
- Feuille de route : `ROADMAP.md`
- Changelog : `CHANGELOG.md`
- État détaillé des commandes : `docs/project/COMMAND_STATUS.md`
