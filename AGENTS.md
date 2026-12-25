# AGENTS.md

A single-page [Quarto](https://quarto.org/) presentation rendered to
[RevealJS](https://revealjs.com/) slides and deployed as a static site via
GitHub Pages. The `justfile` lists the commands; `just render` must succeed
before you push. CI renders with `options(warn = 2)`, so any R warning fails
the build.

## Key conventions

- **Single-file deck.** All slides live in `index.qmd`; do not split it.
- **Design specification.** The visual design follows [DESIGN.md](DESIGN.md).
  Respect it when creating or modifying slides, components, styling, colours,
  and typography. Restyle through classes in `style.css`, not inline
  `style` attributes, and reuse the colours defined in `DESIGN.md`; do not
  invent new ones. New widgets follow the naming patterns already in
  `style.css`.
- **Existing visuals.** A restyle leaves the files in `media/` and the plots as
  they are, and adds no new artwork, unless the owner asks for it. Mermaid
  diagrams use the palette in `DESIGN.md`.
- **Image sizing.** Automatic stretching is off (`auto-stretch: false`), so
  every image sits in a `.picture` div with an explicit `height` or `width`. Check
  image visibility in both the slide view and native `?view=scroll` when
  editing them.
- **Sources.** Every factual claim has a source citation at the bottom of its
  own slide: a `::: footer` line, or numbered footnotes (`^[...]`) when several
  claims need separate sources. Never set `reference-location: document`, which
  moves footnotes to a slide at the end.
- **Spelling and punctuation.** Use British spelling in prose (colour, licence,
  catalogue, artefact) and the Oxford comma in lists of three or more. Leave
  code, identifiers, file names, URLs, quotations, and proper names (`license`
  in YAML, `color` in `style.css`) as they are.
- **Spoken notes.** The read-aloud control speaks the `.notes` content. Write
  complete, audience-facing narration; keep staging cues, private reminders,
  and delivery checklists outside these blocks.
- **Accessibility.** Images must have `fig-alt` text; raw HTML widgets use
  `role="img"` and `aria-label`.
- **Icons.** Icons are HTML spans backed by only the required SVG path data in
  `style.css`; no icon font or Quarto icon extension. When adding one, add only
  its mask data, preserve the source licence attribution, and keep an
  accessible label where the icon conveys meaning.
- **Mermaid.** Keep diagrams as Mermaid source; do not replace them with
  pre-rendered SVGs to shrink the bundle.
- **Code execution is on.** Keep `execute: eval: true`, the setup chunk, the
  executed examples, and the existing execution settings: R chunks produce the
  plots and usage statistics. Declare every package a chunk uses in
  `DESCRIPTION`; `just install` and CI install R dependencies from it.
- **Example calls.** Pass `data`, `x`, and `y` by position and name every other
  argument, on one line when it fits. The displayed code and the chunk that
  draws the plot stay identical.
- **Discoverability files.** Update `meta-tags.html` when the title,
  description, or social card changes. Keep `llms-full.txt` in sync with the
  deck's content in the same change, without asking: add, rewrite, or remove
  its claims whenever a slide's claims change. Update `llms.txt` when the
  topics change. Each `.well-known/` mirror stays identical to its root file.
- **No new top-level files** without a clear reason; the structure is flat.

## Learn from mistakes

When a check fails, a reviewer raises a finding, or you notice a mistake, fix
it without weakening a quality gate. If `AGENTS.md`, a skill, a prompt, or a
doc gave missing, ambiguous, or wrong guidance, update the general rule in the
same pull request.

## Pull requests

- Write every commit message and PR title as a Conventional Commit,
  `type(scope): description`, lowercase and imperative, with an allowed type
  (`build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`,
  `revert`, `style`, `test`). Keep the PR title and body in sync with the
  net diff.

- Open every PR ready for review with `gh pr create`, never as a draft.

- Never add agent or tool attribution to commits, PRs, or comments.

- When a PR needs visual evidence (such as slide layout or styling changes),
  use the shared `pr-screenshot` skill to post verified screenshots. Verify the
  uploaded images render in the comment.

- After opening or pushing, wait for hosted CI to finish. Inspect failed jobs,
  fix the cause, run the local checks, push, and repeat. Skipped, queued, or
  failing required checks are not success.

- If an automatic AI review (Codex, for the owner) runs on the PR, wait for
  its result instead of requesting one. Fix merited findings, reply to and
  resolve addressed threads, and continue until the review approves the
  current head with no unresolved findings; if Codex chooses not to re-review
  a small follow-up push, an earlier Codex thumbs-up with no findings still
  counts. Never write `@codex` anywhere in a PR, even in backticks: it cancels
  the automatic review. Say "a Codex review request" instead.

- If Codex reports exhausted usage, leave the PR open, do not merge, and
  report the review limit. CI work can still finish.
  Once usage refreshes, comment `@codex review` once; this is the only case
  that needs the comment.

- Once CI is green and the review gate is met, recheck the current head,
  threads, and checks immediately before squash-merging with the owner's
  authenticated `gh` credentials, and never bypass branch protections.

- Update a PR branch from `main` only to resolve conflicts or pick up a change
  the PR depends on, never just to bring it up to date.

- Report local validation, hosted CI, review, and merge state separately. If
  an external blocker stops completion, leave the PR open and say so.

## CI/CD

- `.github/workflows/build-presentation-r.yaml` calls a reusable workflow from
  `IndrajeetPatil/workflows`: pushes to `main` build and deploy to GitHub
  Pages, pull requests build without deploying. Do not inline or modify that
  workflow here.
- Pin every `IndrajeetPatil/workflows` reusable workflow call to the full commit
  SHA of a tagged release (`# vX.Y.Z`), with no `@main` or other unpinned
  exceptions.
