# CONTINUATION PROJET QUIZ — FLUTTERFLOW + FIREBASE + SQLITE

## 1. Projet

Je développe une application éducative de quiz destinée principalement aux concours et examens au Burkina Faso avec :

- FlutterFlow
- Firebase Firestore
- SQLite pour le mode offline
- Google Sheets prévu comme source de préparation/import des questions

L'objectif est de construire une architecture professionnelle, durable et évolutive.

### Modules prévus

- BAC
- BEPC
- CONCOURS
- RÉVISIONS
- QUIZ DE LA SEMAINE
- ACTUALITÉS
- DUEL

Nous avons choisi de conserver une architecture avec une **QuizPage unique** réutilisable pour les modules de quiz concernés, plutôt que de créer plusieurs pages de quiz différentes.

---

# 2. RÈGLE IMPORTANTE DE TRAVAIL

Nous voulons éviter de modifier plusieurs fois l'architecture.

Avant d'ajouter une fonctionnalité importante :

1. rechercher les solutions réellement disponibles ;
2. comparer plusieurs avis/sources si nécessaire ;
3. vérifier les informations actuelles ;
4. distinguer ce qui est réellement possible dans FlutterFlow de ce qui est seulement théorique ;
5. choisir la solution la plus durable ;
6. la tester ;
7. seulement après validation, la figer.

Il faut donc éviter de proposer directement une solution sans vérifier ses conséquences sur l'architecture existante.

Nous privilégions :

- simplicité ;
- stabilité ;
- compatibilité avec SQLite/offline ;
- compatibilité Firestore ;
- possibilité future Google Sheets → Firestore ;
- réutilisation ;
- peu de variables inutiles ;
- pas de changement d'architecture sans nécessité.

---

# 3. ARCHITECTURE ACTUELLE DU QUIZ

Collection Firestore principale :

`questions`

Champs actuellement synchronisés dans `QuestionStruct` :

- `questionId` → String
- `module` → String
- `matiere` → String
- `niveau` → String
- `question` → String
- `reponseA` → String
- `reponseB` → String
- `reponseC` → String
- `reponseD` → String
- `rep` → Integer
- `explicationA` → String
- `explicationB` → String
- `explicationC` → String
- `explicationD` → String
- `createdAt` → DateTime
- `lastUpdated` → DateTime
- `isDeleted` → Boolean
- `quizEdition` → Integer

`createdAt`, `lastUpdated` et `isDeleted` existent déjà dans la structure pour la future synchronisation/offline, même s'ils ne sont pas encore utilisés dans les actions/widgets actuels.

`quizEdition` a également été ajouté et fonctionne.

---

# 4. QUIZPAGE

Nous avons une seule `QuizPage`.

Variables importantes :

- `currentQuestionStruct`
- `currentIndex`
- `selectedRep`
- `score`
- `globalScore`
- `sessionCounter`

La liste provenant de la requête Firestore est utilisée directement comme résultat d'action, sans créer inutilement une nouvelle variable `questionsList`.

Le résultat de requête a été renommé/structuré autour de :

`loadQuestionResult`

Selon la version actuelle du projet, retenir surtout que nous utilisons directement le résultat de chargement des questions et `currentQuestionStruct` comme question courante.

### Logique générale

`currentIndex` permet de déterminer la question actuelle.

Le bouton suivant utilise notamment la logique :

`currentIndex < longueur_de_la_liste - 1`

Une pause/AppreciationPage intervient après une session de 10 questions.

Pour les tests, nous avions temporairement remplacé 10 par 2 afin de vérifier le fonctionnement.

---

# 5. APPRECIATIONPAGE

Une `AppreciationPage` unique est utilisée pour les pauses après une session et à la fin du quiz.

Elle reçoit notamment les informations nécessaires pour afficher le résultat/session.

La logique de score et de remise à zéro a été étudiée pour ne pas casser le `globalScore`.

Il ne faut pas modifier cette architecture sans nécessité.

---

# 6. TIMER

Le Timer natif FlutterFlow fonctionne correctement.

Nous avons essayé plusieurs méthodes pour obtenir des couleurs dynamiques selon le temps restant.

Certaines solutions avec deux timers, variables ou texte miroir ont créé des problèmes.

