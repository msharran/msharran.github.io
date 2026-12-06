# msharran.github.io

Personal devlog built with Jekyll and GitHub Pages.

## Design

The dark-first layout pairs IBM Plex Serif headings with iA Writer Quattro prose,
IBM Plex Sans, and Lilex interface and code text. Fonts are served locally. The
navigation rail becomes a compact header on small screens, and the theme switch
remembers the reader’s preference. The profile includes a print layout.

## Local development

Run `make serve-detached` with Docker, then open http://localhost:4000/.
`make build` validates the Jekyll build. Run `make stop` to stop the preview.
