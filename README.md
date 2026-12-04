# Presentation template

Quarto revealjs template. Requires [Quarto](https://quarto.org) (+ [decktape](https://github.com/astefanutti/decktape) for PDF).

## New talk

```bash
git clone ~/Documents/EPFL/presentations/_template 270115_new_talk
cd 270115_new_talk
git remote rename origin template
git remote set-url --push template no-push   # never push to the template by accident
```

## Work

```bash
quarto preview presentation.qmd                                  # live preview
quarto render presentation.qmd                                   # → presentation-slides.html
decktape reveal presentation-slides.html presentation-slides.pdf # → PDF
```

Commit as you go:

```bash
git add -A && git commit -m "feat: add results slides"
```

Tag the version you present:

```bash
git tag presented-2026-12-07
```

Optional backup: `git remote add origin <url> && git push -u origin main --tags`.

## Talk-specific vs shared changes

- Shared (template) files: `custom.scss`, `tracker.html`, `filters/`, `_extensions/`.
- Talk-only styling → `talk.scss`, listed after `custom.scss` under `theme:`.
- Improvements for all future talks → make them in the template repo.
- Experiments / alternative cuts → `git switch -c short-version`.

## Pull template updates into a talk

```bash
git fetch template
git checkout template/main -- custom.scss tracker.html filters/ _extensions/
git commit -m "style: sync with template"
```

Don't update talks you've already presented; they keep the styling they had.

## Later: format extension

Move the shared files into `_extensions/lab/` with an `_extension.yml` that contributes a `revealjs` format.
Talks then use `format: lab-revealjs` and update with `quarto update <source>`.