Nous avons finalement décidé de **laisser le Timer natif tel quel** et de ne plus toucher à cette partie pour le moment.

### Nouvelle fonction déjà terminée

Sur les modules autres qu'Actualités, l'utilisateur peut :

- afficher le clock ;
- masquer le clock.

Il s'agit d'une petite icône dynamique qui change selon l'état.

La variable utilisée est une **App State Boolean** afin que le choix de l'utilisateur reste mémorisé même après fermeture de l'application.

IMPORTANT :

Masquer le clock **ne doit jamais arrêter le Timer**.

C'est uniquement une fonction d'affichage/masquage, afin d'empêcher l'utilisateur de tricher en cachant le timer puis en le réaffichant vers la fin.

Cette fonctionnalité fonctionne correctement et doit rester telle quelle.

---

# 7. FORMULES MATHÉMATIQUES — DÉCISION FIGÉE MAIS EN PAUSE

Nous avons étudié très sérieusement l'affichage des formules mathématiques complexes.

Le widget Text natif FlutterFlow peut afficher certaines notations simples, mais ce n'est pas suffisant pour :

- fractions complexes ;
- racines ;
- systèmes ;
- intégrales ;
- équations complexes ;
- matrices ;
- etc.

Nous ne voulons pas remplacer le widget Text normal.

Nous voulons conserver le texte normal et ajouter des widgets spécialisés à côté/lorsque nécessaire.

---

# 8. ARCHITECTURE MATHÉMATIQUE ENVISAGÉE

Les données mathématiques resteront des `String`.

Principe :

`Google Sheets → Firestore → QuestionStruct → SQLite → QuizPage`

Les champs prévus sont notamment :

- `questionMath`
- `reponseAMath`
- `reponseBMath`
- `reponseCMath`
- `reponseDMath`
- `explicationMath`

Ils pourront rester vides lorsqu'ils ne sont pas nécessaires.

### Principe d'affichage

Question sans formule :

→ widget Text normal.

Question avec formule :

→ widget Text normal + Custom Widget mathématique.

Réponse sans formule :

→ bouton de réponse Text normal.

Réponse avec formule :

→ Custom Widget mathématique.

L'objectif est donc de pouvoir conditionner l'affichage.

---

# 9. RÉPONSES MATHÉMATIQUES

Nous avons retenu un point important :

Il faut prévoir **4 champs séparés** :

- `reponseAMath`
- `reponseBMath`
- `reponseCMath`
- `reponseDMath`

et 4 instances du renderer mathématique.

Pourquoi ?

Parce qu'une question peut avoir :

- A en texte ;
- B en texte ;
- C en formule ;
- D en texte.

Dans ce cas, seul C doit utiliser le renderer mathématique.

Le bouton texte correspondant peut rester vide/ne pas être utilisé et le widget mathématique prend sa place.

Cela permet également d'avoir une réponse contenant du texte + une formule dans une même String.

---

# 10. EXPLICATIONS MATHÉMATIQUES

Nous avons décidé de ne PAS créer pour l'instant :

- `explicationMathA`
- `explicationMathB`
- `explicationMathC`
- `explicationMathD`

pour les explications mathématiques.

Nous conservons :

- `explicationA`
- `explicationB`
- `explicationC`
- `explicationD`

pour les explications textuelles normales.

Et nous prévoyons un seul champ :

`explicationMath`

Il pourra contenir une explication complète mélangeant :

- texte ;
- formule ;
- texte ;
- formule ;
- texte ;
- plusieurs formules.

Exemple conceptuel :

"Calculons d'abord le discriminant.

$$\Delta=b^2-4ac$$

Puis calculons les racines.

$$x_1=\frac{-b+\sqrt{\Delta}}{2a}$$

et

$$x_2=\frac{-b-\sqrt{\Delta}}{2a}$$"

Le but est donc bien d'avoir **plusieurs formules dans une seule String**, et pas seulement une formule isolée.

---

# 11. AFFICHAGE DE L'EXPLICATION

Le système actuel des explications doit rester :

### Si l'utilisateur choisit une bonne réponse :

→ son explication s'affiche.

### Si l'utilisateur choisit une mauvaise réponse :

→ l'explication de sa réponse s'affiche ;
→ l'explication de la bonne réponse s'affiche également.

