# Earth: Shape, Evidence, and Claims

A Hugo site using the [Hextra](https://imfing.github.io/hextra/) theme. Its pages introduce common flat-Earth claims, summarize observations of Earth's shape, and link to NASA and NOAA references.

## Local development

Requirements: [Hugo](https://gohugo.io/installation/), Go, and Git.

```sh
hugo mod tidy
hugo server
```

Open the local URL printed by Hugo. Build the production site with:

```sh
hugo --gc --minify
```

## Content

- `content/_index.md` is the homepage.
- `content/docs/` contains the evidence guide and its sections.
- `content/about.md` describes the purpose of the site.

The site is deployed using the GitHub Pages workflow in `.github/workflows/pages.yaml`.
