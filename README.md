# PixelWave Agency

Creative agency website built with React + Vite, featuring smooth page transitions, 3D visuals powered by `react-three/fiber` and `@react-three/drei`, and a clean, responsive UI.

## Tech Stack
- React (Vite)
- React Router
- Framer Motion
- three.js via `@react-three/fiber` and `@react-three/drei`
- ESLint (configured)

## Getting Started

### Prerequisites
- Node.js 18+ and npm

### Install & Run
```bash
npm install
npm run dev
```
The dev server will print a local URL to open in your browser.

### Build & Preview
```bash
npm run build
npm run preview
```

## Project Structure
- `src/components/` — UI components like `Navbar`, `Footer`, `Hero3D`
- `src/pages/` — routed pages: `Home`, `Projects`, `Services`, `Contact`
- `public/models/` — 3D assets loaded by the 3D components
- `src/styles/` — global styles

## Linting
```bash
npm run lint
```

## Deployment
Any static hosting compatible with Vite build output works (e.g., Netlify, Vercel, GitHub Pages). Build artifacts are in `dist/` after `npm run build`.

## License
Proprietary. Do not redistribute without permission.
