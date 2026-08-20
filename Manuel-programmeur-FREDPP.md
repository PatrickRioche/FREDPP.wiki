# Manuel programmeur FREDPP

> **Statut : règle de développement obligatoire**
>
> Ce document définit la manière de construire, organiser, documenter, tester et faire évoluer le code source de **FREDPP**.
> Il complète les documents techniques détaillés présents dans `docs/developer/`.
>
> Le wiki est rédigé en français pour être facilement exploitable par les développeurs.
> En revanche, **toute documentation intégrée directement dans les sources FREDPP doit être rédigée en anglais**.

---

## 1. Objectif du manuel

FREDPP est une réimplémentation moderne de FRED qui doit conserver les comportements historiques utiles sans reproduire artificiellement les contraintes techniques de GCOS/TSS.

Le développement doit donc poursuivre simultanément quatre objectifs :

1. respecter la logique historique du langage FRED ;
2. préserver une architecture moderne, claire et multiplateforme ;
3. éviter les correctifs locaux qui fragiliseraient le langage à long terme ;
4. rendre le code compréhensible directement depuis les sources grâce à une documentation obligatoire.

Une fonctionnalité n'est pas considérée terminée si :

- son architecture n'est pas cohérente avec les couches existantes ;
- ses responsabilités ou limites ne sont pas identifiées ;
- ses interfaces publiques ne sont pas documentées ;
- ses comportements non évidents ne sont pas commentés ;
- ses tests ne passent pas ;
- une modification transversale n'a été vérifiée que sur une seule commande ou un seul front-end.

---

# 2. Architecture générale

La chaîne principale de FREDPP est :

```text
Front-end
   ↓
Expansion Flow
   ↓
Flux de caractères
   ↓
Lexer
   ↓
TokenStream
   ↓
Parser
   ↓
AST
   ↓
Runtime
   ↓
Buffer / Output
```

Les principaux front-ends sont :

```text
Desktop CLI
Android JNI / Compose
ProcedureRunner
```

Ils utilisent le même moteur C++ partagé.

Le sens des dépendances doit rester descendant.

Une couche basse ne doit jamais dépendre d'une couche de présentation située au-dessus d'elle.

---

# 3. Répartition des responsabilités

## 3.1 Core

Le Core contient notamment :

```text
Buffer
BufferManager
Limits
CharacterInterpretation
```

Responsabilités :

- stockage du texte ;
- état courant des buffers ;
- métadonnées de fichier ;
- état modifié/non modifié ;
- limites structurelles ;
- interprétation de caractères.

Le Core ne doit pas :

- parser une commande FRED ;
- exécuter une commande ;
- dépendre du terminal ;
- dépendre d'Android ;
- implémenter lui-même les directives Flow.

---

## 3.2 Flow

Le module Flow contient notamment :

```text
InputSource
InputStack
BufferInputSource
InputCharacter
FlowEngine
CommandInputExpansion
FlowCharacterStream
```

Il réalise l'expansion des directives de flot et conserve les métadonnées d'interprétation.

Règle fondamentale :

```text
Expansion Flow
AVANT
Lexer / Parser
```

Cette règle est **transversale**.

Il est interdit d'ajouter l'expansion de `\S`, `\L`, `\C`, `\O`, etc. commande par commande.

Exemple :

```text
B(nombuf) contient : doc1

B(\S(nombuf))
```

doit devenir avant parsing :

```text
B(doc1)
```

puis seulement être transformé en AST.

Cette règle s'applique à toutes les commandes présentes et futures lorsque la syntaxe historique l'autorise.

---

## 3.3 Lexer

Le Lexer transforme des caractères en tokens.

Il ne doit connaître ni :

- les buffers actifs ;
- les effets des commandes ;
- le `CommandRegistry` ;
- les règles métier du Runtime.

Il interprète la structure lexicale et les métadonnées venant du Flow.

---

## 3.4 AST

L'AST représente la syntaxe déjà analysée.

Exemples :

