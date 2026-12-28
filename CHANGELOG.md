# Changelog

## v1.0.0 - 2026-12-28

First release of this repository as its own area.

- Shared lifecycle pipeline at core commit `d67fd6b` (d67fd6b866dce621627515ed32f5d143d8ca2208): the entry interview and project branch, the doer/checker pairs, and the nine-seat review panel.
- 6 field skills vendored byte-for-byte from `K-Dense-AI/scientific-agent-skills` at `e4e38c16181e`; `drkamarul/claude-skills` at `0e1045339d5e`; `jamesmbaazam/modelling-paper-writer` at `2ba6a6c2c598`; `mumiman/mumi-skills` at `40214818b1d8`, each with `ORIGIN.md` and `LICENSE-UPSTREAM`.
- `CREDITS.md` and `upstream.lock` cover every vendored skill, including the field layer.
- `skills.json`: one machine-readable entry per skill, with stage, input, hand-off and boundary.
- MIT for the pipeline and everything written here.
