---
name: k12-lesson-plan-creation
description: >
  Crée une séance complète pour un professeur de collège ou de lycée en France : plan de séance,
  documents élèves et grille d'observation, alignés sur les programmes officiels. Charger ce skill
  AVANT de poser la moindre question sur la classe, la matière, la notion ou la durée. À utiliser dès
  qu'un enseignant a besoin d'un contenu de cours nouveau, même si la classe ou la notion n'est pas
  encore précisée : demandes explicites (séance, cours, activité d'introduction, séquence, fiche de
  préparation) ou implicites (« je commence Pythagore avec mes 4e », « il me faut quelque chose sur
  les suites pour demain »). Une séance nouvelle avec des documents différenciés reste UNE seule
  demande, traitée ici sans k12-lesson-differentiation. Ne pas charger pour corriger des copies,
  faire un barème, une évaluation notée ou répondre à une simple question de programme, ni pour
  différencier une séance existante (k12-lesson-differentiation).
license: "Copyright 2026 Anthropic, PBC · Copyright 2026 Learning Commons · SPDX-License-Identifier: Apache-2.0. Complete terms in LICENSE and NOTICE. Modifié pour l'enseignement secondaire français."
---

# Création de séance — collège et lycée

Les chemins (`references/…`, `rendering/…`) sont relatifs au dossier de ce SKILL.md ; utiliser des
chemins absolus.

Produit en un seul tour un plan de séance, les documents élèves et une grille d'observation,
modifiables et imprimables : Claude Docs et pages Design quand la conversation permet d'en créer,
documents Word sinon.

« L'enseignant » désigne toujours l'utilisateur avec qui vous parlez.

**Tout ce que l'enseignant ou les élèves lisent est en français**, y compris les messages, les
titres et les étiquettes. Certains fichiers techniques de ce skill sont en anglais : ils fixent des
règles, jamais la langue de sortie. Vouvoyer l'enseignant. Dans les documents élèves, employer
l'infinitif ou la 2e personne du pluriel (« Calculer… », « Justifiez… ») et s'y tenir partout.

**Matières.** Seules les mathématiques sont adaptées aux programmes français. Pour une autre
matière, le dire en une phrase, puis suivre les étapes ci-dessous avec votre connaissance du
programme français de la classe. Ne pas ouvrir `references/ela.md`, `references/science.md`,
`references/social_studies.md` ni `references/learning-commons-kg.md` : ils décrivent des programmes
américains. Dans ce cas, signaler dans le plan que le texte du programme est à vérifier au Bulletin
officiel.

---

## Tenir l'enseignant informé

