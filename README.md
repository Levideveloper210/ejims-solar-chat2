# Ejims Solar Solutions Website

A one-page, mobile-first React + Vite website for Ejims Solar Solutions in Owerri, Nigeria.

## Requirements
- Node.js 18 or newer (Node.js 20 LTS recommended)
- npm

## Run locally

1. Extract this ZIP file.
2. Open the `ejims-solar-site` folder in VS Code. Make sure the folder you open contains `package.json`, `index.html`, `src/`, and `public/` directly.
3. Open the VS Code terminal in that folder.
4. Run:

```bash
npm install
npm run dev
```

5. Open the local address printed in the terminal (normally http://localhost:5173).

## Check and build

```bash
npm run typecheck
npm run build
npm run preview
```

The production site is generated in `dist/`. The build command type-checks the React/TypeScript source before creating the Vite production build.

## Push to GitHub

Create an empty repository on GitHub. In the terminal, from the project folder, run (replace the URL with your own repository URL):

```bash
git init
git add .
git commit -m "Build Ejims Solar Solutions website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Deploy on Vercel

1. Sign in to Vercel and choose **Add New → Project**.
2. Import the GitHub repository.
3. Framework preset: **Vite**.
4. Build command: `npm run build`.
5. Output directory: `dist`.
6. Deploy.

A `vercel.json` rewrite is included for reliable fallback to the single-page app. No backend or environment variables are required.

## Business details used
- Calls: `+2349071459656`
- WhatsApp quotes: `+2348147774836`
- Location: Wetheral Road, Owerri, Imo State, Nigeria
- Hero artwork: `public/hero.png` (the supplied EJIMS logo image)

The quote builder does not calculate system sizes or prices. It opens WhatsApp with the visitor's selected appliances and details.
