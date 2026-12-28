# Origin

**Sourced.** This folder is vendored verbatim from another project.

- Upstream: `mumiman/mumi-skills`
- Commit: `40214818b1d8`
- Licence: MIT (full text in `LICENSE-UPSTREAM`)
- Path in that repo: `plugins/field-epidemiologist/skills/field-epidemiologist`
- Vendored: 2026-12-28
- Modifications: none

Every upstream file below this folder is byte-for-byte as upstream at that commit, apart from
`ORIGIN.md` and `LICENSE-UPSTREAM`, which were added here. Nothing in this folder is original to
this repository, and nothing in it should be edited in place: send fixes upstream, or record a patch
and say so here.

To check the copy against upstream:

```bash
git clone https://github.com/mumiman/mumi-skills /tmp/up && cd /tmp/up && git checkout 40214818b1d8
diff -r --exclude=.git --exclude=ORIGIN.md --exclude=LICENSE-UPSTREAM /tmp/up/plugins/field-epidemiologist/skills/field-epidemiologist plugins/field-epidemiologist/skills/field-epidemiologist
```
