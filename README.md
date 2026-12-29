# lord-research-public-health

Six agent skills for a population-health project, on top of the 128-skill research pipeline: genomic surveillance, field epidemiology, clustered and repeated-measures analysis in R, health-data machine learning, and modelling-paper writing.

It is for work whose unit is a population rather than a patient: epidemiology, surveillance and outbreak work, health services research, global health, health policy. Clinical trials and regulatory submissions are deliberately not here; that is the medicine repository.

The six field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-public-health
cd lord-research-public-health
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Surveillance: `pathogen-variant-surveillance` queries public GenSpectrum LAPIS data for lineage nomenclature, weekly sequence proportions and reporting delays; `field-epidemiologist` reviews outbreak-investigation drafts, case definitions and descriptive analysis.
- Health data: `pyhealth` builds and validates PyHealth pipelines over EHR, signals and medical codes.
- Statistics: `lmer-mixed-effects` for clustered and repeated-measures data in R, `medical-research` for finding and weighing the literature behind a health claim.
- Reporting: `modelling-paper-writer` for an infectious-disease modelling paper, plus the core's `scientific-writing`, `number-audit` and `consistency-audit`.

## Field skills in this repository (6)

| Skill | What it does |
|---|---|
| `field-epidemiologist` | A senior field-epidemiology review of outbreak-investigation reports and event risk assessments, working through to measures that name an owner, a timeline and an exit criterion. The skill's own instructions are written in Thai. |
| `lmer-mixed-effects` | Linear mixed-effects model (LMM) analysis in R. |
| `medical-research` | Medical or health research task — especially when the user needs to find, evaluate, synthesize, or cite scientific literature or find relevant academic or research papers on pubmed, medline, web of science, scopus or google ... |
| `modelling-paper-writer` | Write, structure, revise or review infectious disease mathematical and statistical modelling papers in the style of the field's best-written work. |
| `pathogen-variant-surveillance` | Queries public GenSpectrum LAPIS data for pathogen genomic surveillance, current lineage nomenclature, weekly sequence proportions, reporting delays, and descriptive mutation frequencies. |
| `pyhealth` | Builds and validates PyHealth clinical machine-learning pipelines for EHR, signals, imaging, and medical codes. |

## What this repository does not cover

- No registry linkage, no claims-data governance, no health-technology assessment or budget-impact model.
- No qualitative health-services methods; the social-science repository covers interview and coding work, not this one.
- No clinical trial protocol or regulatory submission: that is the medicine repository.
- No health economics or policy evaluation.

## How this pipeline changes for this field

Public health changes the pipeline at the design and analysis stages. The unit is a population and the data are usually observational, so the design stage has to state the denominator, the case definition and the surveillance artefact before any model is fit; `field-epidemiologist` sits where a machine-learning project would put `metric-choice`. Confounding and clustering replace leakage as the main threat, which makes `lmer-mixed-effects` and the core's `data-leakage-audit` complementary rather than alternatives. Reporting standards are external and binding (STROBE, RECORD), so the ship stage has to check against a checklist rather than only a page limit.

The field layer is thin: six skills cover surveillance, EHR data, clustered analysis, field epidemiology and reporting, and health economics, policy evaluation and registry work are not represented.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for all six field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
