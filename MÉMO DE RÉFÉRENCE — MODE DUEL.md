# MÉMO DE RÉFÉRENCE — MODE DUEL
## Application Quiz Burkina Faso — FlutterFlow + Firebase

### 1. Principe général

Le mode Duel sera une fonctionnalité **en ligne**.

Il ne sera pas intégré à notre système SQLite/offline des quiz classiques. SQLite reste destiné aux modes BAC, BEPC, Concours, Révisions, Quiz de la semaine, etc.

Le Duel doit permettre à deux utilisateurs de s'affronter sur **10 questions**.

Il y aura des matières variées : Mathématiques, Français, Histoire, Football 😂, etc.

La matière du Duel sera choisie par le joueur qui **crée le Duel**.

---

# 2. LES DEUX MODES DE DUEL

## A. Duel temps réel

Les deux joueurs jouent simultanément.

### Règles

- Les deux joueurs reçoivent exactement les mêmes 10 questions.
- Les questions sont déterminées au début du Duel.
- Les deux joueurs ne passent pas librement à la question suivante.
- Pour une question donnée, il faut que **les deux joueurs aient répondu** avant de passer à la suivante.
- Le score de l'adversaire est visible en direct.
- La progression de l'adversaire est visible.
- Les résultats des questions peuvent être représentés par 10 petits points/carrés.

Exemple :

Joueur A :
🟢 🟢 🔴 🟢 ⬜ ⬜ ⬜ ⬜ ⬜ ⬜

Joueur B :
🟢 🔴 🟢 ⬜ ⬜ ⬜ ⬜ ⬜ ⬜ ⬜

### Signification

- 🟢 = bonne réponse
- 🔴 = mauvaise réponse
- ⬜ = question pas encore terminée

Le score et les résultats des questions de l'adversaire doivent être synchronisés par Firebase.

La couleur elle-même n'a pas besoin d'être enregistrée dans Firebase : Firebase transmet l'état/résultat, et l'interface détermine la couleur.

---

# 3. Duel asynchrone

Les deux joueurs jouent chacun de leur côté.

### Règles importantes

Lorsqu'un joueur commence :

- il reçoit les mêmes 10 questions que l'adversaire ;
- il joue sans attendre l'adversaire ;
- il ne voit **aucune progression de l'adversaire** pendant sa partie.

Pendant la partie, on affiche seulement l'état de l'adversaire :

### Si l'adversaire joue :

**« En train de jouer... »**

### Si l'adversaire a terminé :

**« Terminé »**

On ne montre PAS pendant la partie :

- ❌ score de l'adversaire ;
- ❌ Question 3/10, 7/10, etc. ;
- ❌ nombre de bonnes réponses ;
- ❌ nombre de mauvaises réponses ;
- ❌ progression avec les 10 carrés ;
- ❌ temps utilisé.

Lorsque les deux joueurs ont terminé, on peut afficher les résultats.

À ce moment-là, l'AppreciationPage peut montrer :

- score des deux joueurs ;
- temps utilisé par chacun ;
- gagnant ;
- égalité éventuelle ;
- félicitations/animations ;
- autres éléments destinés à encourager une revanche.

---

# 4. QUIZPAGE

## Décision actuelle : NE PAS modifier notre QuizPage actuelle

Notre QuizPage actuelle est considérée comme suffisamment stable.

Elle sert aux modes :

- BAC
- BEPC
- Concours
- Révisions
- Quiz de la semaine
- autres quiz classiques

Nous ne voulons pas ajouter une grande quantité de conditions du type :

`si modeQuiz = solo...`
`si modeQuiz = duel...`
`si modeQuiz = realtime...`
`si modeQuiz = async...`

dans les actions déjà fonctionnelles.

### Décision proposée

Créer une page :

**QuizPageDuel**

Elle pourra reprendre :

- le design de QuizPage ;
- l'affichage des questions ;
- les boutons de réponses ;
- le timer ;
- les formules ;
- les images ;
- certaines logiques déjà validées ;

mais sa logique de Duel sera indépendante.

Cela permet de protéger notre QuizPage actuelle.

---

# 5. APPRECIATIONPAGE

Nous conserverons notre principe d'AppreciationPage.

Pour le Duel, elle pourra être adaptée ou utilisée avec une logique spécifique permettant d'afficher le résultat final des deux joueurs.

Pour le Duel asynchrone, elle ne doit apparaître qu'après que **les deux joueurs ont terminé**.