```text
AddressNode
PatternNode
CommandNode
```

L'AST :

- possède ses sous-nœuds ;
- mémorise les opérandes ;
- mémorise la structure de la commande.

Il ne doit pas :

- accéder aux buffers ;
- exécuter une commande ;
- faire des entrées/sorties ;
- reparcourir le texte source.

---

## 3.5 Parser

Les parsers construisent l'AST :

```text
AddressParser
PatternParser
CommandParser
```

Ils ne doivent pas connaître l'état courant d'un buffer.

Le Parser peut accepter une forme syntaxiquement valide même si cette forme sera ensuite refusée par une commande particulière.

Exemple :

```text
adresse 0
```

peut être représentée par l'AST, puis être autorisée ou non selon la commande au niveau Runtime.

---

## 3.6 CommandRegistry

Le registre associe les mnémoniques connus aux descripteurs de commandes.

Il ne constitue pas à lui seul un parseur complet des opérandes.

Certaines commandes complexes sont reconnues et construites par `CommandParser`.

Le chemin normal reste donc :

```text
CommandParser
    ↓
CommandRegistry
    ↓
CommandNode
```

et non l'appel direct arbitraire des callbacks du registre.

---

## 3.7 Runtime

Le Runtime contient notamment :

```text
AddressEvaluator
PatternMatcher
ExecutionContext
CommandExecutor
ProcedureRunner
Output
ConsoleOutput
```

Le Runtime reçoit un AST déjà construit.

Il peut :

- résoudre des adresses ;
- lire et modifier des buffers ;
- exécuter des commandes ;
- lire ou écrire des fichiers ;
- modifier l'état d'exécution ;
- produire une sortie.

Il ne doit **jamais reparsing le texte original d'une commande**.

---

# 4. Philosophie des constructeurs

La conception des constructeurs est une partie importante de l'architecture FREDPP.

Le constructeur doit rendre explicites :

- ce que l'objet possède ;
- ce qu'il emprunte ;
- ce qui doit exister avant lui ;
- ce qui doit rester vivant après sa construction ;
- les invariants établis dès sa création.

---

## 4.1 Ownership : posséder ou emprunter

Chaque dépendance doit être classée comme :

```text
owned
borrowed
```

### Objet possédé

Un objet possède une ressource lorsqu'il contrôle sa durée de vie.

Privilégier :

```cpp
std::unique_ptr<T>
```

lorsqu'une allocation dynamique avec ownership est nécessaire.

Exemple conceptuel :

```text
BufferManager
    owns
unique_ptr<Buffer>
```

L'objet possédé disparaît avec son propriétaire.

### Objet emprunté

Un objet emprunté appartient à un autre composant.

Le constructeur reçoit généralement :

```cpp
T&
const T&
```

et la classe peut mémoriser un pointeur non propriétaire :

```cpp
T* dependency_;
const T* dependency_;
```

La documentation doit impérativement indiquer :

```text
borrowed
must outlive this object
```

---

## 4.2 Pas de pointeur propriétaire implicite

Un pointeur brut :

```cpp
T*
```

ne doit pas devenir implicitement propriétaire.

Si la classe possède l'objet, utiliser un type d'ownership explicite.

Si le pointeur est non propriétaire, cette caractéristique doit apparaître dans la documentation.

---

## 4.3 `shared_ptr` uniquement si l'ownership est réellement partagé

Ne pas utiliser `std::shared_ptr` simplement pour éviter de réfléchir à la durée de vie.

Son utilisation doit correspondre à un besoin réel de propriété partagée.

L'architecture actuelle de FREDPP privilégie :

```text
ownership clair
+
emprunts explicites
```

---

# 5. Ordre de construction

En C++, les membres sont initialisés dans **l'ordre de leur déclaration dans la classe**, et non dans l'ordre visuel de la liste d'initialisation.

Cette règle doit guider la structure des classes.

Si :

```text
B dépend de A
```

alors A doit être déclaré avant B lorsque les deux appartiennent au même objet.

