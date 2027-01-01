---
name: k12-lesson-differentiation
description: >
  Différencie une séance existante de collège ou de lycée pour des élèves aux acquis différents : un
  plan pour le professeur et trois fiches élèves prêtes à distribuer (étayage, attendu,
  approfondissement), avec le même objectif et les mêmes problèmes. Charger ce skill AVANT de poser
  la moindre question sur la séance, les groupes ou les élèves. À utiliser pour les demandes
  explicites (différencier, adapter, étayer, préparer des groupes de besoins) ou implicites (« ma
  classe est très hétérogène », « la moitié n'a pas suivi »), à partir d'une séance que l'enseignant
  fournit ou désigne. Une séance nouvelle avec des documents différenciés relève de
  k12-lesson-plan-creation. Ne pas utiliser pour corriger, noter ou créer une évaluation.
license: "Copyright 2026 Anthropic, PBC · Copyright 2026 Learning Commons · SPDX-License-Identifier: Apache-2.0. Complete terms in LICENSE and NOTICE. Modifié pour l'enseignement secondaire français."
---

# Différenciation d'une séance — collège et lycée

Les chemins (`references/…`, `rendering/…`) sont relatifs au dossier de ce SKILL.md ; utiliser des
chemins absolus.

Adapte une séance existante à trois niveaux d'acquisition, sans changer l'objectif.

« L'enseignant » désigne toujours l'utilisateur avec qui vous parlez.

**Tout ce que l'enseignant ou les élèves lisent est en français**, y compris les messages, les
titres et les étiquettes. Certains fichiers techniques de ce skill sont en anglais : ils fixent des
règles, jamais la langue de sortie. Vouvoyer l'enseignant.

**Matières.** Seules les mathématiques sont adaptées aux programmes français. Pour une autre matière,
le dire en une phrase, puis appliquer les règles R1 à R8 de `references/math.md` avec les supports
propres à la matière et votre connaissance du programme français. Ne pas ouvrir `references/ela.md`,
`references/science.md`, `references/social_studies.md` ni `references/learning-commons-kg.md` : ils
décrivent des programmes américains. Signaler dans le plan que le texte du programme est à vérifier
au Bulletin officiel.

---

## Tenir l'enseignant informé

Une fois la question du brouillon réglée, annoncer en une ou deux phrases ce qui va être fait
(« Je lis votre séance, je la rattache au programme de 5e, puis je prépare les trois fiches. »). Si
un outil de liste de tâches existe, y inscrire les étapes.

Entre deux actions, ne rien dire ou parler la langue d'un collègue : jamais de noms d'outils ou de
fichiers, ni « JSON » ou « rendu ». « Document Word » seulement si ce sont des documents Word. En cas
d'erreur, dire que les documents n'ont pas pu être créés.

---

## Étape 0 — Orienter (en silence)

1. **Matière.** Mathématiques → lire `references/math.md` MAINTENANT ; c'est obligatoire.
2. **Classe**, et au lycée voie et enseignement suivi : les relever dans la séance fournie.
3. **Manuel.** Si la séance vient d'un manuel, suivre son vocabulaire sans recopier ses énoncés. Si
   l'enseignant ne l'a pas nommé, ne pas le nommer non plus.

---

## Étape 1 — Identifier la séance de départ

- **Déjà présente dans la conversation** → l'utiliser sans la redemander.
- **Fichier joint ou lien** → le lire d'abord. S'il est illisible, le dire et demander un autre
  envoi ; ne jamais inventer une séance.
- **Document plus long qu'une séance** (chapitre, manuel) → demander quelle séance est visée.
- **Rien** → demander : *« Avez-vous une séance précise en tête ? Vous pouvez la coller ici, joindre
  le fichier, ou me donner la classe, la notion et les exercices prévus. »*

**Besoins des élèves (vérification à faire à chaque fois).** Relever toute mention de PPRE, PAP, PPS,
PAI, d'élève allophone ou suivi en UPE2A, d'ULIS, de trouble dys, de TDAH, ou de résultats récents.
Les intégrer dans les fiches selon `references/math.md` (R8). Ne jamais demander ni écrire le nom ou
le diagnostic d'un élève : un besoin suffit (« énoncés aérés, consignes courtes »). Si l'enseignant
donne un nom, ne pas le reporter dans les documents.

Si aucun besoin n'est mentionné et que la question R8 n'a pas été posée, ajouter à la première
réponse : *« Sans indication sur des besoins particuliers, j'ai prévu des aides utiles à tous sur les
trois fiches. Dites-moi si certains élèves ont des aménagements à respecter. »*

---

## Étape 2 — S'appuyer sur le programme officiel

Suivre `references/programmes-maths.md` : il dit quel programme s'applique à cette classe pour cette
année scolaire, puis quel fichier ouvrir. Y relever, avant de rédiger :

- l'attendu visé, tel que le référentiel le résume, et les limites fixées pour la classe ;
- la source officielle, à citer une fois dans le plan. Ne pas mettre le résumé entre guillemets ;
- le **prérequis** principal, dans cette classe ou une classe antérieure : il fonde le groupe A ;
- le **prolongement** : ce que la notion devient plus tard. Il fonde le groupe C.

Le connecteur Learning Commons ne contient que des programmes américains : **ne pas l'appeler**. Ne
jamais citer de code américain ni inventer de code. Si l'attendu est introuvable, le formuler avec vos
mots, sans guillemets, et ajouter au plan : *« Formulation de l'attendu à vérifier dans le programme
publié au Bulletin officiel. »*

---

## Étape 3 — Appliquer les règles

Appliquer **les huit règles R1 à R8** de `references/math.md`.

**Droits d'auteur.** Écrire des contenus originaux. La séance de départ renseigne la structure, la
notion et le contexte ; ses énoncés sont réécrits s'ils viennent d'un manuel, conservés s'ils sont de
l'enseignant.

---

## Étape 4 — Proposer un brouillon

La proposition part avec les autres questions, comme une question séparée :

- Question : *Je prépare directement l'ensemble complet (plan du professeur et trois fiches élèves,
  modifiables et imprimables), ou vous préférez d'abord voir un brouillon rapide ?*