Pour le Duel temps réel, elle apparaît lorsque les 10 questions sont terminées par les deux joueurs.

---

# 6. QUESTIONS DU DUEL

Les deux joueurs doivent recevoir exactement les mêmes questions.

Au début du Duel, une liste de **10 questionIds** sera déterminée.

Conceptuellement :

`questionIds = [id1, id2, id3, ... id10]`

Ces IDs correspondent aux documents de notre collection existante :

**questions**

Nous ne créerons pas une deuxième collection de questions uniquement pour le Duel.

---

# 7. COLLECTION DUEL

Une nouvelle collection Firestore sera probablement créée :

**duels**

Chaque Duel aura un identifiant unique :

`duelId`

La structure exacte n'est PAS encore définitivement figée.

Elle sera décidée après analyse détaillée de :

- joueurs ;
- états ;
- réponses ;
- progression ;
- scores ;
- temps ;
- code d'invitation ;
- matchmaking ;
- sécurité ;
- reconnexion ;
- synchronisation.

### Important

La proposition `playerA / playerB` dans un seul document est une possibilité étudiée, mais elle n'est pas encore une décision définitive.

---

# 8. CRÉER OU REJOINDRE UN DUEL

L'interface devra probablement proposer :

### Créer un Duel

Le joueur :

1. choisit une matière ;
2. crée le Duel ;
3. le système génère un code ;
4. il peut transmettre le code à son ami.

### Rejoindre un Duel

Le deuxième joueur :

1. saisit le code ;
2. rejoint le Duel ;
3. récupère les mêmes 10 questions ;
4. la partie peut commencer.

---

# 9. RECHERCHE D'ADVERSAIRES

Une autre possibilité sera un système d'adversaires disponibles.

Exemple :

**Mathématiques**
- Joueur X — En attente d'un adversaire

**Français**
- Joueur Y — En attente d'un adversaire

L'utilisateur peut sélectionner un adversaire disponible.

Cette partie devra être étudiée avec attention avant construction.

---

# 10. NOTIFICATIONS

Le système devra éventuellement signaler :

- invitation reçue ;
- adversaire rejoint le Duel ;
- Duel prêt ;
- adversaire terminé ;
- Duel terminé ;
- résultat disponible ;
- possibilité de revanche.

La méthode technique des notifications n'est pas encore figée.

---

# 11. SYNCHRONISATION

### Temps réel

Firebase doit permettre aux deux clients de connaître :

- état du Duel ;
- question actuelle ;
- réponse de chaque joueur ;
- score ;
- progression ;
- état terminé/non terminé.

La page Duel écoutera les changements du Duel afin de mettre l'interface à jour.

### Asynchrone

Firebase doit seulement permettre aux joueurs de savoir :

- Duel en attente ;
- joueur A en train de jouer ;
- joueur A terminé ;
- joueur B en train de jouer ;
- joueur B terminé.

Les détails de progression et de score restent cachés jusqu'à la fin.

---

# 12. SCORE ET RÉSULTATS

Le score doit être séparé de la progression.

Exemple :

Un joueur peut avoir :

- Q1 correcte → score 1
- Q2 correcte → score 2
- Q3 incorrecte → score reste 2

Donc le score seul ne suffit pas à représenter les 10 résultats.

Il faudra également conserver l'état/résultat de chaque question du Duel.

Conceptuellement :

`[correct, correct, wrong, pending, ...]`

La structure technique exacte reste à déterminer.

---

# 13. TIMER

Le Duel pourra utiliser un timer.

Mais il faudra décider précisément :

- durée totale ou durée par question ;
- comportement lorsqu'un joueur ne répond pas ;
- comportement lors d'une perte de connexion ;
- comportement si l'application est fermée ;
- comportement lors d'une reconnexion.

Aucune durée de timeout n'est encore figée.

Le « 30 secondes » proposé dans une réponse précédente n'est qu'un exemple et **ne constitue pas une décision**.

---

# 14. CONNEXION / DÉCONNEXION

Le Duel étant en ligne, la connexion est nécessaire.

Cependant, une perte momentanée de réseau ne doit pas automatiquement provoquer une défaite injuste.

Il faudra donc prévoir une logique de :

- connexion perdue ;
- attente ;
- reconnexion ;
- abandon volontaire ;
- joueur réellement déconnecté ;
- éventuellement forfait.

