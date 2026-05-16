# Frontend Mentor - REST Countries API with color theme switcher solution

This is a solution to the [REST Countries API with color theme switcher challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/rest-countries-api-with-color-theme-switcher-5cacc469fec04111f7b848ca).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [Project structure](#project-structure)
  - [How it works](#how-it-works)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI collaboration](#ai-collaboration)
- [Getting started](#getting-started)
  - [Install dependencies](#install-dependencies)
  - [Run development server](#run-development-server)
  - [Build for production](#build-for-production)
  - [Lint](#lint)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See all countries on the homepage
- Search for a country using an input field
- Filter countries by region
- Click on a country to see detailed information on a separate detail view
- Click through to border countries on the detail view
- Toggle the color scheme between light and dark mode

### Screenshot

Add your screenshot file and update this path:

`./screenshot.jpg`

### Links

- Solution URL: N/A
- Live Site URL: N/A

## My process

### Built with

- Vue 3 (Options API)
- Vue CLI 5
- CSS custom properties
- CSS Grid + Flexbox
- Responsive, mobile-first adjustments
- Local JSON dataset (`data.json`) for stable country data

### Project structure

```text
rest-countries-api/
├─ data.json
├─ src/
│  ├─ App.vue
│  ├─ main.js
│  └─ components/
│     ├─ AppHeader.vue
│     ├─ FilterBar.vue
│     ├─ CountryGrid.vue
│     ├─ PaginationControls.vue
│     └─ CountryDetails.vue
├─ README-template.md
└─ README.md
```

### How it works

- `App.vue` acts as the container/state layer.
- Country data is loaded from local `data.json` (not remote API calls).
- Data is normalized to support consistent rendering for:
  - names
  - codes (`cca3` compatibility)
  - flags
  - population
  - currencies/languages
- Filtering and search are done in computed properties.
- Pagination is client-side (`itemsPerPage = 20`) with page clamping and reset on filter changes.
- Clicking a country opens a standalone detail view (list/filters hidden).
- Clicking Back returns to the paginated list.
- Theme preference is stored in `localStorage`.

### What I learned

- Converting a single-file page into reusable Vue components improves maintainability.
- When dataset schemas vary, normalization logic is critical to avoid UI bugs (e.g., zero population, missing flags).
- Separate view states (list vs detail) can be handled cleanly without routing for small apps.

### Continued development

- Add `vue-router` so country detail is URL-based (`/country/:code`).
- Add screenshot assets and deployment links.
- Add automated unit tests for normalization and filtering logic.

### Useful resources

- [Vue 3 documentation](https://vuejs.org/guide/introduction.html)
- [Vue CLI configuration reference](https://cli.vuejs.org/config/)
- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/rest-countries-api-with-color-theme-switcher-5cacc469fec04111f7b848ca)

### AI collaboration

AI assistance was used to:

- Refactor to component-based structure
- Improve styling and layout alignment based on visual feedback

## Getting started

### Install dependencies

```bash
npm install
```

### Run development server

```bash
npm run serve
```

### Build for production

```bash
npm run build
```

### Lint

```bash
npm run lint
```

## Author

- Name: Rafi Zaman
- Frontend Mentor: `@rafi983`
