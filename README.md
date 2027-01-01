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

Le texte d'origine suit.

---

# Agent Skills for K-12 Teachers
Source code and evaluation framework for the agent skills that are included with [Claude for Teachers](https://claude.com/solutions/teachers). 

Included are four skills:
- `k12-lesson-plan-creation`: Builds classroom-ready, standards-aligned lesson plans, optionally aligned to a teacher's curriculum
- `k12-lesson-differentiation`: Adapts an existing lesson into tiered versions (below / at / above proficiency-level) and for specific student needs, keeping core content consistent across tiers
- `k12-lesson-prep`: A prep partner for a lesson the teacher already has; works through the key student task with them and leaves a short teacher-only prep note
- `k12-check-for-understanding`: Builds a 1–3 item formative check for a math standard, with distractors drawn from documented misconceptions and a teacher guide routing each response to a next step

Where noted, materials in this repo were co-developed between Anthropic and Learning Commons, who collaborated to help Claude create classroom materials that are grounded in academic standards and follow best practices from learning science research.

The skills are written to make effective use of the Learning Commons Knowledge Graph [Claude connector](https://claude.com/connectors/learning-commons-knowledge-graph) that is included for all teachers using Claude for Teachers. This connector provides Claude with access to academic standards across all 50 states and progressions beneath them; adapt the skills if your environment does not have access to these tools.

## Quick start
There are two options to use these skills:

**In Claude for Teachers:**
If you have a Claude for Teachers account, there is no extra install needed. These skills are already installed for you.

**In other places:**
Load the plugin or skills manually. For instance, in Claude Code:

```
git clone https://github.com/anthropics/k12-teacher-skills
claude plugin marketplace add ./k12-teacher-skills
claude plugin install k12-education@k12-teacher-skills
```

## Layout

- `plugin/` - Main skill content bundled as a plugin; also includes teacher-focused 3rd party MCP servers that are available for users to enable
- `evals/` - Contains our evaluation framework and how to adapt them for your use case