---

## 5.1 Exemple Runtime Desktop

Le front-end desktop construit conceptuellement :

```text
BufferManager
Output
ExecutionContext
CommandExecutor
CommandRegistry
ProcedureRunner
```

`ExecutionContext` emprunte :

```text
BufferManager
Output
```

`ProcedureRunner` emprunte :

```text
BufferManager
ExecutionContext
CommandRegistry
CommandExecutor
```

Ces dépendances doivent donc rester vivantes plus longtemps que les objets qui les empruntent.

---

## 5.2 Exemple `ExecutionContext`

Le constructeur reçoit :

```cpp
ExecutionContext(BufferManager& buffers, Output& output) noexcept;
```

Il n'en devient pas propriétaire.

Contrat :

```text
BufferManager et Output doivent exister avant ExecutionContext
et survivre à ExecutionContext.
```

Cette règle est documentée directement dans le header.

---

## 5.3 Exemple `ProcedureRunner`

Le constructeur reçoit :

```cpp
ProcedureRunner(
    BufferManager& buffers,
    ExecutionContext& context,
    const CommandRegistry& registry,
    const CommandExecutor& executor,
    std::size_t maximum_depth = 256
) noexcept;
```

Les quatre services sont empruntés et doivent survivre au runner.

Cela évite :

- les copies inutiles ;
- la duplication d'état ;
- plusieurs `BufferManager` incohérents ;
- plusieurs contextes d'exécution divergents.

---

## 5.4 Exemple Android

`AndroidSession` possède les services natifs de la session.

L'ordre logique est :

```text
BufferManager
StringOutput
ExecutionContext
CommandRegistry
CommandExecutor
ProcedureRunner
```

Le contexte peut ainsi emprunter les objets déclarés avant lui et le runner peut emprunter tous les services dont il dépend.

L'objet AndroidSession devient la racine de durée de vie du moteur natif pour cette session.

---

# 6. Liste d'initialisation obligatoire lorsque nécessaire

Les dépendances et invariants doivent être établis dans la liste d'initialisation :

```cpp
MyClass::MyClass(Service& service)
    : service_(&service) {
}
```

Éviter :

```cpp
MyClass::MyClass(Service& service) {
    service_ = &service;
}
```

lorsque la dépendance peut être correctement initialisée dès la construction.

Pour les références, constantes et objets sans constructeur par défaut adapté, la liste d'initialisation est de toute façon obligatoire.

---

# 7. Constructeur et validation

Le constructeur doit valider ce qui constitue un invariant intrinsèque de l'objet.

Exemples :

- une capacité impossible ;
- une configuration qui rend l'objet inutilisable ;
- une dépendance obligatoire manquante lorsqu'un pointeur optionnel n'est pas prévu.

En revanche, une règle appartenant à une couche supérieure ne doit pas être déplacée artificiellement dans un constructeur inférieur.

Exemple :

```text
la syntaxe maximale d'un registre de procédure
```

appartient à `ProcedureRunner`, pas au stockage générique des registres dans `ExecutionContext`.

---

# 8. `noexcept`

Un constructeur ou une méthode ne doit être déclaré `noexcept` que si son contrat le permet réellement.

`noexcept` n'est pas une décoration.

Lorsqu'une fonction `noexcept` appelle indirectement une opération pouvant lever une exception non maîtrisée, le programme peut terminer brutalement.

Chaque `noexcept` doit donc être intentionnel.

---

# 9. RAII

Les ressources temporaires doivent être gérées autant que possible selon RAII.

Exemples typiques :

- restauration d'un mode terminal ;
- ownership d'un AST ;
- ownership d'une source Flow ;
- session Android ;
- fichiers/streams C++.

Le destructeur doit restaurer/libérer ce que l'objet possède.

---

# 10. Durée de vie des références retournées

Toute méthode retournant une référence ou une vue doit préciser sa durée de validité lorsque celle-ci n'est pas évidente.

Exemples :

```cpp
T&
const T&
std::string_view
```