Ce fonctionnement est déjà prévu dans l'interface et ne doit pas être cassé.

Pour `explicationMath`, l'idée retenue est différente :

Une petite notification/icône discrète pourrait apparaître lorsqu'une explication mathématique existe.

Elle ne doit pas provoquer de décalage important de l'interface.

En cliquant dessus, une fenêtre/zone dédiée pourrait afficher l'explication mathématique complète.

La zone pourra être limitée et **scrollable**, afin qu'une explication contenant plusieurs formules ne crée pas une énorme zone vide ou oblige l'utilisateur à faire défiler toute la page.

La question de la forme exacte de cette notification et de cette fenêtre sera décidée lors de l'implémentation.

---

# 12. RENDERER MATHÉMATIQUE CHOISI

Après comparaison de plusieurs solutions, nous avons retenu comme candidat principal :

`flutter_markdown_latex` + `flutter_math_fork`

Pourquoi ?

`flutter_math_fork` est le moteur de rendu mathématique.

`flutter_markdown_latex` permet de gérer dans une même String :

- texte normal ;
- `$...$` pour les formules inline ;
- `$$...$$` pour les formules en bloc ;
- plusieurs formules dans le même contenu.

Nous avons volontairement écarté :

### flutter_math_fork seul

Il rend les expressions mathématiques mais ne gère pas à lui seul le découpage texte + plusieurs formules dans une String.

### flutter_tex

Il repose notamment sur une approche WebView et est moins adapté à notre objectif de renderer réutilisable léger/offline.

### Formules sous forme d'images

Possible, mais moins flexible et plus lourd à gérer.

Donc notre choix architectural actuel est :

**UN type de Custom Widget réutilisable `MathTextRenderer`**

avec un paramètre :

`String content`

et ce même widget pourra être utilisé pour :

- questionMath ;
- reponseAMath ;
- reponseBMath ;
- reponseCMath ;
- reponseDMath ;
- explicationMath.

Cela signifie :

**un seul code à maintenir, plusieurs instances du même widget.**

---

# 13. POURQUOI LE RENDERER MATHÉMATIQUE EST EN PAUSE

Nous avons découvert une limitation de notre plan FlutterFlow actuel.

Dans notre interface :

`Project Dependencies`

nous avons :

- FlutterFlow Libraries
- Custom Pub Dependencies
- Custom Class Sources
- FlutterFlow Pub Dependencies

Mais `Custom Pub Dependencies` est vide et ne permet pas actuellement d'ajouter les packages nécessaires.

Le bouton `Pubspec Dependencies` du Custom Widget nous ramène au même endroit.

La raison est que l'ajout de dépendances/packages tiers est une fonctionnalité du plan payant dans notre environnement actuel.

Nous avons donc décidé :

**NE PAS PAYER MAINTENANT uniquement pour les formules.**

Nous avons également décidé de ne pas bricoler une solution temporaire qui pourrait nous obliger à modifier l'architecture plus tard.

---

# 14. CE QUI DEVRA ÊTRE FAIT LORS DU PASSAGE AU PLAN PAYANT

Quand le plan permettant les dépendances tierces sera disponible :

1. Ajouter les dépendances nécessaires.
2. Créer `MathTextRenderer`.
3. Lui donner un paramètre String `content`.
4. Tester avec une String contenant :
   - texte ;
   - formule inline ;
   - texte ;
   - plusieurs formules bloc.
5. Tester avec une longue explication.
6. Tester le comportement de hauteur.
7. Tester le scroll de l'explication.
8. Tester une question provenant de `QuestionStruct`.
9. Tester une réponse mathématique.
10. Tester l'explication mathématique.
11. Tester ensuite avec SQLite/offline.
12. Seulement après validation, intégrer définitivement le renderer dans QuizPage.

IMPORTANT :

Ne pas modifier les champs existants inutilement.

---

# 15. IMAGES

Pour les images, nous avons retenu une approche séparée des formules.

Un widget Image natif FlutterFlow pourra afficher une image provenant d'une URL.

L'architecture envisagée reste compatible avec :

`Google Sheets → Firestore → QuestionStruct → SQLite`

Le stockage principal prévu est Firebase Storage, avec une URL stockée dans les données de la question.

La possibilité d'ajouter une image à une question pourra donc être traitée avec un champ dédié, par exemple :

