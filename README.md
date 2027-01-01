# Skills pour les professeurs français de collège et lycée

Version française, en cours, de [k12-teacher-skills](https://github.com/anthropics/k12-teacher-skills) (Anthropic et Learning Commons, licence Apache 2.0).

| Partie | État |
| --- | --- |
| Mathématiques, 6e à terminale (voies générale et technologique) | Adaptées |
| Français, sciences, histoire-géographie | Pas encore adaptés : `ela.md`, `science.md` et `social_studies.md` suivent toujours les programmes américains |
| Voie professionnelle, SEGPA | Non couvertes |

**Programmes.** `references/programmes-maths.md` dit quel programme s'applique à chaque classe de 2026 à 2029. Il renvoie à un résumé par classe dans `references/programmes-maths/`. Ce sont des résumés faits à partir des textes publiés, pas le texte officiel : ils sont à relire par un professeur de mathématiques.

**Fichiers en double.** Chaque skill doit fonctionner seul. Reporter donc toute modification :
- `programmes-maths.md`, `programmes-maths/` et `erreurs-frequentes-maths.md` : dans les trois skills qui les contiennent (création, différenciation, vérification) ;
- `scripts/` : dans la création et la différenciation.

**Connecteur Learning Commons.** Il ne contient que des programmes américains. Les skills adaptés ne l'utilisent pas.

La suite est la traduction du README d'origine. Elle décrit le projet américain.

---

# Agent Skills pour les enseignants du primaire et du secondaire (K-12)
Code source et cadre d'évaluation des agent skills fournis avec [Claude for Teachers](https://claude.com/solutions/teachers).

Le dépôt contient quatre skills :
- `k12-lesson-plan-creation` : crée des plans de séance prêts à l'emploi, conformes aux programmes et, si l'enseignant le souhaite, alignés sur sa propre progression
- `k12-lesson-differentiation` : adapte une séance existante en plusieurs versions (en dessous du niveau attendu, au niveau attendu, au-dessus) et à des besoins particuliers d'élèves, en gardant le même contenu essentiel d'une version à l'autre
- `k12-lesson-prep` : aide l'enseignant à préparer une séance qu'il a déjà ; parcourt avec lui la tâche principale des élèves et lui laisse une courte note de préparation, qui lui est réservée
- `k12-check-for-understanding` : crée une évaluation formative de 1 à 3 questions sur un attendu de mathématiques, avec des distracteurs tirés d'erreurs fréquentes documentées et un guide pour l'enseignant qui associe à chaque réponse une suite à donner

Lorsque cela est indiqué, les ressources de ce dépôt ont été élaborées conjointement par Anthropic et Learning Commons. Leur collaboration vise à aider Claude à créer des supports de classe fondés sur les programmes scolaires et conformes aux bonnes pratiques issues de la recherche sur les apprentissages.

Les skills sont conçus pour tirer parti du [connecteur Claude](https://claude.com/connectors/learning-commons-knowledge-graph) Knowledge Graph de Learning Commons, fourni à tous les enseignants qui utilisent Claude for Teachers. Ce connecteur donne à Claude accès aux programmes scolaires des 50 États américains et aux progressions qui les détaillent ; adaptez les skills si votre environnement n'a pas accès à ces outils.

## Démarrage rapide
Il y a deux façons d'utiliser ces skills :

**Dans Claude for Teachers :**
Si vous avez un compte Claude for Teachers, vous n'avez rien à installer. Ces skills sont déjà installés pour vous.

**Ailleurs :**
Chargez le plugin ou les skills manuellement. Par exemple, dans Claude Code :

```
git clone https://github.com/anthropics/k12-teacher-skills
claude plugin marketplace add ./k12-teacher-skills
claude plugin install k12-education@k12-teacher-skills
```

## Organisation du dépôt

- `plugin/` : contenu principal des skills, regroupé dans un plugin ; comprend aussi des serveurs MCP tiers destinés aux enseignants, que chacun peut activer
- `evals/` : notre cadre d'évaluation et la façon de l'adapter à votre cas d'usage