Il faut documenter notamment :

- qui possède les données ;
- quelle opération peut invalider la référence ;
- si une suppression ou une réallocation peut la rendre pendante.

---

# 11. Documentation source obligatoire

## 11.1 Règle générale

Pour FREDPP :

> **Toute documentation intégrée dans les fichiers source doit être rédigée en anglais.**

Cela concerne :

```text
.hpp
.h
.cpp
Kotlin Android lorsqu'une documentation technique source FREDPP y est ajoutée
CMake lorsque le commentaire décrit une règle architecturale
```

Le wiki et la documentation utilisateur française peuvent rester en français.

Cette convention est spécifique à FREDPP.

Pour le projet STELLARPILOT, la convention retenue est différente : la documentation intégrée dans les sources est rédigée en français.

---

## 11.2 Une modification de code implique une révision documentaire

Lorsqu'une classe ou une fonction est modifiée, le développeur doit vérifier dans le même changement :

```text
signature
responsabilité
ownership
préconditions
postconditions
exceptions
effets de bord
limites
appels/callers
documentation Doxygen
tests
```

Le fait qu'un commentaire existait avant la modification ne signifie pas qu'il est encore exact.

---

# 12. Ce qui doit être documenté

La documentation source est obligatoire pour :

- classes publiques ;
- structures importantes ;
- interfaces abstraites ;
- enums ayant une signification métier ;
- constructeurs non triviaux ;
- méthodes publiques ;
- fonctions publiques ;
- fonctions privées complexes ;
- helpers ayant un rôle architectural ;
- ownership ;
- durée de vie ;
- invariants ;
- comportements historiques non évidents ;
- extensions FREDPP ;
- limites connues ;
- effets de bord importants ;
- traitements d'erreur ;
- comportements multiplateformes.

---

# 13. Doxygen attendu

Les headers publics utilisent des commentaires compatibles Doxygen.

Balises recommandées :

```text
@brief
@param
@return
@throws
@pre
@post
@note
@warning
@par
```

Toutes les balises ne sont pas nécessaires pour chaque fonction.

Il faut utiliser celles qui apportent une information réelle.

---

# 14. Exemple de documentation de classe

```cpp
/**
 * @brief Coordinates parsing and execution of FRED procedures.
 *
 * The runner borrows all runtime services and does not own them.
 *
 * @par Ownership
 * BufferManager, ExecutionContext, CommandRegistry and CommandExecutor
 * must outlive this object.
 *
 * @par Responsibilities
 * - expand procedure command input;
 * - handle procedure-specific control syntax;
 * - delegate normal commands to CommandParser and CommandExecutor.
 *
 * @warning This class must not duplicate normal command semantics.
 */
class ProcedureRunner {
    ...
};
```

---

# 15. Exemple de constructeur

```cpp
/**
 * @param buffers Mutable buffer manager; borrowed.
 * @param output Runtime output sink; borrowed.
 *
 * @pre Both dependencies must outlive this object.
 *
 * @post The execution counter is zero.
 * @post No exit has been requested.
 */
ExecutionContext(BufferManager& buffers, Output& output) noexcept;
```

L'objectif n'est pas de répéter la signature, mais de préciser le contrat.

---

# 16. Exemple de méthode

```cpp
/**
 * @brief Replaces the current output destination.
 *
 * @param output New borrowed output sink.
 * @return Previously configured output sink.
 *
 * @warning Both output objects must remain alive while referenced.
 */
Output& exchange_output(Output& output) noexcept;
```

---

# 17. Commentaires dans les `.cpp`

Les commentaires d'implémentation doivent expliquer :

```text
WHY
INVARIANT
HISTORICAL REASON
PORTABILITY REASON
NON-OBVIOUS SIDE EFFECT
```

Ils ne doivent pas simplement traduire le code.

Mauvais :

```cpp
// Increment index.
++index;
```

Utile :

```cpp
// Skip the terminating newline so the parent input source resumes at the
// next physical command line.
++index;
```

