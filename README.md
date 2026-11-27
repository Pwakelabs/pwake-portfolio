# Pwake Portfolio

A personal portfolio website featuring Pwake's projects, background, interests, and links.

## Technologies

- React
- TypeScript
- Vite
- Tailwind CSS

## Website sections

- **Home** — An animated introduction and entry point to the portfolio.
- **Projects & Applications** — A gallery of projects and applications.
- **Education & Skills** — Education and areas of learning.
- **About Me** — Background, interests, and a personal introduction.
- **Links & Socials** — Links to social profiles and other platforms.

The site also includes responsive layouts, page transitions, and motion preferences that respect reduced-motion settings.

## Content without JavaScript

The site is a client-rendered React app. `index.html` includes a `<noscript>`
fallback with the home introduction and summaries of the portfolio sections, so
visitors and crawlers that do not run JavaScript can still read the key content
and follow the section links. Pricing and blog pages are not currently part of
the site.

To inspect the HTML returned by the production build, start the preview server
after building:

```sh
npm run build
npm run preview
```

Then, in another terminal, fetch and search its raw response:

```sh
curl -sS http://localhost:4173/ | grep -E "Building Beyond Limits|Projects &amp; Applications|Education &amp; Skills"
```

On Windows PowerShell, use `curl.exe` and `Select-String`:

```powershell
curl.exe -sS http://localhost:4173/ | Select-String -Pattern "Building Beyond Limits|Projects &amp; Applications|Education &amp; Skills"
```

The matching copy should appear directly in the response inside `<noscript>`,
without executing the page's JavaScript.

## Local development

Requires Node.js 20.19+ or 22.12+.

1. Install dependencies:

   ```sh
   npm ci
   ```

2. Start the development server:

   ```sh
   npm run dev
   ```

3. Open the local URL printed by Vite.

## Production build

Build the website and type-check the project:

```sh
npm run build
```

The production files are written to `dist/`. To serve that build locally:

```sh
npm run preview
```

## Netlify deployment

The repository includes a `netlify.toml` that pins Node.js 22.12.0, runs
`npm run build`, and publishes `dist/`. The `public/_redirects` rule provides
the SPA fallback needed for direct visits to portfolio routes.
