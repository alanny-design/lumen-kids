<p align="center"><img src="assets/img/logo-512.webp" alt="Miau English Kids logo: an orange kitten in a cardboard box" width="200"></p>

# Miau English Kids

Calm learning for curious kids, by **Miau English**.

This repository hosts the Miau English Kids website. It includes the free **Creative Studio**, which makes printable activities right in the browser for kids, families and teachers.

**🌐 [Open the live site →](https://alanny-design.github.io/miau-english-kids/)** · [About](https://alanny-design.github.io/miau-english-kids/about.html) · [Creative Studio](https://alanny-design.github.io/miau-english-kids/creative-studio/)

## About

Miau English Kids is the children's learning project from **Miau English**. We make gentle tools that help kids ages 4–8 read, count, play with words and build confidence in English, at their own pace.

- **No ads, no tracking:** no accounts, no analytics and no forms that send data.
- **Free printables:** every activity is made in your browser, with no sign-up and no limits.
- **Ages 4–8:** the app is designed for young children, and the Studio puzzles go from Pre-K to high school.

Read more on the [About page](https://alanny-design.github.io/miau-english-kids/about.html).

## Quick links

### Site

| Page | What you'll find |
|---|---|
| 🏠 [Home](https://alanny-design.github.io/miau-english-kids/) | The big picture of Miau English Kids |
| 💛 [About](https://alanny-design.github.io/miau-english-kids/about.html) | Who we are, what's available and links to everything |
| 🎨 [Creative Studio](https://alanny-design.github.io/miau-english-kids/creative-studio/) | Free printable makers, right in the browser |
| 📚 [Library](https://alanny-design.github.io/miau-english-kids/library.html) | Stories and lessons we're building |
| ✏️ [Blog](https://alanny-design.github.io/miau-english-kids/blog/) | Ideas for calm learning at home |
| 💬 [Support](https://alanny-design.github.io/miau-english-kids/support.html) | Answers to common questions |
| 🔒 [Privacy](https://alanny-design.github.io/miau-english-kids/privacy.html) | We don't collect your data |
| 📄 [Terms](https://alanny-design.github.io/miau-english-kids/terms.html) | The simple rules for using the site |

### Printables

| Tool | Link |
|---|---|
| Color by Number | [Open](https://alanny-design.github.io/miau-english-kids/creative-studio/color-by-number.html) |
| Word Search | [Open](https://alanny-design.github.io/miau-english-kids/creative-studio/word-search.html) |
| Crossword | [Open](https://alanny-design.github.io/miau-english-kids/creative-studio/crossword.html) |
| Reading Passage | [Open](https://alanny-design.github.io/miau-english-kids/creative-studio/reading-passage.html) |
| Name Tracing | [Open](https://alanny-design.github.io/miau-english-kids/creative-studio/name-tracing.html) |
| Printables Gallery | [Open](https://alanny-design.github.io/miau-english-kids/creative-studio/gallery.html) |

### Project

| What | Link |
|---|---|
| Source code | [github.com/alanny-design/miau-english-kids](https://github.com/alanny-design/miau-english-kids) |
| Report a bug or share an idea | [Issues](https://github.com/alanny-design/miau-english-kids/issues) |
| Open a new issue | [New issue](https://github.com/alanny-design/miau-english-kids/issues/new) |

## Creative Studio tools

- [**Color by Number**](https://alanny-design.github.io/miau-english-kids/creative-studio/color-by-number.html): pixel pictures with plain numbers, addition or subtraction
- [**Word Search**](https://alanny-design.github.io/miau-english-kids/creative-studio/word-search.html): grade-based sizes, three difficulty levels, answer key
- [**Crossword**](https://alanny-design.github.io/miau-english-kids/creative-studio/crossword.html): automatic layout, numbered clues, answer key
- [**Reading Passage**](https://alanny-design.github.io/miau-english-kids/creative-studio/reading-passage.html): short nonfiction pages with discussion questions
- [**Name Tracing**](https://alanny-design.github.io/miau-english-kids/creative-studio/name-tracing.html): rows that fade from tracing to writing alone
- [**Printables Gallery**](https://alanny-design.github.io/miau-english-kids/creative-studio/gallery.html): ready-made color-by-number pages

Sheets are sized for Letter paper and can be printed or downloaded as SVG.

## Blog

- [Finding the Just-Right Challenge](https://alanny-design.github.io/miau-english-kids/blog/finding-the-just-right-challenge.html)
- [Five Gentle Ways to End Screen Time](https://alanny-design.github.io/miau-english-kids/blog/gentle-ways-to-end-screen-time.html)
- [Why Printables Still Matter](https://alanny-design.github.io/miau-english-kids/blog/why-printables-still-matter.html)

## Status

| Part | Status |
|---|---|
| Website and Creative Studio | ✅ Live |
| Miau English Library | 🚧 In development |
| Miau English Kids app | 🚧 In development: a friendly guide that listens and talks, lessons that adapt to each child, and every printable saved in one place |

## Run locally

Everything is static HTML, CSS and JavaScript: no build step and no dependencies.

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy

The site is published with **GitHub Pages** from the `main` branch (root folder). Every push to `main` goes live in about a minute at [alanny-design.github.io/miau-english-kids](https://alanny-design.github.io/miau-english-kids/).

## Structure

| Path | What it is |
|---|---|
| `index.html`, `styles.css`, `app.js` | Home page |
| `about.html` | About page with details and links to every section |
| `creative-studio/` | Studio pages, generators (`tools.js`) and word lists, passages and pictures (`data.js`) |
| `library.html`, `blog/`, `support.html`, `privacy.html`, `terms.html` | Content pages |
| `assets/js/layout.js` | Shared header, footer and icons for inner pages |
| `assets/css/pages.css` | Styles for content pages |
| `assets/img/` | Logo (`logo.webp`, `logo-512.webp`), favicon and Apple touch icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Feedback

Ideas and bug reports are welcome in [Issues](https://github.com/alanny-design/miau-english-kids/issues).