---

# 18. Documentation des membres privés

Un membre privé important doit être documenté lorsqu'il exprime :

- ownership ;
- emprunt ;
- cache ;
- état partagé ;
- état différé ;
- invariant ;
- file d'attente ;
- pointeur dont la durée de vie est importante.

Exemple :

```cpp
/** Borrowed services; all must outlive the runner. */
BufferManager* buffers_;
ExecutionContext* context_;
```

---

# 19. Ne pas surcommenter

La documentation obligatoire ne signifie pas commenter chaque ligne.

Éviter :

```text
commentaires évidents
paraphrase du code
commentaires devenus faux
blocs très longs sans information contractuelle
```

La source doit rester lisible.

Le code explique **comment**.

La documentation doit surtout expliquer :

```text
pourquoi
qui possède quoi
ce qui est garanti
ce qui est interdit
ce qui peut échouer
ce qui relève de FRED historique
ce qui relève de FREDPP
```

---

# 20. Classification obligatoire des limites

Une limite découverte doit être classée.

Catégories utilisées dans FREDPP :

```text
ARCHITECTURAL
HISTORICAL LANGUAGE
FREDPP EXTENSION
CURRENT IMPLEMENTATION LIMIT
CURRENTLY UNSUPPORTED
NON IMPLEMENTED
PLATFORM / GENERATED CONSTRAINT
```

Cette distinction est essentielle. Le document de limites source applique déjà cette classification.

---

## 20.1 Interdit par l'architecture

À réserver aux vraies séparations structurelles.

Exemple :

```text
CommandExecutor ne doit pas reparser le texte source.
```

---

## 20.2 Non implémenté

Signifie que la fonctionnalité pourra être ajoutée.

Exemple :

```text
une forme historique reconnue mais dont l'exécution n'est pas encore disponible.
```

---

## 20.3 Extension FREDPP

Une amélioration moderne ne doit pas être présentée comme historique.

Exemples :

```text
nom de buffer jusqu'à 64 caractères
WU / comportement UTF-8 spécifique FREDPP
```

---

## 20.4 Limite historique

Elle doit être conservée lorsque l'objectif de compatibilité l'exige.

Exemples actuellement documentés :

```text
label de procédure : 15 caractères
registre numérique : 14 caractères
message J : 2000 caractères
```

---

# 21. Mise en œuvre d'une nouvelle commande

Une nouvelle commande ne doit pas être implémentée uniquement dans le Runtime.

La démarche complète est :

```text
1. Vérifier la documentation historique
2. Définir la syntaxe
3. Vérifier l'interaction avec Flow
4. Définir/compléter l'AST
5. Compléter CommandParser
6. Compléter le registre si nécessaire
7. Implémenter CommandExecutor
8. Ajouter les tests parser
9. Ajouter les tests Runtime
10. Ajouter les tests Flow si substitution possible
11. Ajouter/mettre à jour l'aide
12. Documenter les sources en anglais
13. Mettre à jour les docs développeur si l'architecture évolue
14. Vérifier Desktop et Android
```

---

# 22. Règle Flow pour toute nouvelle commande

Avant d'ajouter du code de substitution dans une commande, poser la question :

```text
Cette substitution doit-elle déjà avoir eu lieu avant le Parser ?
```

Dans la majorité des cas compatibles FRED, la réponse doit être :

```text
oui
```

Le pipeline central doit être corrigé si nécessaire.

Il ne faut pas créer :

```text
CommandA -> expansion spéciale
CommandB -> autre expansion spéciale
CommandC -> encore une autre
```

Cette dérive est explicitement interdite.

L'architecture source actuelle impose une expansion Flow transversale avant parsing.

---

# 23. Nouvelle classe : checklist constructeur

Avant de créer une classe :

### Responsabilité

```text
Quelle couche ?
Une seule responsabilité principale ?
```

### Ownership

```text
Que possède-t-elle ?
Que reçoit-elle en emprunt ?
```

### Durée de vie

