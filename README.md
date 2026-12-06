# cortex-widgets

Independent repository of sandboxed Cortex widgets consuming the packaged `@brian7989/cortex-widget-sdk` release.

## Development

    npm install
    npm run dev        # serves widgets locally on http://localhost:5174
    npm run typecheck  # TypeScript check
    npm run build      # builds every widget + dist/catalog.json

## Publishing

Merging to `main` automatically builds and deploys all widgets to GitHub Pages:

- `https://brian7989.github.io/cortex-widgets/catalog.json`
- `https://brian7989.github.io/cortex-widgets/<widget>/index.html`

## Adding a widget

1. Create a folder under `widgets/<name>/` with `package.json`, `index.html`, and `src/main.tsx`.
2. Add `"cortex": { "title": "My Widget" }` in its `package.json`.
3. Open a PR—CI typechecks and builds automatically, and merging to `main` publishes it with zero changes to `cortex`.
