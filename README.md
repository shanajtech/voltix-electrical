# Voltix Electrical

A bilingual electrical-services website with scroll-driven storytelling, interactive 3D scenes, and video. Built with Next.js, TypeScript, Three.js, React Three Fiber, and GSAP.

[View the website](https://shanajtech.github.io/voltix-electrical/)

## What to try

Open the homepage and scroll through the chapters. Look for the 3D illustrations as the page moves from building work to roof conduits and earthing.

- Scroll-driven chapters introduce construction, wiring, fixtures, and electrical services.
- Interactive 3D scenes illustrate building work, roof conduits, and earthing.
- Bengali and English copy, light and dark themes, and reduced-motion support.
- The inquiry form prepares an editable WhatsApp message for the visitor to send.

## Run locally

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000).

## GitHub Pages

The website is published through `.github/workflows/pages.yml` whenever `main` is updated. The workflow installs dependencies, builds with `GITHUB_PAGES=true`, and deploys the static `.next-pages` directory.

`next.config.ts` supplies the `/voltix-electrical` base path only for the Pages build. Public media and credit links use `src/lib/public-url.ts`, so local development keeps root-relative paths.

Expected address: https://shanajtech.github.io/voltix-electrical/

For Windows PowerShell, a local Pages build is:

```powershell
$env:GITHUB_PAGES = 'true'
npm run build
Remove-Item Env:GITHUB_PAGES
```

The site is static. Enquiry forms prepare an editable WhatsApp message; they do not submit data to a backend or confirm a booking.