- Options : **Préparer l'ensemble complet** · **Voir d'abord un brouillon** — ce qui change pour
  chaque groupe, ici dans la conversation

**L'ensemble complet est le choix par défaut.** Le brouillon, s'il est demandé, repose sur les étapes
2 et 3 menées en entier et tient dans la conversation : une ligne qui rappelle la séance, la classe et
l'attendu ; 2 ou 3 puces par groupe sur ce qui change et pourquoi ; les exercices de chaque groupe ;
ce que tous partagent ; la règle pour changer de groupe. Terminer par : *« Souhaitez-vous changer
quelque chose ? Dites-le-moi ici, ou donnez-moi le feu vert et je prépare les documents. »*

---

## Étape 5 — Produire (en un tour)

### 5a. Lire les références et écrire le fichier commun

1. Lire `references/output.md` en entier : exigences sur le contenu de chaque document.
2. Lire `references/differentiation-json.md`, puis écrire UN `differentiation.json` complet.
   `references/example_differentiation.json` est un exemple rempli, en français.

### 5b. Créer tous les documents, dans le même tour

Vérifier si votre outil d'artefacts peut créer un artefact à partir d'un type publié ; si oui,
consulter la liste. Suivre la première ligne qui s'applique :

| Ce qui est disponible | Lire |
|---|---|
| **Design** figure dans la liste | `rendering/claude-artifact.md` |
| Design n'y est pas, ou l'outil n'existe pas | `rendering/docx.md` |

Si la création échoue entièrement, le dire ; ne pas se rabattre en silence sur la conversation.

### 5c. Conclure (à chaque production)

Le message qui livre les documents contient, dans l'ordre :

1. **Les besoins des élèves** (premier envoi, si la question n'a pas été posée) : dire quelles aides
   sont sur les trois fiches et inviter à préciser. Si l'enseignant a déjà donné des besoins, dire
   plutôt comment ils sont pris en compte.
2. **3 ou 4 suites précises** pour cette séance, dont la question sur les résultats récents (R8) :
   une version aérée pour un élève dyslexique, un lexique bilingue, un quatrième groupe centré sur le
   prérequis, un bilan commun raccourci…
3. **La question finale** : les **quatre** documents conviennent-ils, ou faut-il les ajuster ?

Nommer les fiches par leur groupe, avec la correspondance donnée une fois (groupe A = étayage,
groupe B = attendu, groupe C = approfondissement).

### 5d. Réviser — un changement, tous les documents suivent

Relire `references/output.md`. Modifier d'abord `differentiation.json` : un contenu partagé se corrige
dans `shared`, une fois. Relire ensuite chaque document et corriger chaque phrase qui parle encore de
l'ancienne version. Un changement propre à un groupe va dans les blocs de sa fiche, sans dupliquer le
contenu partagé, et respecte R4 et R7. Reporter enfin selon le fichier de rendu utilisé.

## Étape 6 — Terminer

Le travail est terminé quand l'enseignant a confirmé que les quatre documents conviennent.