```text
Qui doit exister avant elle ?
Qui doit survivre à qui ?
```

### Constructeur

```text
Les dépendances obligatoires sont-elles des paramètres ?
Les invariants sont-ils créés immédiatement ?
L'ordre des membres respecte-t-il leurs dépendances ?
La liste d'initialisation est-elle utilisée correctement ?
```

### Copie / déplacement

Décider explicitement si la classe peut être :

```text
copiée
déplacée
ni copiée ni déplacée
```

Ne pas laisser une sémantique accidentelle lorsqu'elle possède des ressources sensibles.

### Destruction

```text
La destruction naturelle RAII suffit-elle ?
Une restauration explicite est-elle nécessaire ?
```

---

# 24. Interfaces et dépendances

Préférer les dépendances minimales.

Si un header n'a besoin que de connaître un type par référence ou pointeur, une déclaration anticipée peut être préférable à l'inclusion d'un gros header.

Cependant, ne pas sacrifier la clarté ou la validité du type pour réduire artificiellement les includes.

---

# 25. `const`

Utiliser `const` pour exprimer le contrat.

Exemple :

```cpp
const CommandRegistry&
const CommandExecutor&
```

indique qu'un composant coordonnateur ne doit pas modifier ces services.

La const-correctness fait partie de la documentation du design.

---

# 26. `[[nodiscard]]`

Utiliser `[[nodiscard]]` lorsque l'ignorance du résultat est probablement une erreur ou une perte de sens.

Exemples :

```text
lookup
exists
current state
version
token/query results
```

Ne pas appliquer mécaniquement à toutes les fonctions.

---

# 27. Exceptions

Une API publique susceptible de lever des exceptions importantes doit le signaler dans son Doxygen.

Exemple :

```cpp
@throws CommandExecutionError ...
```

Le type d'erreur documenté doit correspondre à la couche.

Éviter de transformer arbitrairement toutes les erreurs en `std::runtime_error` si le module possède un type d'erreur sémantique plus précis.

---

# 28. Effets de bord

Les effets suivants doivent être documentés quand ils existent :

```text
modification d'un Buffer
changement de Buffer courant
écriture Output
entrée/sortie fichier
changement du counter
changement de condition
request_exit()
changement d'options
interaction terminal
création/destruction de session JNI
```

---

# 29. Code généré

Ne pas modifier manuellement :

```text
VersionInfo.hpp
EmbeddedHelp.hpp
EmbeddedHelp.cpp
```

Ces fichiers sont générés.

Leur logique doit être modifiée à la source :

```text
CMake
Git metadata
Markdown d'aide
```

---

# 30. Version

La version de FREDPP provient du système de build.

La documentation utilisateur ne doit pas contenir un numéro de version courant recopié manuellement.

Pour connaître la version :

```text
?version
--version
```

Une exception peut exister lorsqu'un document décrit explicitement une version historique déterminée.

---

# 31. Desktop et Android

Le moteur partagé est :

```text
fredpp_core
```

Le CLI Desktop et le pont JNI Android réutilisent ce même moteur.

Une modification du Core, Flow, Lexer, Parser ou Runtime doit donc être pensée comme multiplateforme.

Il est interdit de corriger une incompatibilité fondamentale uniquement dans :

```text
src/cli/main.cpp
```

ou uniquement dans :

```text
android/app/src/main/cpp/native-lib.cpp
```

si la règle appartient au langage partagé.

---

# 32. Front-end spécifique autorisé

Un front-end peut gérer ce qui appartient réellement à l'interface.

Desktop :

```text
stdin/stdout
pager
variables d'environnement
bootstrap de procédure
chemin de bibliothèque
```

Android :

```text
JNI
Compose
session handle
Reset
transcript
mutex de session
```

Mais les deux doivent converger vers le même moteur pour les commandes FRED.

---

# 33. Tests obligatoires

Toute modification doit conserver :

```text
100 % des tests CTest
```

