# Ethan's Blog

Hugo + PaperMod powered personal blog, published with GitHub Pages.

## Local Development

```bash
hugo server -D
```

## Build

```bash
hugo --gc --minify
```

## Deploy

Push to the `main` branch of `ethanlee2000.github.io`. GitHub Actions builds the site and deploys `public/` to GitHub Pages.
