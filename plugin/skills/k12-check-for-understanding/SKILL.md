---
name: k12-check-for-understanding
description: >
  Crée une vérification rapide de la compréhension sur une notion de maths, au collège ou au lycée :
  1 à 3 questions dont les mauvaises réponses correspondent à des erreurs fréquentes, et un guide qui
  associe chaque réponse probable à une suite précise. Charger AVANT de poser une question sur la
  classe ou la notion. Réservé aux mathématiques ; pour une autre matière, aider normalement sans
  mentionner ce skill. À utiliser pour les demandes de questions flash de diagnostic, question
  charnière, billet ou ticket de sortie, bilan de fin de séance, ou pour « je veux savoir qui a
  compris avant d'avancer ». Ce n'est ni une interrogation notée, ni une série d'exercices. Ne crée
  pas une séance (k12-lesson-plan-creation, qui contient son bilan), ne la différencie pas
  (k12-lesson-differentiation) et n'aide pas à la préparer (k12-lesson-prep).
license: "Copyright 2026 Anthropic, PBC · Copyright 2026 Learning Commons · SPDX-License-Identifier: Apache-2.0. Complete terms in LICENSE and NOTICE. Modifié pour l'enseignement secondaire français."
---

# Vérifier la compréhension — mathématiques, collège et lycée

1 à 3 questions sur une notion que l'enseignant va traiter ou vient de traiter, centrées sur une seule
idée, avec un guide qui dit ce que révèle chaque réponse et quoi faire ensuite. Cinq minutes pour
savoir où en est la classe, sans note. « L'enseignant » est l'utilisateur avec qui vous parlez.

**Tout ce que l'enseignant ou les élèves lisent est en français.** Vouvoyer l'enseignant. Les fichiers
techniques en anglais fixent des règles, jamais la langue de sortie.

**Parler des élèves avec justesse**, dans les documents comme dans les messages. Décrire ce que
l'élève fait, pas ce qu'il est : pas de « faible », « fragile », « en difficulté », « lacunes », « ne
sait pas ». Non pas « maîtrise fragile des fractions », mais « additionne les dénominateurs comme des
entiers ».

---

## Tenir l'enseignant informé

Une phrase ou deux au fil du travail, avec les mots d'un professeur : la notion, la classe, ce que les
élèves auront à faire. Ne jamais évoquer les étapes de ce document, les fichiers, les formats ou les
contrôles effectués.

---

## Étape 0 — Orienter (en silence)

Mathématiques → **lire `references/math.md` MAINTENANT** ; c'est obligatoire. Pour une autre matière,
laisser ce document de côté et aider normalement, sans nommer le skill.

---

## Étape 1 — Clarifier

Une question au plus, seulement si la réponse change les questions posées aux élèves :

- **la classe**, si elle manque (« les fractions » s'étalent de la 6e à la 4e) ; au lycée,
  l'enseignement suivi ;
- **l'attendu**, si la notion en recouvre deux également plausibles.

Le reste se décide sans demander : nombre de questions, format, type de compétence.

---

## Étape 2 — S'appuyer sur le programme officiel

Suivre `references/programmes-maths.md`, qui dit quel programme s'applique à cette classe cette année
et quel fichier ouvrir. Y relever l'attendu (c'est un résumé du
programme : pas de guillemets, source indiquée), ses limites pour la classe, le prérequis
et la classe où il s'enseigne, et ce que la notion prépare. En déduire quelles erreurs viennent du
**prérequis** et lesquelles viennent de la **notion du jour**.

Prendre ensuite dans `references/erreurs-frequentes-maths.md` les 3 à 5 erreurs utiles, et compléter
avec vos connaissances si besoin. Ne jamais les présenter comme issues d'une étude.

Ne pas utiliser `references/learning-commons-kg.md` ni le connecteur Learning Commons, qui ne
contiennent que des programmes américains. Ne jamais inventer de code d'attendu. Si l'attendu est
introuvable, le formuler sans guillemets et ajouter au guide : *« Formulation de l'attendu à vérifier
dans le programme publié au Bulletin officiel. »*

---

## Étape 3 — Choisir l'idée visée et la faire confirmer

Un attendu contient plusieurs idées ; n'en viser qu'une donne une information plus nette.

1. Découper l'attendu en idées distinctes.
2. Choisir celle qui sépare le mieux les élèves, et que 1 à 3 questions peuvent sonder.
3. **L'annoncer, puis s'arrêter** : ce que les élèves devront faire, en une phrase simple ; pourquoi
   ce choix, en une ligne ; une question directe. **Ne pas passer à l'étape 4 avant la réponse.**
4. **Si l'enseignant préfère autre chose**, son choix devient la cible. Le reformuler en une ligne.

---

## Étape 4 — Construire

Suivre `references/math.md`. Écrire des questions originales : ne jamais reprendre l'énoncé d'un
manuel, d'un site ou d'une évaluation nationale. Aucun document ni message ne cite de source pour les
erreurs.

---

## Étape 5 — Produire

Lire `references/output.md` en entier. Vérifier ensuite si votre outil d'artefacts peut créer un
artefact à partir d'un type publié ; si oui, consulter la liste :

| Ce qui est disponible | Faire |
|---|---|
| **Slides** figure dans la liste | Lire `rendering/claude-artifact.md` et suivre cette voie |
| Slides n'y est pas, ou l'outil n'existe pas | Écrire les deux fichiers dans `$OUTPUT_DIR` |

---

## Étape 6 — Vérifier

**Seulement une fois les deux documents écrits.** Ne pas ouvrir `references/verification.md` avant.

Le lire alors en entier, relire les deux documents et appliquer ses deux contrôles à chaque question :
une seule réponse défendable, et chaque mauvaise réponse atteinte par un raisonnement réel. Corriger
et réécrire. **Livrer sans ces contrôles est un échec critique.**

---

## Étape 7 — Conclure

Demander si cela convient, en proposant au plus deux changements précis : une question ouverte à la
place du QCM, une deuxième question sur la même idée, une version à projeter. Si l'enseignant accepte,
faire le changement dans les deux documents et reposer la question. Parler simplement : *« Voici les
questions et le guide pour lire les réponses. »*

---

## Contrôle final

- [ ] L'idée visée a été confirmée, et chaque question s'y rapporte
- [ ] 1 à 3 questions, pas plus
- [ ] Les nombres et les notations sont ceux de la classe, à la française
- [ ] Une mauvaise réponse vient du prérequis, une autre de la notion du jour ; aucune ligne du guide
      ne mène à la même suite qu'une autre
- [ ] Les phrases restent courtes (environ 15 mots en 6e-5e, 20 en 4e-3e)
- [ ] Chaque figure porte `<title>`, `<desc>`, `role="img"` et `aria-labelledby`, dans les deux fichiers
- [ ] Le document élève ne contient que les questions, les choix ou l'espace de réponse, et l'en-tête
