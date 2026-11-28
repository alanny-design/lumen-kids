# Miau English Kids

Calm learning for curious kids, by **Miau English**. This repository hosts the Miau English Kids website, including the free **Creative Studio**, which makes printable activities right in the browser.

**🌐 Live site: https://alanny-design.github.io/lumen-kids/**

## Quick links

| Page | Link |
|---|---|
| Home | https://alanny-design.github.io/lumen-kids/ |
| About | https://alanny-design.github.io/lumen-kids/about.html |
| Creative Studio | https://alanny-design.github.io/lumen-kids/creative-studio/ |
| Library | https://alanny-design.github.io/lumen-kids/library.html |
| Blog | https://alanny-design.github.io/lumen-kids/blog/ |
| Support | https://alanny-design.github.io/lumen-kids/support.html |

## Creative Studio tools

- [**Color by Number**](https://alanny-design.github.io/lumen-kids/creative-studio/color-by-number.html): pixel pictures with plain numbers, addition or subtraction
- [**Word Search**](https://alanny-design.github.io/lumen-kids/creative-studio/word-search.html): grade-based sizes, three difficulty levels, answer key
- [**Crossword**](https://alanny-design.github.io/lumen-kids/creative-studio/crossword.html): automatic layout, numbered clues, answer key
- [**Reading Passage**](https://alanny-design.github.io/lumen-kids/creative-studio/reading-passage.html): short nonfiction pages with discussion questions
- [**Name Tracing**](https://alanny-design.github.io/lumen-kids/creative-studio/name-tracing.html): rows that fade from tracing to writing alone
- [**Printables Gallery**](https://alanny-design.github.io/lumen-kids/creative-studio/gallery.html): ready-made color-by-number pages

Everything is static HTML, CSS and JavaScript: no build step, no accounts, no analytics.

## Run locally

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Structure

| Path | What it is |
|---|---|
| `index.html`, `styles.css`, `app.js` | Home page |
| `creative-studio/` | Studio pages, generators (`tools.js`) and word lists, passages and pictures (`data.js`) |
| `about.html`, `library.html`, `blog/`, `support.html`, `privacy.html`, `terms.html` | Content pages |
| `assets/js/layout.js` | Shared header, footer and icons for inner pages |
| `assets/css/pages.css` | Styles for content pages |

## Feedback

Ideas and bug reports are welcome in [Issues](https://github.com/alanny-design/lumen-kids/issues).
