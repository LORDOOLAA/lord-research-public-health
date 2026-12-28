# Origin

**Sourced.** This folder is vendored verbatim from another project.

- Upstream: `drkamarul/claude-skills`
- Commit: `0e1045339d5e`
- Licence: MIT (full text in `LICENSE-UPSTREAM`)
- Path in that repo: `lmer-mixed-effects`
- Vendored: 2026-12-28
- Modifications: none

Every upstream file below this folder is byte-for-byte as upstream at that commit, apart from
`ORIGIN.md` and `LICENSE-UPSTREAM`, which were added here. Nothing in this folder is original to
this repository, and nothing in it should be edited in place: send fixes upstream, or record a patch
and say so here.

To check the copy against upstream:

```bash
git clone https://github.com/drkamarul/claude-skills /tmp/up && cd /tmp/up && git checkout 0e1045339d5e
diff -r --exclude=.git --exclude=ORIGIN.md --exclude=LICENSE-UPSTREAM /tmp/up/lmer-mixed-effects lmer-mixed-effects
```
