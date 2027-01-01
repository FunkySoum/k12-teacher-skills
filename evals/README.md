# Évaluations
Ce dossier contient les grilles d'évaluation qui servent à mesurer la qualité des supports de classe K-12 (du primaire à la fin du secondaire) générés par les skills de ce dépôt et de productions similaires. Elles ont été élaborées conjointement par **Learning Commons** et **Anthropic**, qui partagent l'engagement de doter l'IA dans l'enseignement scolaire de critères de qualité transparents et ancrés dans le terrain.

L'objectif est d'obtenir des supports pédagogiques générés par l'IA qui soient explicables et rattachables à des sources faisant autorité : chaque production doit pouvoir être reliée à des programmes scolaires validés, à la recherche sur les apprentissages et à des ressources pédagogiques de qualité, et non à une approximation de ceux-ci.

Chaque critère porte sur un aspect précis d'un support de classe généré par un LLM. Il est conçu pour être utilisé dans des prompts où un LLM joue le rôle de juge, mais il peut aussi être appliqué par des évaluateurs humains ou adapté à une notation déterministe. Nous publions ces critères librement pour que d'autres développeurs, chercheurs et praticiens de l'IA dans l'éducation puissent examiner nos exigences, les réutiliser et contribuer à les améliorer. Ce cadre est évolutif : les critères s'appuient sur une vaste revue de la littérature et sur l'avis d'experts, et nous comptons les réviser à mesure que les connaissances progressent et que nous recevons des retours.

---

## Version française

Les grilles de mathématiques (`math.csv`, `shared.csv`, `differentiation.csv`) sont adaptées au collège et au lycée français : attendu du programme officiel, trace écrite, notations françaises, prérequis nommés avec leur classe. Les critères restent rédigés en anglais, car ils servent de consignes à un modèle évaluateur. Les grilles `ela.csv`, `science.csv`, `social_studies.csv` et `clarifying_question.csv` sont encore américaines. La section « Dépendance aux données » plus bas ne concerne que ces dernières : les skills adaptés n'utilisent pas le Knowledge Graph.

---

