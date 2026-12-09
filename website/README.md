# Website

The Ionic Portals docs, built with [Docusaurus 3](https://docusaurus.io/).

## Installation

```shell
npm ci
```

## Local development

```shell
npm start
```

This starts a local development server and opens a browser window. Most changes are reflected live without restarting the server.

## Build

```shell
npm run build
```

This generates the static site into the `build` directory.

## Deployment

Deployment is handled by GitHub Actions. Pull requests that change `website/` get a preview deployment, and those changes deploy to production at https://ionic.io/docs/portals when merged to `main`.
