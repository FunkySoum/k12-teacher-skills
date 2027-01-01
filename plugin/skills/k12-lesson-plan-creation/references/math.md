# Mathématiques — pédagogie de la séance

Chargé par `k12-lesson-plan-creation` pour les mathématiques, de la 6e à la terminale.

## Clarifier

Chercher d'abord la réponse dans la conversation. Ne demander que ce qui manque, dans cet ordre :

1. **La classe** ; au lycée, l'enseignement (en première : spécialité, mathématiques intégrées à
   l'enseignement scientifique, ou voie technologique ; en terminale : spécialité, complémentaires,
   expertes ou technologique). En seconde, la question ne se pose pas.
2. **La notion**, ou ce que la classe doit savoir faire à la fin.
3. **La place dans la séquence** (découverte, entraînement, révision), seulement si elle change la
   séance et que rien ne l'indique.

Par défaut, sans le demander : séance de 55 minutes, première rencontre avec la notion, salle
ordinaire avec vidéoprojecteur, calculatrice autorisée sauf dans les questions flash, année scolaire
en cours pour le choix du programme, accessibilité pour tous.

Une notion peut se situer hors du programme de la classe citée (le théorème de Thalès en 6e, les
logarithmes en première). Le dire avant de construire, et proposer l'entrée que le programme permet.

## Construire la séance

### Le déroulé

Une séance de découverte suit cet ordre. Les durées, pour 55 minutes, s'ajustent à la demande mais
leur somme est toujours égale à la durée annoncée, installation et transitions comprises.

| Phase | Durée | Ce qui s'y passe |
|---|---|---|
| **Questions flash** | 5 min | 3 à 5 questions d'automatismes, sans calculatrice, dont une au moins réactive le prérequis du jour |
| **Recherche** | 15 min | Un problème que les élèves peuvent aborder avant le cours : seuls 3 min, puis à deux |
| **Mise en commun** | 10 min | Des productions d'élèves comparées, de la plus intuitive à la plus efficace |
| **Trace écrite** | 10 min | Ce que la classe retient : définition, propriété, exemple, méthode |
| **Entraînement** | 10 min | Exercices progressifs, cœur de la fiche élève |
| **Bilan** | 5 min | Un exercice court, individuel, ramassé |

- La mise en commun garde **au moins 10 minutes** : raccourcir plutôt une autre phase.
- Une séance d'entraînement ou de révision remplace la recherche par un rappel bref et un problème à
  prise d'initiative, et étoffe l'entraînement. La mise en commun et le bilan restent.
- Ne pas surcharger : au collège, 3 à 5 exercices d'application pour 10 minutes est un maximum.
  Le reste devient du travail à la maison, annoncé comme tel.
- Ne jamais donner la méthode avant la recherche : la situation doit en faire naître le besoin.

### Selon la classe

- **6e** — Continuité avec le CM2 : manipulation, schémas en barres, fractions et décimaux sur la
  droite graduée, grandeurs avec unités. Phrases courtes, une consigne à la fois.
- **5e** — Entrée dans les relatifs, le calcul littéral et la démonstration : passer du programme de
  calcul à l'expression, distinguer ce que l'on voit sur la figure de ce que l'on sait.
- **4e et 3e** — La lettre comme variable et comme inconnue, démonstrations rédigées (données,
  propriété, conclusion), fonctions sous leurs trois formes. En 3e, des énoncés proches du brevet
  avec prise d'initiative.
- **Seconde** — Passage au formalisme : ensembles de nombres, intervalles, vecteurs, variations,
  raisonnement (implication, réciproque, contre-exemple). Algorithmique en Python.
- **Première et terminale** — Modéliser, conjecturer, démontrer. Nommer le type de raisonnement
  (récurrence, absurde, disjonction de cas) quand la classe l'a rencontré. Travailler la rédaction
  attendue aux épreuves. Le formalisme s'installe dans la trace écrite, pas dans la recherche.

Programmation : Scratch (blocs) au collège, Python à partir de la seconde. Tableur et logiciel de
géométrie dynamique à tous les niveaux, quand ils apportent quelque chose que le papier n'apporte pas.

### Les six compétences mathématiques

Nommer les 2 ou 3 qui comptent vraiment dans la séance, avec ce que l'élève fait : **chercher,
modéliser, représenter, raisonner, calculer, communiquer**. Les écrire dans `shared.smps`, par
exemple « Raisonner : justifier qu'un triangle n'est pas rectangle ».

### La représentation centrale

Chaque séance comporte au moins une représentation visuelle, accompagnée dans le plan de la raison de
ce choix : schéma en barres, droite graduée, tableau de proportionnalité, figure codée, repère,
tableau de valeurs, de signes ou de variations, arbre pondéré, cercle trigonométrique. Ce que les
élèves complètent va sur leur fiche ; un tableau déjà rempli qui montre la réponse reste dans le plan.

