# Udacity | Frontend Web Development Projects

A collection of web development course exercises and starter-based implementations covering HTML/CSS, DOM interaction, asynchronous APIs and frontend build tooling.

## Projects

| Project | Focus | Entry point |
| --- | --- | --- |
| [Personal Blog](1-Project%20Personal%20Blog%20Website/) | Static blog layouts | `index.html` / `blog-home.html` |
| [Landing Page](2-Landing%20Page/) | DOM interaction and landing-page layout | `index.html` |
| [Weather Journal](3-Weather%20Journal%20App/) | Express, browser requests and a weather API | `server.js` |
| [News Article NLP](4-Evaluate%20a%20News%20Article%20with%20Natural%20Language%20Processing/) | Webpack, Express and external text analysis | `src/server/index.js` |

Each project has its own README. There is no root package installation or root application command.

## Quick start

For the static projects, serve this repository root:

```bash
python -m http.server 8000
```

For Weather Journal, work inside `3-Weather Journal App/`, then run `npm install` and `npm start`. Its server uses port 8000, so stop the static server first or use a different port for the static preview.

The NLP project has its own dependency and environment prerequisites. Read its README before using its legacy Webpack/node-sass toolchain.

## Learning areas

- Semantic HTML, CSS layouts and responsive styling.
- DOM events, navigation and active-section behavior.
- Browser/server requests and external API integration.
- Frontend bundling and environment-specific configuration.

## Credits & scope

These are educational course projects. Existing starter/course assets and package author metadata, including Manpreet Singh references, remain in their original files. Retain that attribution when reusing the work. Upstream demo links are not presented as deployments owned by this repository.

The graduation certificate image is retained as an existing course artifact. External API access and modern-toolchain compatibility need to be established for the intended runtime; no passing test or deployed service is implied by this index.