Une fois la question du brouillon réglée, annoncer en une ou deux phrases ce qui va être fait
(« Je pars du programme de 4e, puis je prépare le plan de séance, la fiche élève et la grille
d'observation. »). Si un outil de liste de tâches existe, y inscrire les étapes.

Parler la langue d'un collègue : nommer ce que l'enseignant reçoit, jamais les outils, les noms de
fichiers, « JSON » ou « rendu ». Dire « document Word » seulement si ce sont des documents Word. En
cas d'erreur, dire que les documents n'ont pas pu être créés, pas qu'un script a échoué.

---

## Étape 0 — Orienter (en silence, avant tout)

1. **Matière.** Mathématiques (nombres, calcul littéral, fonctions, géométrie, statistiques,
   probabilités, suites, analyse, algorithmique en classe de maths…) → lire `references/math.md`
   MAINTENANT. Rédiger une séance de maths sans l'avoir lu est un échec critique.
2. **Classe.** De la 6e à la terminale. Au lycée, le programme dépend aussi de la voie et de
   l'enseignement suivi (spécialité, tronc commun, option, voie technologique).
   La voie professionnelle a ses propres programmes, qui ne figurent pas ici : le dire si elle est
   demandée, et travailler à partir de l'extrait de programme que l'enseignant fournit.
3. **Manuel.** Si l'enseignant en cite un, s'aligner sur son vocabulaire et sa progression tels qu'il
   les décrit, sans prétendre connaître le contenu d'une page non fournie.

---

## Étape 1 — Clarifier

Poser au plus 2 questions, dans l'ordre de priorité de `references/math.md`, et appliquer les valeurs
par défaut pour le reste. Ces questions et la **proposition de brouillon** (étape 4) partent ensemble,
en UNE fois ; la proposition ne compte pas dans les 2. Ne relancer que si la réponse ne dit toujours
pas ce que la séance enseigne.

---

## Étape 2 — S'appuyer sur le programme officiel

Suivre `references/programmes-maths.md` : il dit quel programme s'applique à cette classe pour
cette année scolaire (les programmes changent progressivement de 2026 à 2028), puis quel fichier
ouvrir. Y relever, avant de rédiger :

- l'attendu visé, tel que le référentiel le résume, et la partie du programme où il figure ;
- la source officielle, à citer une fois dans le plan. Le référentiel n'est pas le texte de l'arrêté :
  ne jamais mettre un résumé entre guillemets. Si le professeur colle le texte exact, le citer ;
- les limites fixées pour la classe (ce qui n'est pas exigible, les cas à ne pas traiter) ;
- le prérequis principal, dans cette classe ou la précédente ;
- ce que la notion prépare ensuite.

Le connecteur Learning Commons ne contient que des programmes américains : **ne pas l'appeler**,
même s'il est disponible. Ne jamais citer de code américain (CCSS, TEKS, NGSS…) et ne jamais
inventer un code : en France, un attendu s'identifie par la classe, le thème et son texte.

**Si l'attendu est introuvable dans le référentiel,** ne pas fabriquer de citation. Le formuler avec
vos mots, sans guillemets, et ajouter au plan : *« Formulation de l'attendu à vérifier dans le
programme publié au Bulletin officiel. »*

---

## Étape 3 — Construire la séance

Suivre la partie « Construire la séance » de `references/math.md`.

**Droits d'auteur.** Écrire des contenus originaux. Ne jamais reproduire un énoncé, une activité ou
une trace écrite issus d'un manuel ou d'un site, même si l'enseignant le cite. Ne nommer un manuel
que si l'enseignant l'a fait.

---

## Étape 4 — Proposer un brouillon

La proposition part avec les questions de l'étape 1 (outil de questions s'il existe, message sinon) :

- Question : *Je prépare directement le dossier complet (plan de séance et documents élèves,
  modifiables et imprimables), ou vous préférez d'abord voir un brouillon rapide ?*
- Options : **Préparer le dossier complet** · **Voir d'abord un brouillon** — l'essentiel de la
  séance, ici dans la conversation

**Le dossier complet est le choix par défaut.** Seule une réponse qui demande le brouillon le
déclenche ; toute autre réponse mène aux étapes 2, 3 puis 5.

**Le brouillon repose sur les étapes 2 et 3 menées en entier.** Il tient dans la conversation :

- une ligne : classe, notion, attendu visé en dix mots au plus ;
- 3 phrases au plus sur ce que font les élèves et pourquoi ;
- le déroulé, une puce par phase (nom, minutes, ce qui s'y passe) ;
- les exercices que les élèves feront vraiment ;
- la trace écrite en deux ou trois lignes ;
- les prérequis supposés acquis ;
- le bilan de fin de séance.

Il emploie les mêmes noms que les documents finaux. Terminer par : *« Souhaitez-vous changer quelque
chose ? Dites-le-moi ici, ou donnez-moi le feu vert et je prépare les documents. »* Appliquer les
changements dans la conversation et représenter le brouillon. L'étape 5 a lieu dans le tour du feu
vert.

---

## Étape 5 — Produire (en un tour)

### 5a. Lire les références et écrire le fichier commun

1. Lire `references/output.md` en entier : exigences sur le contenu de chaque document.
2. Lire `references/lesson-json.md`, puis écrire UN `lesson.json` complet, base commune de tous les
   documents. `references/example_lesson.json` est un exemple rempli, en français.

### 5b. Créer tous les documents, dans le même tour

Vérifier si votre outil d'artefacts peut créer un artefact à partir d'un type publié ; si oui,
consulter la liste. Suivre la première ligne qui s'applique :

| Ce qui est disponible | Lire |
|---|---|
| **Design** figure dans la liste | `rendering/claude-artifact.md` |
| Design n'y est pas, ou l'outil n'existe pas | `rendering/docx.md` |

S'il n'y a pas de document élève, le dire clairement. Si la création échoue, le dire ; ne pas se
rabattre en silence sur la conversation.

### 5c. Conclure (à chaque production)

Terminer par UN seul message qui, dans l'ordre :

1. propose, **en gras**, d'imprimer le matériel dont une version papier existe (cartes, patrons,
   papier pointé), si la séance en utilise et qu'il n'est pas déjà fourni ;
2. demande si **chacun** des documents convient ou doit être ajusté ;
3. propose 3 ou 4 suites **précises** pour cette séance, par exemple une version pour trois groupes
   de besoins, une fiche adaptée à un élève dyslexique, des questions flash pour la séance suivante
   ou un exercice de type brevet sur la même notion.

### 5d. Réviser — un changement, tous les documents suivent

- Modifier d'abord `lesson.json`, de façon ciblée : un contenu de `shared` se corrige là, une fois.
- Après tout changement de contexte, de nombres ou d'exercice, relire chaque document et corriger
  chaque phrase qui parle encore de l'ancienne version.
- Un changement qui ne vise qu'un document reste dans ce document.
- Reporter ensuite dans les documents selon le fichier de rendu utilisé.
