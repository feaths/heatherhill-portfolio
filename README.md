# Heather Hill — Portfolio (static site, NOT the live site)

Plain HTML5/CSS3/vanilla-JS build of Heather Hill's portfolio. No build step, no framework, no package.json, no dependencies.

## ⚠️ Read this first: this repo is not heatherhill.co

**heatherhill.co is confirmed live and canonical on WordPress.com.** That is the real, current site — full stop, not an open question.

This repo is a separate, earlier static build of the same portfolio concept. It:
- Deploys only to **`https://heatherhill-portfolio.vercel.app`** via a connected Vercel project. The custom domain `heatherhill.co` is not attached to it and should not be pointed here.
- Was built and iterated on (via Claude Code) before the WordPress site existed or before it became canonical. It shares project names (Hello Brain, At Your Ledger, AI Guides + Function Maps, Capaci) with the WordPress site but the two codebases are independent — edits here do **not** affect heatherhill.co, and vice versa.
- Has no action required by default. Nothing here is broken; it's just not the thing that's live. Don't delete the GitHub repo or Vercel project without Heather's explicit say-so — treat it as a dormant reference/prototype unless told otherwise (e.g. "archive this" or "take the Vercel deployment down").

If you're picking this up and were told to work on "Heather's portfolio," **confirm which codebase you're meant to be in** — this repo, or the WordPress site (managed through a WordPress MCP/connector, not git). They are not interchangeable.

Everything below describes *this* static repo and its own (non-production) deployment only.

## Current state

Everything is real content — there are no more template/placeholder sections. All four project case studies have actual copy, real screenshots, and (where applicable) live links (e.g. Hello Brain is live at gethellobrain.com, mentioned on its project page). The homepage About section uses a real photo (`img/about-me.png`).

Git status as of the last session: **fully merged, no divergent branches, no open PRs.** `main` is the only branch, working tree is clean, and local/origin are in sync at the latest commit. Confirm with:

```bash
git status
git log --oneline -1
git branch -a
```

## Tech stack

- Static HTML5 / CSS3 / vanilla JS. No framework, no bundler, no `npm install` needed to run it.
- Fonts: **DM Serif Display** (headings) + **DM Sans** (body), loaded via `@import` at the top of `css/styles.css` from Google Fonts. (The HTML `<head>` files used to also link Playfair Display + Inter from an earlier design pass — those were dead/unused leftovers and have been removed. If you see Playfair or Inter referenced anywhere, that's stale and should be deleted; the CSS is the source of truth for fonts.)
- Color palette: CSS custom properties at the top of `css/styles.css` — `--cream`, `--paper`, `--espresso` (near-black warm brown, used for text/headlines), `--rust`, `--gold`, `--pink`, `--green`, `--sage`, `--lavender`, `--wine`, `--white`. Change a value there to re-theme the whole site.
- Visual style: warm neo-brutalist-ish — hard drop-shadow buttons (`box-shadow: Npx Npx 0 var(--espresso)`), a circular "HH" logo badge, a full-bleed alternating-color project list (not a card grid — each project is a full-width colored strip with an image on one side), organic/blob shapes in the About photo and hero.

## File structure

```
/
  index.html              Homepage: hero, stripe band, throughline, "what I actually do", selected work, about
  /css/styles.css          All styling — design tokens (colors/fonts) at the top, then components, then responsive overrides at the bottom
  /js/main.js               Mobile nav toggle + smooth-scroll for in-page anchor links
  /projects/                One page per case study, same template:
    hello-brain.html          Hero → The Challenge (dark) → What I Did (light) → Outcome (accent) → back-to-work nav
    at-your-ledger.html
    ai-guides.html
    capaci.html
  /img/
    about-me.png             Real photo, used in the homepage About section
    hello-brain/hello-brain-mockup.png
    at-your-ledger/at-your-ledger-mockup.png
    ai-guides/ai-guides-mockup.png
    capaci/capaci-mockup.png
  vercel.json              Vercel config: clean URLs (no .html in links), security headers, long-cache headers for css/js/img
  .vercel/project.json     Links this directory to the Vercel project (see Deployment below) — do not delete
  .gitignore
```

No `/img/*/.gitkeep` files remain — every project folder now has its real mockup image, so they're no longer needed as placeholders (they may still be present and are harmless if so).

## Deployment

- **GitHub repo:** [feaths/heatherhill-portfolio](https://github.com/feaths/heatherhill-portfolio), branch `main`, public.
- **Vercel project:** `heatherhill-portfolio` under team `hillheatherm-8171s-projects` (project ID `prj_SROVic4tCStf4MJPkmR0c948ufPB`). The GitHub repo is connected to Vercel via its Git integration, so **every push to `main` auto-deploys to production** — no manual `vercel --prod` needed in normal use.
- **Live URL:** https://heatherhill-portfolio.vercel.app
- No environment variables are required (it's a static site). A `.env.local` may exist locally from `vercel link` (holds a `VERCEL_OIDC_TOKEN`) — it's gitignored and not needed for anything in this codebase.
- To deploy manually if the Git integration is ever disconnected:
  ```bash
  npm i -g vercel      # if not already installed
  vercel link          # re-link if .vercel/project.json is missing or stale
  vercel --prod
  ```

## Local preview

No build step. Either open `index.html` directly in a browser, or serve it so relative links behave exactly like production:

```bash
npx serve .
```

## Updating content

- **Homepage copy** (hero, throughline, "what I actually do", about): all in `index.html`, plain text in context — no CMS, just edit the HTML.
- **Project case studies**: each file in `/projects/` has three real copy sections (`The Challenge`, `What I Did`, `Outcome`) as plain `<p>` tags inside `.section-body` — edit directly, no special markup or placeholder classes to strip anymore.
- **Images**: each project's hero image and homepage card thumbnail both point at the same file in `/img/<project>/`. Swap the file (keep the same filename, or update both `<img src>` references — one in `index.html`'s `.project-card-media`, one in the project page's `.hero-image`).
- **LinkedIn URL**: `https://www.linkedin.com/in/hmhill/` — appears in the header nav, hero, throughline, and footer of every page. If it ever changes, it's a simple find-and-replace across all 5 HTML files.
- **Colors/fonts**: everything is driven by the `:root` custom properties and the `@import` at the top of `css/styles.css`. Change there, not per-element.

## Known issues / things worth a look

- The responsive breakpoints in `css/styles.css` are dense (lots of per-component overrides at `860px` and `560px`, including some duplicated rules near the bottom of the file from iterative mockup fixes — e.g. `.about-figure` and `.project-hero .hero-image` are each defined more than once). It works, but a future pass could consolidate it.
- No automated tests, no linting, no CI — purely static files, verified by hand in-browser.
- See the warning at the top of this file: this is not heatherhill.co. Don't attach the domain here or treat this as the production site without explicit instruction.