`imageUrl`

Nous avons décidé de commencer avec **une seule image par question**.

Les images dans les explications ne sont pas prioritaires pour le moment.

---

# 16. OFFLINE / SQLITE — ARCHITECTURE FUTURE

L'objectif depuis le début est :

`Google Sheets`
↓
`Firestore`
↓
`SQLite`
↓
`QuizPage`

Firestore sera la source principale/master.

SQLite servira au fonctionnement local/offline.

Les champs :

- `createdAt`
- `lastUpdated`
- `isDeleted`
- `quizEdition`

ont été ajoutés en prévision de cette synchronisation.

La synchronisation devra plus tard gérer notamment :

- nouvelles questions ;
- questions modifiées ;
- questions supprimées logiquement avec `isDeleted` ;
- mises à jour selon `lastUpdated` ;
- édition/version du quiz avec `quizEdition`.

Cette partie est importante et ne doit pas être oubliée, mais elle n'est pas encore à attaquer maintenant.

---

# 17. CE QUI EST ACTUELLEMENT TERMINÉ

- Projet FlutterFlow créé.
- Firebase connecté.
- Collection `questions`.
- `QuestionStruct` configuré.
- QuizPage fonctionnelle.
- Chargement des questions fonctionnel.
- Navigation entre questions fonctionnelle.
- Sélection des réponses fonctionnelle.
- Explications bonne/mauvaise réponse fonctionnelles.
- AppreciationPage créée et fonctionnelle.
- Timer natif fonctionnel.
- Timer qui descend correctement dès la première question.
- Fonction afficher/masquer le clock fonctionnelle.
- App State utilisé pour mémoriser le choix afficher/masquer.
- Champs `createdAt`, `lastUpdated`, `isDeleted`, `quizEdition` ajoutés.
- `quizEdition` testé et fonctionnel.
- Architecture mathématique étudiée et choix du renderer défini, mais implémentation mise en pause à cause du plan FlutterFlow.

---

# 18. CE QU'IL NE FAUT PAS FAIRE SANS RAISON

Ne pas :

- créer plusieurs QuizPage ;
- remplacer `currentQuestionStruct` par une autre architecture ;
- recréer inutilement une `questionsList` ;
- remplacer le Timer natif qui fonctionne ;
- transformer le Timer en Component uniquement pour les couleurs ;
- ajouter plusieurs systèmes de synchronisation inutiles ;
- modifier les champs Firestore déjà validés ;
- supprimer `createdAt`, `lastUpdated`, `isDeleted` ou `quizEdition` ;
- recommencer l'architecture depuis zéro.

Chaque modification importante doit être vérifiée avant d'être adoptée.

---

# 19. PROCHAINES GRANDES ÉTAPES

Maintenant que QuizPage et AppreciationPage peuvent être considérées comme suffisamment stables, deux directions principales sont possibles.

## OPTION A — MODE DUEL

Créer le mode Duel en réutilisant au maximum la logique de QuizPage.

Il faudra déterminer précisément :

- fonctionnement de deux joueurs ;
- questions communes ou différentes ;
- chronomètre ;
- score ;
- synchronisation temps réel ;
- Firebase ;
- logique de fin ;
- interface ;
- éventuellement classement.

Le Duel doit rester suffisamment indépendant pour ne pas casser le quiz normal.

## OPTION B — INTERFACE DES ÉVALUATIONS

Commencer l'interface des évaluations.

Elle pourra utiliser plusieurs types d'interactions :

- glisser-déposer ;
- cases à cocher ;
- choix ;
- associations ;
- classement ;
- autres interactions adaptées aux exercices.

Avant de commencer, il faudra décider si l'évaluation réutilise certaines parties de QuizPage ou possède une structure dédiée.

---

# 20. RÈGLE POUR LE PROCHAIN CHAT

Si ce document est collé dans un nouveau chat, considérer qu'il s'agit de l'état de référence du projet.

Ne pas recommencer les décisions déjà figées.

Si une décision doit être remise en question, expliquer précisément pourquoi et vérifier les informations avant de proposer un changement.

Toujours travailler étape par étape :

**Recherche → comparaison → choix → test → validation → étape suivante.**

Le but est de construire une application durable sans devoir refaire l'architecture plusieurs fois.