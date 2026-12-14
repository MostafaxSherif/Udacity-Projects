# News Article Analysis | NLP Course Project

An educational web application that submits text/article input to an Express backend for external sentiment analysis and renders the result in a bundled frontend.

## Current integration

The server source uses **MeaningCloud** through `MEANINGCLOUD_API_KEY`. Earlier documentation described Aylien, but that is not the provider used by the current server implementation.

## Setup prerequisites

- Node.js/npm compatible with this legacy Webpack 4 and node-sass 4 project.
- An untracked local environment supplying `MEANINGCLOUD_API_KEY`.
- Compatible dependencies for the source, including the CommonJS `node-fetch` import used by the server but missing from the current package manifest.

The manifest contains legacy native/build dependencies and no verified modern-runtime setup. Resolve those prerequisites before running the existing commands:

```bash
npm install
npm run build-prod
npm start
```

The current Express server listens on **port 8080** and serves `dist/`. Its analysis route is `POST /testing`; `GET /test` is also defined.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm run build-prod` | Bundle the frontend using `webpack.prod.js` |
| `npm run build-dev` | Run webpack-dev-server using `webpack.dev.js` |
| `npm start` | Start the Express backend |
| `npm test` | Invoke the configured Jest runner |

The backend and dev server may compete for the same default port. Inspect the Webpack development configuration before running both together.

## Source map

- `src/server/index.js` — Express routes and provider request.
- `src/client/` — UI, styles and client entry.
- `webpack.dev.js`, `webpack.prod.js` — build configuration.
- `REQUIREMENTS.md` — original exercise requirements.

## Credits & scope

Part of the [Udacity collection](../README.md). Existing package metadata credits Manpreet Singh; retain the original course/starter notices. Provider access, dependency compatibility and runtime behavior require verification in the intended environment.