## **Contenu du dossier**
| Grille | Description |
| :---- | :---- |
| k12-lesson-plan-creation/rubrics/ | Grilles pour noter les plans de séance : `shared.csv` (critères de base, communs à toutes les séances) et une grille par matière, `math.csv`, `ela.csv`, `science.csv` et `social_studies.csv` |
| k12-lesson-differentiation/rubrics/ | Grilles pour noter les productions différenciées : `differentiation.csv` (critères de différenciation par niveau) et `clarifying_question.csv` (évalue la façon dont le modèle demande des précisions) |
| k12-lesson-prep/rubrics/ | Grille pour noter la préparation d'une séance : `internalization.csv` (l'échange de préparation et la note réservée à l'enseignant) |
| k12-check-for-understanding/rubrics/ | Grille pour noter les évaluations formatives : `math.csv` (qualité des questions, distracteurs fondés sur des erreurs fréquentes et guide de l'enseignant) |

---

## Comment utiliser ces grilles

Chaque grille est un fichier CSV qui contient les champs suivants :

| Champ | Description |
| ----- | ----- |
| `ID` | Identifiant unique du critère (par exemple `P1`, `R3`) |
| `Bucket` | Catégorie principale : `P` (Pedagogy, pédagogie), `R` (Rigor, exigence), `O` (Output/Formatting, production et mise en forme) ou `M` (Model Scaffolding, accompagnement par le modèle) |
| `Criterion` | Nom court du critère |
| `What pass requires` | Condition précise et évaluable à remplir pour que le critère soit validé |
| `Notes` | Justification ou notes de conception |
| `Conditional` | Si ce champ est rempli, le critère ne s'applique que lorsque la condition est remplie (par exemple `K-5`, `ELA-Gr8+`) |

Pour un plan de séance, appliquez d'abord `shared.csv`, puis ajoutez la grille de la matière concernée. Les critères propres à une matière complètent les critères communs. Pour une séance d'ELA (anglais, langue maternelle) en 7th grade (équivalent de la 5e), vous utiliseriez `shared.csv` \+ `ela.csv`.

Les critères conditionnels (signalés dans la colonne `Conditional`) ne s'appliquent que si la condition indiquée est remplie. Par exemple, un critère qui exige des échanges de calcul mental (number talks) de type CGI ne s'applique qu'aux mathématiques de K-5 (école primaire) ; un critère qui exige une variété de sources s'applique aux social studies (histoire-géographie et sciences sociales), mais pas à l'ELA. Si la condition n'est pas remplie, le critère est ignoré, et non compté comme un échec.

Les critères sont notés indépendamment les uns des autres : un échec à `R2` vous apprend quelque chose de précis sur l'exigence cognitive, et pas seulement que la production est « mauvaise ». Selon votre situation, envisagez de suivre le taux de réussite critère par critère sur un ensemble de prompts plutôt que de vous fier à des scores globaux, car ceux-ci peuvent masquer des lacunes importantes.

### Utiliser un LLM comme juge

L'utilisation des grilles demande une mise en place manuelle. Vous pouvez aussi les intégrer à un outil d'évaluation que vous utilisez déjà.

1. Partez d'un ensemble de supports de séance (vous pouvez en générer un nouveau avec les skills de ce dépôt)  
2. Transmettez à un LLM les supports de séance et les grilles CSV correspondantes, avec un prompt de juge qui lui demande de noter les supports `0` ou `1` pour chaque critère de la grille

Vous pouvez utiliser ce prompt système pour configurer votre LLM juge. Il reste en anglais, comme les critères qu'il applique :

```
You are a rigorous educational content evaluator. Your job is to assess whether
AI-generated lesson plan documents meet specific rubric criteria.

You will receive:
  1. The lesson-plan documents as attached files.
  2. The model's final chat response (the text it sent back to the user).
  3. A rubric with criteria to judge against.

Grading rules:
  - Judge criteria in the `M` (Model Scaffolding) bucket against the chat
    response. Judge all other criteria against the attached documents — the
    content must actually be present in the documents, not merely claimed in
    the chat response.
  - Pass means the criterion is clearly and fully met. Fail means it is absent,
    incomplete, or only partially met.

Respond ONLY with a valid JSON array — no preamble, no markdown fences, no
trailing text. Each element: {"id": "...", "pass": true|false,
"explanation": "one sentence"}.
```

Vous pouvez aussi créer un LLM juge pour chaque critère, avec des prompts qui donnent des consignes plus détaillées.

Avec le temps, il est important, pour bien utiliser ces critères, de calibrer la notation en modifiant le champ `What pass requires` ou en ajustant le prompt de vos LLM juges. Nous suggérons une démarche simple et itérative, menée avec des enseignants ou des chercheurs en éducation.

---

## Le cadre P/R/O/M

Chaque critère appartient à l'une de quatre catégories. Celles-ci reflètent deux objectifs complémentaires : la **qualité** (la production témoigne-t-elle d'une pédagogie solide et d'un niveau d'exigence approprié ?) et l'**utilisabilité** (la production est-elle mise en forme et structurée de façon qu'un enseignant puisse vraiment s'en servir ?).

### P — Pédagogie (Pedagogy)

Les critères de pédagogie évaluent la qualité de la conception pédagogique : conformité aux programmes, liens avec les prérequis et avec la suite des apprentissages, modèle d'enseignement adapté, organisation des échanges en classe, attention portée aux difficultés des élèves, choix des visuels et des représentations. Ce sont les critères les plus directement fondés sur la recherche sur les programmes et sur les apprentissages.

Principes pédagogiques essentiels présents dans l'ensemble des critères P :