Cette logique devra être étudiée avant construction.

---

# 15. SÉCURITÉ / ANTI-TRICHE

Point important.

Le téléphone du joueur ne doit pas pouvoir simplement dire :

`score = 10`

et imposer ce résultat au serveur.

Il faudra déterminer quelles données le client peut modifier et quelles données doivent être validées côté serveur.

Les règles Firestore et éventuellement Cloud Functions seront étudiées.

Nous ne devons pas ajouter de Cloud Function uniquement parce qu'une IA l'a proposé : nous vérifierons ce qui est réellement nécessaire.

---

# 16. SQLITE ET OFFLINE

### Quiz classiques

Notre architecture reste :

**Google Sheets → Firestore → SQLite → fonctionnement offline**

avec notamment :

- `createdAt`
- `lastUpdated`
- `isDeleted`
- `quizEdition`

### Duel

Le Duel est considéré comme une fonctionnalité **online**.

Il n'est donc pas nécessaire de concevoir le Duel comme un mode offline.

SQLite pourra éventuellement être utilisé plus tard pour certains éléments si cela présente un avantage, mais ce n'est pas une exigence du Duel.

---

# 17. MATIÈRES

Le Duel ne sera pas limité aux matières scolaires classiques.

Il pourra éventuellement contenir :

- Mathématiques ;
- Français ;
- Histoire ;
- Géographie ;
- Culture générale ;
- Football ;
- etc.

La structure devra donc rester suffisamment générale.

---

# 18. RÈGLE DE CONCEPTION IMPORTANTE

Notre méthode de travail reste la même :

### AVANT DE CONSTRUIRE

**1. Rechercher**

→ documentation actuelle  
→ FlutterFlow  
→ Firebase  
→ expériences réelles de développeurs

**2. Comparer**

→ Claude  
→ Gemini  
→ Perplexity  
→ notre propre analyse

**3. Vérifier**

→ distinguer ce qui est réellement possible de ce qui est seulement théorique.

**4. Décider**

→ choisir la solution la plus robuste et durable.

**5. Figer**

→ ne plus changer l'architecture sans raison majeure.

**6. Construire**

→ FlutterFlow étape par étape.

---

# 19. CE QUI EST DÉJÀ DÉCIDÉ

À ce stade, les décisions importantes sont :

✅ Deux modes : temps réel + asynchrone.

✅ 10 questions par Duel.

✅ Même série de questions pour les deux joueurs.

✅ Questions provenant de la collection `questions`.

✅ Duel online.

✅ QuizPage actuelle protégée.

✅ Création d'une `QuizPageDuel`.

✅ Le temps réel montre score + progression/résultat de l'adversaire.

✅ L'asynchrone cache score + progression de l'adversaire pendant la partie.

✅ En asynchrone, l'état visible est seulement « En train de jouer » ou « Terminé ».

✅ Les résultats complets sont révélés lorsque les deux joueurs ont terminé.

✅ La matière est choisie par le créateur du Duel.

❌ La structure exacte de `duels` n'est PAS encore figée.

❌ La structure exacte des joueurs/réponses n'est PAS encore figée.

❌ Le système de matchmaking n'est PAS encore figé.

❌ Les notifications ne sont PAS encore figées.

❌ La sécurité/anti-triche n'est PAS encore figée.

❌ Le système précis de reconnexion n'est PAS encore figé.

❌ Le système exact du timer n'est PAS encore figé.

---

# 20. PROCHAINE ÉTAPE

Ne pas commencer directement à créer les champs Firestore.

La prochaine étape est de concevoir **l'architecture technique détaillée du Duel**.

Ordre recommandé :

### Étape 1
Définir exactement le cycle de vie d'un Duel :

`création → attente → joueur rejoint → préparation → partie → fin → résultats`

### Étape 2
Définir précisément la structure Firestore.

### Étape 3
Définir les données nécessaires pour chaque joueur.

### Étape 4
Définir le fonctionnement exact du Duel temps réel.

### Étape 5
Définir le fonctionnement exact du Duel asynchrone.

### Étape 6
Définir le timer et les cas de déconnexion.

### Étape 7
Définir la sécurité et l'anti-triche.

### Étape 8
Définir les écrans et la navigation.

### Étape 9
Créer les éléments dans FlutterFlow, étape par étape.

**Règle absolue : aucune modification de notre architecture existante tant qu'elle n'est pas nécessaire et validée.**