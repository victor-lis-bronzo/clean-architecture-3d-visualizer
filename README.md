# Clean Architecture 3D Visualizer

**[Open the live demo](https://victor-lis-bronzo.github.io/clean-architecture-3d-visualizer/)**

[![The four layers of Clean Architecture as concentric spheres, cut open to show the inside, with the first step of the tour below](docs/screenshot.png)](https://victor-lis-bronzo.github.io/clean-architecture-3d-visualizer/)

An interactive 3D version of the Clean Architecture circles, made to support a talk about software architecture. A guided tour of 8 steps follows one request, "create order", from the outer layer to the core and back. The camera moves to the layer under discussion, and the particles show the data crossing the boundaries.

The text of the tour is in Portuguese.

## Controls

| Key | Action |
| --- | --- |
| Right arrow or Space | Next step |
| Left arrow | Previous step |
| `F` | Full screen |
| `N` | Presenter notes |
| `R` | Reset the camera |

## How it is built

A static site with Vite, React, TypeScript, Tailwind CSS and React Three Fiber. There is no back end.

The code follows the rule it teaches. The tour content (`src/tour-data`) is the core and does not import React or any other folder of the project. The 3D scene (`src/scene`) and the interface (`src/ui`) do not import each other. ESLint fails if a file breaks these rules.

## Development

```bash
npm ci          # install
npm run dev     # development server
npm run test    # tests
npm run lint    # code style and the dependency rule between folders
npm run build   # static site in dist/
```

## Deploy

Each push to `main` publishes the site to GitHub Pages, through [`deploy-pages.yml`](.github/workflows/deploy-pages.yml).

The site works on any static host, and `vercel.json` has the settings for Vercel. If it is not at the root of the domain, set `VITE_BASE` to its path when building:

```bash
VITE_BASE=/clean-architecture-3d-visualizer/ npm run build
```

## License

[MIT](LICENSE)
