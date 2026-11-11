# aryankasraee.ir

Personal portfolio site, built with [Astro](https://astro.build) and Tailwind CSS,
deployed to GitHub Pages on every push to `main`, served on the custom domain
`aryankasraee.ir`.

Persian step-by-step guide: [README.fa.md](README.fa.md)

## Run it locally

Needs Node.js 22.

```bash
npm ci          # install exact versions from package-lock.json
npm run dev     # http://localhost:4321, reloads on save
npm run build   # static site into dist/
npm run preview # serve dist/ to check the production build
```

## Edit the content

Almost everything on the page comes from one file: [`src/config.ts`](src/config.ts)
(name, tagline, about, skills, experience, projects, social links). The
components in `src/components/` only lay it out.

## Deploy

`.github/workflows/pages.yml` builds the site and publishes `dist/` to GitHub
Pages when `main` changes. The `CNAME` file holds the custom domain; DNS for
`aryankasraee.ir` must point at GitHub Pages.

## Layout

```
src/config.ts        all content
src/components/      Header, Hero, About, Experience, Projects, Skills, Footer
src/pages/index.astro the single page
src/styles/global.css Tailwind entry
public/              favicon and other static files
```