Le nombre exact de tests peut évoluer : il ne faut donc pas coder la règle autour d'un total fixe.

Commande Windows de référence :

```powershell
cmake -S . -B out/build/windows-msvc -A x64 -DFREDPP_BUILD_TESTS=ON
cmake --build out/build/windows-msvc --config Debug
ctest --test-dir out/build/windows-msvc -C Debug --output-on-failure
```

---

## 33.1 Android

Lorsqu'une modification touche :

```text
fredpp_core
JNI
native-lib.cpp
build Android
```

valider également :

```powershell
Push-Location .\android
.\gradlew.bat :app:assembleDebug --no-daemon
Pop-Location
```

Le build doit terminer par :

```text
BUILD SUCCESSFUL
```

---

# 34. Documentation et tests évoluent ensemble

Un changement qui modifie le comportement attendu doit modifier dans le même travail :

```text
code
tests
Doxygen
documentation développeur
aide utilisateur si nécessaire
```

Un test qui impose un comportement devenu faux ne doit pas être contourné sans réexaminer la règle historique ou architecturale.

---

# 35. Inventaire des sources

FREDPP maintient un inventaire dans :

```text
docs/developer/files/SOURCE-FILES.md
```

Lorsqu'un nouveau fichier produit est ajouté :

```text
.hpp
.h
.cpp
```

il doit être ajouté à cet inventaire ou explicitement classé comme généré.

L'objectif est qu'aucun nouveau fichier ne devienne un angle mort documentaire.

---

# 36. Documentation développeur de référence

La documentation source détaillée est répartie dans :

```text
docs/developer/
    README.md
    SOURCE-ARCHITECTURE.md
    SOURCE-FLOW.md
    SOURCE-LIMITS.md
    LEXER.md
    AST.md
    PARSER.md
    COMMAND.md
    CORE.md
    FLOW.md
    RUNTIME.md
    CLI.md
    HELP.md
    TERMINAL.md
    ANDROID.md

docs/developer/files/
    SOURCE-FILES.md
```

Le wiki programmeur synthétise ces règles.

Les documents `docs/developer/` restent la référence technique détaillée du code courant.

---

# 37. Séparation historique / actuel

Lorsqu'une information historique et l'implémentation actuelle diffèrent, la documentation doit dire explicitement laquelle est laquelle.

Exemple de formulation :

```text
Historical FRED:
...

Current FREDPP implementation:
...

Compatibility status:
...
```

Ne jamais transformer une observation du code courant en règle historique sans preuve.

---

# 38. Ne pas corriger pendant une passe documentaire

Une passe de documentation peut révéler :

```text
bug
warning
API étrange
limite
fonction inutilisée
incohérence
```

Si le travail en cours est explicitement documentaire :

1. documenter/analyser l'anomalie ;
2. ne pas modifier silencieusement le comportement ;
3. créer un travail fonctionnel séparé si une correction est décidée ;
4. valider alors cette correction avec ses tests propres.

Cela rend les commits documentaires auditables.

---

# 39. Philosophie des commits

Un commit doit représenter une intention identifiable.

Exemples :

```text
docs(source): document ...
fix(flow): ...
feat(runtime): ...
test(parser): ...
```

Éviter de mélanger dans un même commit :

```text
documentation
refactoring sans rapport
nouvelle commande
correction d'un autre bug
```

sauf nécessité technique clairement justifiée.

---

# 40. Working tree

Avant un commit :

```powershell
git status
git diff --check
git diff --stat
```

Après push :

```powershell
git status
```

Résultat attendu :

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

---

# 41. Checklist obligatoire avant de considérer un développement terminé

## Architecture

- [ ] La fonctionnalité appartient à la bonne couche.
- [ ] Aucune dépendance inverse n'a été introduite.
- [ ] Le Runtime ne reparsing pas le texte.
- [ ] Le Parser n'accède pas aux Buffers.
- [ ] L'expansion Flow reste centralisée.

## Constructeurs / ownership

