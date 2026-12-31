<div align="center">

<img src="docs/hero.jpg" alt="Allmaps hero banner" width="100%" />
<img src="src/assets/image.png" alt="Allmaps globe mark" width="96" />

# AllmapsFE

**Search a goal. Get a visual roadmap.**

[![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)](#technology-stack)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#technology-stack)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](#technology-stack)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-222222?logo=github&logoColor=white)](https://bravesdevs.github.io/AllmapsFE/)

</div>

AllmapsFE is the React UI for Allmaps. Type a goal, choose a level, and the app asks [AllmapsBE](https://github.com/BravesDevs/AllmapsBE) for a roadmap. The result is drawn as a node diagram, with references listed under the canvas.

Live site: **[https://bravesdevs.github.io/AllmapsFE/](https://bravesdevs.github.io/AllmapsFE/)**

---

## Architecture

```mermaid
flowchart LR
    User[User] --> Nav[Navbar search + level]
    Nav --> App[App.tsx]
    App -->|POST /api/proc/gen| API[AllmapsBE]
    API -->|roadmap + references| App
    App --> Canvas[react-diagrams canvas]
    App --> Refs[References panel]
```

1. The navbar collects the search text and level (`Beginner` by default).
2. Pressing Enter sets `triggerSearch`.
3. The app posts `{ text, level }` to `hostUrl + generateEndpoint`.
4. If the response contains a `roadmap` array, the diagram engine builds the canvas. Each item needs `id`, `title`, `color`, and `attributes`.
5. `references` is an object of topic names to URL lists and renders below the map.

---

## Screens and pieces

| Piece | Role |
| --- | --- |
| `Navbar` | Search field and difficulty level |
| `MapCanvas` | Renders the roadmap with `@projectstorm/react-diagrams` |
| `References` | Shows source links returned with the roadmap |
| `Footer` | Page footer |
| `configs/appConfig.ts` | API host and generate path |

Original product sketches are in `assets/`.

<p align="center">
  <img src="assets/image.png" alt="Allmaps UI wireframe" width="420" />
</p>

---

## Technology stack

- React 18
- TypeScript
- Vite 5
- Axios
- `@projectstorm/react-diagrams`
- Semantic UI React and Material Tailwind
- GitHub Pages (`base: '/AllmapsFE/'`)

---

## Run locally

### Prerequisites

- Node.js 18+
- A running [AllmapsBE](https://github.com/BravesDevs/AllmapsBE) instance

### Setup

```bash
git clone https://github.com/BravesDevs/AllmapsFE.git
cd AllmapsFE
npm install
```

Edit `configs/appConfig.ts` so the UI talks to your API:

```ts
export const applicationConfig = {
  hostUrl: 'http://localhost:3000/api',
  generateEndpoint: '/proc/gen',
};
```

The checked-in default is `https://3.96.63.166:3000/api`. Local AllmapsBE serves HTTP, so use `http://localhost:3000/api` while developing. There is no Vite env override for the API host.

Start the UI:

```bash
npm run dev
```

Open the URL printed by Vite, usually [http://localhost:5173/AllmapsFE/](http://localhost:5173/AllmapsFE/).

### Production build

```bash
npm run build
npm run preview
```

### Deploy to GitHub Pages

```bash
npm run deploy
```

This builds `dist/` and publishes it with `gh-pages`. The live site is [bravesdevs.github.io/AllmapsFE](https://bravesdevs.github.io/AllmapsFE/). Vite `base` is `/AllmapsFE/`. `package.json` `homepage` still says `https://bravesdevs.github.io/allmaps/`, which is not the published path.

---

## Use the app

1. Start AllmapsBE and confirm `GET /api/proc/` returns a success message.
2. Start AllmapsFE.
3. Enter a goal such as `learn React`.
4. Choose a level.
5. Press Enter and wait for the diagram and references.

If the canvas stays empty, check the browser console and confirm `hostUrl` matches the running API.

---

## Project structure

```text
AllmapsFE/
├── configs/appConfig.ts
├── src/
│   ├── App.tsx
│   ├── components/
│   │   ├── Navbar/
│   │   ├── MapCanvas/
│   │   ├── References/
│   │   └── Footer/
│   └── helpers/functions.ts
├── assets/
├── docs/hero.jpg
└── vite.config.ts
```

## License

No license file is currently included.
