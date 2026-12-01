## API-sleutel instellen

Zet je API Ninjas-sleutel in `.env.local` in de hoofdmap van dit project:

```env
VITE_API_NINJAS_KEY=plak_hier_je_eigen_sleutel
```

`.env.local` wordt door Git genegeerd. Herstart daarna de ontwikkelserver. Ontbreekt de sleutel, dan meldt de pagina dat ook. Deel of commit je sleutel niet. Let op: een sleutel die vanuit een browserapp wordt gebruikt, is zichtbaar voor bezoekers; gebruik voor productie een backend-proxy. Is een sleutel al openbaar gemaakt, trek die dan in en maak een nieuwe aan.

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