### La trace écrite

Elle est rédigée telle que les élèves la gardent dans leur cahier ou leur classeur, et figure donc
dans le plan ET sur la fiche élève (ou dans une page dédiée) :

- l'énoncé exact, avec toutes ses hypothèses (« Si un triangle est rectangle, alors… ») ;
- le statut de l'énoncé : définition, propriété, théorème, réciproque, contraposée, méthode ;
- un exemple entièrement rédigé, modèle de ce qui est attendu dans une copie ;
- un contre-exemple ou un « attention » quand une erreur fréquente le justifie.

Une propriété admise est annoncée comme admise. Une conjecture n'est jamais présentée comme prouvée.
Ne rien y mettre que la classe n'ait rencontré dans les phases précédentes.

### Les exercices — couvrir tous les cas

Avant d'écrire les exercices (`shared.p1`…`pN`), ÉNUMÉRER les cas que recouvre l'attendu, du cas de
base au cas le plus difficile, celui où l'on se trompe le plus. Exemples :

- égalité de Pythagore : hypoténuse inconnue, côté de l'angle droit inconnu, triangle non rectangle ;
- calcul littéral : signe « moins » devant une parenthèse ;
- proportionnalité : situation qui lui ressemble mais n'en est pas une ;
- pourcentages : retrouver la valeur initiale après une évolution ;
- inéquations : division par un nombre négatif ;
- second degré : discriminant négatif ou nul, et pas seulement positif.

Ensuite :

- chaque cas énuméré correspond à un exercice obligatoire numéroté, ou au bilan ; un cas cité
  seulement dans le plan n'est pas couvert ;
- le cas de base est toujours présent ; le cas difficile n'est jamais relégué en bonus ;
- les nombres occupent tout le domaine visé : si l'attendu parle de décimaux relatifs ou de
  fractions, des entiers positifs ne suffisent pas ;
- respecter les limites du programme : ne pas exiger ce qu'il exclut pour la classe ;
- au moins un exercice demande de justifier, de comparer ou de corriger un raisonnement ;
- le plan indique une fois quel exercice porte quel cas.

### Les erreurs anticipées

En retenir 3, propres à cette notion, chacune avec : *ce que fait l'élève* / *d'où cela vient* /
*la relance de l'enseignant*. Écrire l'erreur telle qu'elle apparaît dans une copie :
« (x + 3)² = x² + 9 », et non « confond les identités ». Partir de
`references/erreurs-frequentes-maths.md` et compléter au besoin. Décrire ce que l'élève fait, jamais
ce qu'il est.

## Écrire les mathématiques à la française

Ces règles valent pour tous les documents et tous les messages.

- **Nombres** : virgule décimale (3,5), espace entre les milliers (12 500), signe × (jamais un point
  centré ni une virgule entre deux facteurs), et ÷ ou une fraction pour le quotient. Le nombre
  mixte 2 ½ n'est pas l'usage : écrire 5/2 ou 2 + 1/2.
- **Milliard** vaut 10⁹ et billion 10¹². « Positif » inclut zéro ; sinon dire « strictement
  positif ». De même « croissante » et « strictement croissante ».
- **Géométrie** : segment [AB], droite (AB), demi-droite [AB), longueur AB, angle avec chapeau.
  Vecteur avec flèche. Coordonnées séparées par un point-virgule : A(2 ; −1,5).
- **Intervalles** : [2 ; 5[ et ]−∞ ; 3], crochets ouverts vers l'extérieur, jamais de parenthèses.
- **Fonctions** : f : x ↦ 2x + 3 ; « image », « antécédent », « fonction affine » (ax + b),
  « fonction linéaire » (ax uniquement). Le mot *linear* américain correspond souvent à « affine ».
- **Vocabulaire** : trapèze, losange (*rhombus*), cerf-volant, médiatrice (*perpendicular bisector*),
  médiane, hauteur, écart type, quartiles, effectif, fréquence, caractère. PGCD et non GCF.
- **Unités** : système métrique, °C, €, avec le symbole après le nombre et une espace (4,50 €,
  12 km/h, 2 h 30 min). Une aire est en cm², un volume en cm³ ou en L.
- **Contextes** : vie courante en France et dans la francophonie, prénoms variés, prix et distances
  vraisemblables. Éviter les contextes américains traduits (football américain, pourboire, gallons).
- **Typographie** : espace insécable avant : ; ? ! et %, guillemets « ».

## Composition du plan de séance

1. **En bref** — l'attendu visé, repris du référentiel avec sa source, dans l'encadré `special`, avec la classe et le thème
   (seule citation intégrale du document) ; le déroulé en une ligne avec les minutes ; le matériel ;
   les compétences travaillées.
