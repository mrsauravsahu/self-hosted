# self-hosted

Self-hosted, open source software engineering stack. Research and pitch.

## Contents

| Path | What |
| --- | --- |
| `docs/research-PERSONAL-STACK.md` | Personal stack (1 to 10 people): picks, drift rules, rollout |
| `docs/presentation/personal-stack.md` | Pitch deck as Markdown slides (Marp) |
| `docs/presentation/themes/forge.css` | Deck theme |
| `docs/presentation/animated/index.html` | Animated scroll-story version of the deck (single HTML file, no build) |

## Deck

Preview: https://mrsauravsahu.in/self-hosted/ (GitHub Pages, `gh-docs` branch).

Tool: [Marp CLI](https://github.com/marp-team/marp-cli). MIT. Plain Markdown, one file.

Why Marp:

- Slides are plain md. Diff and review in PRs.
- One command each for web page and PDF.
- Official Docker image. No install needed.

Setup once:

```sh
npm install
```

Commands:

```sh
npm run deck:html        # web page: dist/deck/index.html
npm run deck:pdf         # PDF: dist/deck/personal-stack.pdf
npm run deck:serve       # live preview at http://localhost:8080
npm run deck:web         # animated scroll page: docs/presentation/animated/index.html
npm run deck:pdf:docker  # PDF via Docker, no local browser needed
```

Notes:

- `deck:pdf` needs Chrome, Edge or Firefox installed. Set `CHROME_PATH` if it is not found.
- `deck:pdf:docker` uses the `marpteam/marp-cli` image, which bundles Chromium.
- Config lives in `.marprc.yml` (theme set, HTML on).