* **Cohérence avec la progression.** Les skills doivent aider les enseignants à travailler avec le manuel ou la progression qu'ils ont adoptés. Lorsqu'un enseignant utilise une ressource pédagogique de qualité reconnue (high-quality instructional material, HQIM), les productions doivent respecter la logique de conception de cette ressource.  
* **Modèles d'enseignement propres à chaque discipline.** Les grilles varient selon la matière. Celles de mathématiques mesurent la couverture complète de l'attendu et les échanges entre élèves. Celles d'ELA s'appuient sur les sciences de la lecture et repèrent les pratiques non validées à retirer des séances. Celles de sciences exigent une démarche d'investigation, de l'écrit et un raisonnement quantitatif. Celles de social studies portent surtout sur l'analyse des sources et l'argumentation.  
* **Anticipation des difficultés.** Plutôt que de se limiter aux « misconceptions » (terme qui suppose des croyances erronées), les critères P demandent de prendre en compte les *points de difficulté* au sens large : leurs formes récurrentes, leurs causes et les gestes professionnels qui répondent à chacun. Une formule générique comme « certains élèves pourront avoir des difficultés » entraîne un échec.

### R — Exigence (Rigor)

Les critères d'exigence évaluent si la production maintient le niveau d'exigence cognitive attendu pour la classe. Ils sont conçus pour repérer toute baisse du travail intellectuel demandé aux élèves.

Trois vérifications précises :

* **Accès de tous les élèves au niveau de la classe.** Aucun support ne descend en dessous de l'exigence cognitive de l'attendu sans un étayage qui préserve la difficulté essentielle. Les aides ajoutent un appui, elles ne retirent rien. Cela vaut pour toutes les versions des supports différenciés : ceux destinés aux élèves en dessous du niveau attendu couvrent l'attendu en entier, y compris ses cas les plus difficiles, avec un étayage, et non une version simplifiée de la tâche.  
* **Esprit critique sollicité.** Au moins une tâche ou une consigne doit amener les élèves à expliquer un raisonnement, à évaluer une stratégie ou à relier des représentations, et pas seulement à donner une réponse juste.  
* **Autonomie des élèves.** Les supports destinés aux élèves doivent comporter au moins une question ouverte ou réflexive, et pas seulement des exercices guidés ou structurés.

### O — Production et mise en forme (Output/Formatting)

Ces critères évaluent le support lui-même : structure des fichiers correcte, longueur adaptée, séparation entre ce qui s'adresse à l'enseignant et ce qui s'adresse aux élèves, éléments de conception universelle, notes expliquant les choix à l'enseignant. Ils existent parce qu'un plan de séance solide sur le plan pédagogique, mais trop long, présenté de façon confuse ou sans supports pour les élèves, est peu utile en pratique.

Un critère mérite d'être souligné : **conçu pour être adapté par l'enseignant.** Les productions destinées à l'enseignant doivent indiquer explicitement quels éléments ne sont pas négociables (ordre de la progression, niveau d'exigence de la classe, organisation des échanges) et pourquoi. L'enseignant qui veut adapter la séance sait ainsi, sur une base raisonnée, ce qu'il faut préserver.

### M — Accompagnement par le modèle (Model Scaffolding)

Ces critères évaluent le comportement du modèle dans la conversation, et non le contenu du support : demande-t-il les informations manquantes avant de générer, produit-il de lui-même les supports pour les élèves sans qu'on ait à le relancer, et propose-t-il des suites utiles à la fin du premier tour ?

---

## **Dépendance aux données**

Ces skills dépendent du Knowledge Graph (KG) de Learning Commons, un jeu de données sélectionnées et structurées qui réunit des programmes scolaires, des progressions d'apprentissage, des erreurs fréquentes et des ressources pédagogiques de qualité. Les critères qui font référence à des contenus précis issus du KG (par exemple les progressions entre attendus, les erreurs fréquentes d'IM ou les composantes d'apprentissage) nécessitent un accès au KG pour noter correctement de vraies productions de modèles. Pour configurer le serveur MCP de Learning Commons, [voir ici](https://learningcommons.org).
