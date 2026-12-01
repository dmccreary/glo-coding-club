# TODO — pre-existing content gaps (not introduced by the Zensical migration)

This file is excluded from the built site via `exclude_docs:` in
`mkdocs.yml`. It documents gaps found while migrating this repo to build
with Zensical (see AGENTS.md) — none of these are regressions caused by
that migration; they were already true of the live site beforehand.

## Nav entries with no page behind them yet

`mkdocs.yml`'s `nav:` references three pages that don't exist on disk yet,
each a scaffold left over from an earlier stage of the
intelligent-textbook content pipeline (see AGENTS.md's "Content pipeline"
section):

- `course-description.md` — the seed file for the whole pipeline
  (`course-description-analyzer` step) was never created.
- `chapters/index.md` — no chapters have been generated yet
  (`book-chapter-generator` / `chapter-content-generator` steps).
- `learning-graph/index.md` — the learning graph has not been generated yet
  (`learning-graph-generator` step).

These three nav entries currently link to pages that 404 on the live site.
`mkdocs build --strict` correctly flags all three as warnings (and aborts
in strict mode); `zensical build -s` does not flag this class of gap at
all, so `mkdocs build --strict` remains the authoritative check for this
repo. Fixing this means running the content pipeline (writing a real
course description, then the learning graph, then the chapters) — out of
scope for a build-tooling migration, so left undone rather than
fabricated.

## Missing cover image

`docs/index.md` has `image: img/cover.png` frontmatter (used for the
`og:image` / `twitter:image` social-preview tags, now rendered by
`overrides/main.html` on both builders), but `docs/img/cover.png` does not
exist anywhere in the repo. The social-preview tag therefore points at a
URL that will 404 once deployed. Needs a real cover image added at that
path; not fabricated here.
