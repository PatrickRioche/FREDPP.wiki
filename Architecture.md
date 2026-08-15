# Architecture de FREDPP

FREDPP est organisé autour d’une chaîne de traitement qui sépare nettement l’analyse syntaxique de l’exécution.

## Chaîne principale

```text
FlowEngine
    ↓
CharacterStream
    ↓
Lexer
    ↓
TokenStream
    ↓
AddressParser / PatternParser / CommandParser
    ↓
AST
    ↓
AddressEvaluator
    ↓
Runtime
```

## Principes d’architecture

### Le parser ne manipule pas directement les buffers

L’analyse syntaxique construit une représentation de la commande sans dépendre de l’état concret d’un buffer.

### Le runtime ne reparcourt pas la syntaxe

L’exécution reçoit une structure déjà analysée. Cette séparation évite de mélanger parsing et effets de bord.

### `AddressEvaluator` relie syntaxe et données

Les expressions d’adresse FRED (`.`, `$`, plages, etc.) sont évaluées contre l’état réel du buffer au moment de l’exécution.

## Composants structurants

Le socle du projet comprend notamment :

- `Buffer` et `BufferManager` ;
- `FlowEngine` et les sources d’entrée imbriquées ;
- `CharacterStream` ;
- `Lexer` et `TokenStream` ;
- parseurs d’adresses, de modèles et de commandes ;
- nœuds AST ;
- `ExecutionContext` ;
- `CommandExecutor` ;
- `ProcedureRunner` pour les procédures ;
- abstraction de sortie permettant notamment la capture de `ZG` ;
- aide Markdown embarquée et pager terminal.

## Pourquoi cette architecture ?

Elle permet de :

- tester chaque niveau indépendamment ;
- reproduire progressivement des comportements historiques complexes ;
- garder un moteur portable Windows/Linux/macOS ;
- limiter les régressions lors de l’ajout de nouvelles commandes.

Voir [[Developpement-et-tests]].