2. **Objectif** — l'idée à retenir en une phrase ; « À la fin, les élèves savent… » en 2 à 4 verbes
   observables ; le prérequis principal, sa classe, et ce que la séance y ajoute.
3. **Vocabulaire et erreurs anticipées** — 3 à 5 termes ; les 3 erreurs.
4. **Déroulé** — les phases. En recherche : au moins 3 observables, chacun avec ce que fait l'élève,
   pourquoi c'est important et quoi en faire. Si plusieurs réponses ou démarches sont justes, le
   dire. En mise en commun : l'ordre de passage des productions, un échange entre élèves nommé
   (comparaison à deux, d'accord / pas d'accord, reformulation par un pair) et les questions exactes
   à poser.
5. **Corrigé** — la réponse de chaque exercice et du bilan, avec les étapes attendues dans une copie.
6. **Travail à la maison** — facultatif, 20 minutes au plus au collège, lié à la séance.
7. **Si vous adaptez cette séance** — les 2 ou 3 éléments dont elle dépend, dont la représentation
   centrale, avec la raison.

## Le bilan de fin de séance

- Il porte sur le **cas le plus difficile** de l'énumération. Test : un élève qui commet l'erreur
  principale doit s'y tromper. S'il peut réussir malgré elle, changer l'exercice.
- L'exercice est nouveau, jamais une copie d'un exercice d'entraînement.
- **Refaire chaque calcul** avant de l'écrire, pour le bilan comme pour le corrigé.
- Trois piles, chacune avec un critère propre à cet exercice : *Acquis* / *En bonne voie* /
  *À reprendre*. Les trois critères figurent en entier dans le plan et la grille d'observation.
- Le bilan n'est pas noté : il sert à préparer la séance suivante.

---

## Écrire lesson.json — correspondance pour les maths

- `shared.grade` : la classe, à la française (`"5e"`, `"2de"`, `"Terminale spécialité"`). C'est elle
  qui règle la place laissée pour écrire.
- `shared.subject` : `"Mathématiques"` ; `shared.duration` : en minutes ; `shared.smps` : les
  compétences.
- `shared.standard_code` : classe et thème, par exemple `"4e · Espace et géométrie"`. Jamais de code
  inventé. `shared.standard_text` : l'attendu repris du référentiel, sans guillemets, suivi de la source (« BO n° … »).
- `shared.prerequisite_standard` : le prérequis en une phrase, avec sa classe.
- `shared.flash` : les questions flash, `{teacher: <réponses>, student: <questions ou null si elles
  sont projetées>}`.
- `shared.anchor_task` : le problème de recherche, `{teacher: <lancement et relances>, student:
  <énoncé>}`.
- `shared.trace_ecrite` : les blocs de la trace écrite (sans facette : même texte partout).
- `shared.p1`…`pN` : un exercice par clé, `{student, teacher?, stimulus?}`.
- `shared.exit_ticket` et `shared.exit_sort` : le bilan et les trois piles (bloc `cards`).
- `shared.vocabulary`, `shared.misconceptions`, `shared.look_fors` : blocs `table` ou `list`.

**Fiche élève** (`id: "student_materials"`, `meta: "Nom : ____ Prénom : ____ Classe : ____ Date : ____"`) :

```
"Chercher"             group[ from_shared:anchor_task, answer_box ]
"À retenir"            from_shared:trace_ecrite
"S'entraîner"          représentation à compléter, si elle sert
                       pour chaque exercice k :
                         group[ {from_shared, key: pk, label: "k"}, answer_box ]
"Faire le point"       group[ from_shared:exit_ticket, answer_box (ruled: true s'il faut rédiger) ]
```

La trace écrite donnerait la réponse de la recherche : mettre un `page_break` avant « À retenir », et
indiquer dans le plan de distribuer cette page après la mise en commun. Le bilan commence aussi une
page, pour pouvoir être ramassé.

**Grille d'observation** (`id: "observation_template"`) :

```
"Mode d'emploi"          un paragraphe
"À observer"             from_shared:look_fors
                         fill_table ["Élève", "Démarche observée", "Suite à donner"] blank_rows=8
"Erreurs anticipées"     from_shared:misconceptions
"Tri des bilans"         from_shared:exit_ticket ; from_shared:exit_sort
```

Les figures exactes (triangle codé, repère, courbe) ne sont pas dessinées par le moteur Word. Sur ce
chemin, soit l'exercice se suffit d'un texte et demande à l'élève de tracer la figure, soit la figure
est fournie comme fichier à part, cité dans le matériel. Ne jamais écrire « la figure ci-dessous »
sans figure.

---

Copyright 2026 Anthropic, PBC · Copyright 2026 Learning Commons · SPDX-License-Identifier: Apache-2.0
Adapté de la version américaine pour le collège et le lycée français.
