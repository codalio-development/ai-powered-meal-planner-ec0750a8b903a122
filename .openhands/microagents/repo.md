# Repository overview

This repo contains a Vite + React UI prototype for an **AI-powered meal planner**. It’s a front-end only app (no backend in this repo) built with React Router for navigation, Tailwind CSS for styling, and HeroUI / Heroicons + Framer Motion for UI components and animations.

## Structure

- `index.html`, `index.jsx` – Vite entry + React mount
- `App.jsx` – route table (React Router)
- `pages/` – top-level screens (meal plan flows, explore/search, preferences, profile, etc.)
- `components/` – shared UI building blocks (`Layout`, nav/tab bar, cards, spinners, etc.)
- `styles.css`, `tailwind.config.js`, `postcss.config.jsx` – styling pipeline
- `.github/workflows/publish.yml` – CI workflow (publishing/deploy)

## Common commands

```bash
npm install
npm run dev        # start dev server
npm run build      # production build
npm run preview    # serve the production build locally
```

## Notes for new developers

- Routing is defined in `App.jsx`; start there when adding a new screen.
- This project doesn’t currently include a test runner or `npm test` script.
- If you deploy under a sub-path, set `VITE_BASE` to control Vite’s `base` (see `vite.config.js`).
