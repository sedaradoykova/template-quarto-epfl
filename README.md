# Presentation template

Render to HTML:

```bash
quarto render presentation.qmd
```

Export to PDF (from the rendered HTML):

```bash
decktape reveal presentation-slides.html presentation-slides.pdf
```



## Keeping talks in sync with the template

Shared files (the "template"): `custom.scss`, `tracker.html`, `filters/`, `_extensions/`.
`presentation.qmd` is per-talk content — never sync it automatically.

Rules of thumb:

- put styling/behaviour changes in the shared files, not in `presentation.qmd`
- talk-specific tweaks go in the slide itself or a separate `talk.scss` (listed after `custom.scss` under `theme:`), so syncing never overwrites them

### Template → talk (pull updates into an existing talk)

Repos created with "Use this template" have no shared history, so copy the shared files:

```bash
# once per talk repo
git remote add template https://github.com/paoli-lab/<template-repo>.git

# whenever you want the latest styling
git fetch template
git checkout template/main -- custom.scss tracker.html filters/ _extensions/
git diff --staged      # review
git commit -m "style: sync with template"
```

YAML header changes: copy by hand.

### Talk → template (upstream an improvement made in a talk)

```bash
# in the template repo
git remote add talk https://github.com/paoli-lab/<talk-repo>.git   # once
git fetch talk
git checkout talk/main -- custom.scss          # only the files you improved
git diff --staged
git commit -m "style: <what changed>"
git push
```

### Cleaner option (higher effort): custom Quarto format extension

Package the shared files as a format extension, so talks update with one command
instead of copying files.

1. In the template repo, move shared files into `_extensions/lab/`:

   ```
   _extensions/lab/
   ├── _extension.yml
   ├── custom.scss
   ├── tracker.html
   ├── custom.lua
   └── epfl-logo-new.svg
   ```

2. `_extensions/lab/_extension.yml`:

   ```yaml
   title: Lab revealjs
   author: Laboratory of Microbiome Immunity and Ecology
   version: 1.0.0
   quarto-required: ">=1.4.0"
   contributes:
     formats:
       revealjs:
         theme: [default, custom.scss]
         include-after-body: tracker.html
         filters: [custom.lua]
         logo: epfl-logo-new.svg
         slide-number: true
         show-slide-number: all
         preview-links: auto
         code-annotations: select
         pdf-separate-fragments: true
   ```

3. In a talk, use it with:

   ```yaml
   format: lab-revealjs
   ```

4. Install / update in any talk repo:

   ```bash
   quarto add paoli-lab/<template-repo>      # first time
   quarto update paoli-lab/<template-repo>   # pull new versions
   ```

Bump `version` in `_extension.yml` on each change. The fontawesome and pointer
extensions are still added per talk (`quarto add quarto-ext/fontawesome`, `quarto add quarto-ext/pointer`).
