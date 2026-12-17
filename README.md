# florianb-de.github.io

Personal site for [www.florianbecker.eu](https://www.florianbecker.eu): a single-page portfolio with a hero, about section, selected projects, and an imprint.

[![Build and Deploy](https://github.com/FlorianB-DE/florianb-de.github.io/actions/workflows/github-actions.yaml/badge.svg)](https://github.com/FlorianB-DE/florianb-de.github.io/actions)

Pushes to `master` run [Build and Deploy](https://github.com/FlorianB-DE/florianb-de.github.io/actions). The workflow installs and builds the Vue app in `src/`, then publishes `src/dist` to the `gh-pages` branch.

## Stack

Vue 3, TypeScript, Vite, and Tailwind CSS. Project blurbs live as Markdown under `src/src/content/projects/` and are rendered into the project slider.

## Develop

```bash
cd src
npm install
npm run dev
```

`npm run build` typechecks with `vue-tsc` and writes the production bundle to `src/dist`. `npm run preview` serves that build locally.
