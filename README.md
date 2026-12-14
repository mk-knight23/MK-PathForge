![MK-PathForge — project banner](assets/banner.svg)

# MK PathForge

**Technology Career & Learning Roadmap Platform**

Explore technology career paths, track learning progress, and build personalized skill roadmaps. Free career planning tool for developers.

🔗 **Live**: [https://20-web-career-navigator.vercel.app](https://20-web-career-navigator.vercel.app)

## Features

- 🗺️ Interactive career roadmaps for 12+ tech roles
- 📊 Skill gap analysis and progress tracking
- 🔄 Career comparison tool
- 📋 Weekly learning plan generator
- 💾 Local progress persistence (localStorage)
- 🌙 Dark/light theme support
- 📱 Fully responsive design
- ♿ Accessible interface

## Tech Stack

- React 19, TypeScript, Vite 6
- Tailwind CSS 4, Framer Motion
- React Router 7

## Getting Started

```bash
npm install
npm run dev
```

## Environment Variables

Copy `.env.example` to `.env` and configure:

```
VITE_GTM_ID=          # Google Tag Manager
VITE_GA4_ID=          # Google Analytics 4
```

## Deployment

Deployed on Vercel. Push to `main` to trigger deployment.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT

---

Built with care by **Kazi Musharraf** — [Kazi Musharraf](https://mkazi.live) — [AI engineering portfolio](https://devtools.mkazi.live)


---

Built by **Kazi Musharraf** — [mkazi.live](https://mkazi.live) · [AI engineering portfolio](https://devtools.mkazi.live) · [GitHub](https://github.com/mk-knight23)

## Scripts

| Script | Runs |
|---|---|
| `production` | npm run build && npm start |
| `dev` | vite |
| `build` | tsc -b && vite build |
| `preview` | vite preview |
| `lint` | eslint . |
| `lint:fix` | eslint . --fix |
| `format` | prettier --write . |
| `format:check` | prettier --check . |
| `type-check` | tsc --noEmit |
| `test` | vitest run |
| `test:coverage` | vitest run --coverage |
| `test:ui` | vitest --ui |
