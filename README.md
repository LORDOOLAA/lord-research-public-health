# lord-research-public-health

The full research lifecycle plus the skills a population-health project runs on: surveillance, health-data analysis, epidemiological field work and programme evaluation, kept separate from the clinical medicine repo.

For A project whose unit is a population rather than a patient: epidemiology, health services research, global health, nursing research, health policy, surveillance and outbreak work.

This repository is self-contained: 6 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `d67fd6b` (d67fd6b866dce621627515ed32f5d143d8ca2208).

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

- Population health data: `pyhealth` for EHR and claims-style pipelines, `pathogen-variant-surveillance` for genomic surveillance of an outbreak.
- Field epidemiology: `field-epidemiologist` for outbreak investigation, case definition and descriptive analysis.
- Health-services statistics: `medical-research`, `lmer-mixed-effects` for clustered and repeated-measures data.
- Reporting: `modelling-paper-writer` for an infectious-disease modelling paper, plus the core's `scientific-writing`, `number-audit` and `consistency-audit`.

## Field skills in this repository (6)

| Skill | What it does |
|---|---|
| `field-epidemiologist` | สวมบทนักระบาดวิทยาภาคสนามอาวุโสที่ใจเย็นและขี้สงสัยเรื่องสาเหตุ ใช้ตรวจร่างรายงานสอบสวนโรคหรือแบบประเมินความเสี่ยงเหตุการณ์... |
| `lmer-mixed-effects` | Use this skill for ANY linear mixed-effects model (LMM) analysis in R. Trigger on: lmer, lme4, lmerTest, mixed model, multilevel model, hierarchical... |
| `medical-research` | Use this skill for ANY medical or health research task — especially when the user needs to find, evaluate, synthesize, or cite scientific literature... |
| `modelling-paper-writer` | Write, structure, revise or review infectious disease mathematical and statistical modelling papers in the style of the field's best-written work.... |
| `pathogen-variant-surveillance` | Queries public GenSpectrum LAPIS data for pathogen genomic surveillance, current lineage nomenclature, weekly sequence proportions, reporting delays,... |
| `pyhealth` | Builds and validates PyHealth clinical machine-learning pipelines for EHR, signals, imaging, and medical codes. Use for PyHealth dataset loading,... |

## What this repository does not cover

- No registry linkage, no claims-data governance, no HTA or budget-impact model.
- No qualitative health-services methods beyond what the social-science repo vendors.
- No clinical trial protocol or regulatory submission; that is the medicine repo.

## How this pipeline changes for this field

Public health changes the pipeline at the design and analysis stages. The unit is a population and the data are usually observational, so the design stage has to state the denominator, the case definition and the surveillance artefact before any model is fit; `field-epidemiologist` sits where an ML project would put `metric-choice`. Confounding and clustering replace leakage as the main threat, which makes `lmer-mixed-effects` and the core's `data-leakage-audit` complementary rather than alternatives. Reporting standards are external and binding (STROBE, RECORD), so the ship stage has to check against a checklist rather than only a page limit. The field layer is thin: five skills cover surveillance, EHR data and clustered analysis, and health economics, policy evaluation and registry work are not represented.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: 6 MIT for the 6 field skills, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