- [ ] L'ownership est explicite.
- [ ] Les emprunts sont documentés.
- [ ] Les dépendances survivent à l'objet emprunteur.
- [ ] L'ordre des membres respecte l'ordre de construction réel C++.
- [ ] La liste d'initialisation établit immédiatement les invariants.
- [ ] Les pointeurs propriétaires sont évités au profit d'ownership explicite.
- [ ] `noexcept` est justifié.

## Documentation source

- [ ] Les commentaires ajoutés dans FREDPP sont en anglais.
- [ ] Les classes publiques ont un `@brief`.
- [ ] Les constructeurs non triviaux expliquent ownership et préconditions.
- [ ] Les paramètres non évidents sont documentés.
- [ ] Les valeurs retournées importantes sont documentées.
- [ ] Les exceptions sont documentées.
- [ ] Les effets de bord sont documentés.
- [ ] Les limites sont classées correctement.
- [ ] Les commentaires expliquent le contrat et non le code évident.

## Compatibilité

- [ ] Le comportement historique a été vérifié lorsque nécessaire.
- [ ] Une extension FREDPP est clairement identifiée comme telle.
- [ ] Une fonctionnalité absente est dite « non implémentée » plutôt qu'« interdite ».
- [ ] Les différences Desktop/Android sont intentionnelles.

## Tests

- [ ] Build desktop réussi.
- [ ] 100 % CTest réussi.
- [ ] Tests parser ajoutés/modifiés si nécessaire.
- [ ] Tests Runtime ajoutés/modifiés si nécessaire.
- [ ] Tests Flow ajoutés si la commande accepte des substitutions.
- [ ] Android `assembleDebug` réussi lorsque le moteur partagé/JNI est concerné.

## Documentation globale

- [ ] `docs/developer/` est mis à jour si l'architecture a changé.
- [ ] L'aide utilisateur est mise à jour si la syntaxe visible a changé.
- [ ] `SOURCE-FILES.md` est mis à jour si un fichier produit est ajouté.
- [ ] Aucun numéro de version courant n'est recopié inutilement dans la documentation.

---

# 42. Règles fondamentales à retenir

Si un développeur ne retient que quelques règles, ce sont celles-ci :

```text
1. FREDPP possède un moteur partagé ; ne duplique pas la logique par front-end.

2. Toute expansion Flow compatible avec le langage se fait avant parsing.

3. Le Parser construit l'AST ; il n'exécute rien.

4. Le Runtime exécute l'AST ; il ne reparsing rien.

5. L'ownership et les durées de vie doivent être explicites.

6. Un constructeur doit établir immédiatement un objet valide.

7. Les dépendances empruntées doivent survivre à l'objet qui les emprunte.

8. La documentation intégrée dans les sources FREDPP est obligatoire et en anglais.

9. Les commentaires expliquent les contrats, invariants et raisons, pas les lignes évidentes.

10. Une limite doit être distinguée entre historique, extension, implémentation et architecture.

11. Une modification n'est terminée qu'avec ses tests et sa documentation.

12. Desktop et Android doivent rester basés sur le même fredpp_core.
```

---

# 43. Références techniques

Pour approfondir un module, consulter :

```text
docs/developer/SOURCE-ARCHITECTURE.md
docs/developer/SOURCE-FLOW.md
docs/developer/SOURCE-LIMITS.md
docs/developer/files/SOURCE-FILES.md

docs/developer/CORE.md
docs/developer/FLOW.md
docs/developer/LEXER.md
docs/developer/AST.md
docs/developer/PARSER.md
docs/developer/COMMAND.md
docs/developer/RUNTIME.md
docs/developer/CLI.md
docs/developer/HELP.md
docs/developer/TERMINAL.md
docs/developer/ANDROID.md
```

---

## Navigation Wiki suggérée

Nom de page :

```text
Manuel-programmeur-FREDPP
```

Entrée suggérée dans `_Sidebar.md` :

```markdown
- [[Manuel programmeur FREDPP|Manuel-programmeur-FREDPP]]
```
