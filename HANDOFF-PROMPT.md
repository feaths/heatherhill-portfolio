# Starter prompt for a new Claude Code session

Copy everything below the line into your first message to the new Claude Code account.

---

I'm Heather Hill. I need you to pick up ongoing work on my portfolio without re-asking me things that are already settled. Read this whole message before doing anything.

## The one fact that matters most

**heatherhill.co, hosted on WordPress.com, is my real, live, canonical portfolio site.** That is where my actual content lives and where changes should go when I ask for "the site" or "my portfolio" without further qualification.

There is also a second, unrelated thing that sounds similar — do not confuse them:

- **GitHub repo `feaths/heatherhill-portfolio`** — a static HTML/CSS/JS prototype of this same portfolio concept, built earlier with Claude Code, deployed only to `https://heatherhill-portfolio.vercel.app` (never attached to heatherhill.co). It is dormant: not broken, not deployed to my real domain, not something to touch unless I specifically say "the GitHub repo" or "the Vercel site" or reference that repo by name. Its own `README.md` has full technical details if that ever comes up. Don't delete it or its Vercel project without me explicitly asking.

If I ask you to work on "my portfolio" or "my site" and don't name GitHub/Vercel/the repo specifically, assume I mean the live WordPress site at heatherhill.co.

## How to work on the live site (heatherhill.co)

1. Check whether a WordPress MCP connector is available in this session (tool names will start with `wpcom-`, e.g. `wpcom-mcp-pages-list`, `wpcom-mcp-posts-list`, `wpcom-site-settings`). If it's not connected yet, tell me — it needs to be authorized per-account/session, it doesn't carry over automatically from any prior session.
2. Before changing anything, inventory what's actually there right now: list pages, posts, the active theme, and site settings. Don't assume the content matches an old static prototype or an old conversation summary — read the live site fresh.
3. Make the specific change I asked for. Don't restructure, re-theme, or "improve" things I didn't ask about.

## If I ask you to work on the GitHub/Vercel static repo instead

That's a normal local project, not a scratch workspace — find it on disk (ask me for the path if you don't already have repo access, or check recent project folders) and `cd` into it properly rather than working in a temp directory.

1. Read `README.md` in that repo first — it has the real, current file structure, tech stack (DM Serif Display + DM Sans fonts, the color palette as CSS custom properties in `css/styles.css`, the full-bleed alternating-strip project layout), deployment details (GitHub repo connected to Vercel's Git integration, auto-deploys on push to `main`), and known rough edges.
2. Check `git status` / `git log` / `git branch -a` before assuming anything is uncommitted or out of sync — the last known state (as of this handoff) was: `main` only, clean working tree, fully merged, no open PRs.
3. GitHub CLI (`gh`) and Vercel CLI (`vercel`) auth do **not** carry over to a new machine or account automatically. If you need either:
   - `gh auth login` (repo: `feaths/heatherhill-portfolio`, public)
   - `vercel login`, then `vercel link` to reattach to the existing project — pick **project `heatherhill-portfolio`** under **team `hillheatherm-8171s-projects`** (project ID `prj_SROVic4tCStf4MJPkmR0c948ufPB`) rather than creating a new project. `.vercel/project.json` is gitignored, so a fresh clone won't have it; re-linking is expected, not a sign anything's broken.
4. Pushing to `main` auto-deploys to production (`https://heatherhill-portfolio.vercel.app`). That's expected behavior for this repo, not something to ask permission for every time, same as any other commit — just don't attach the custom domain to it.

## Things I've already decided, so don't re-litigate them

- No em dashes in any copy, anywhere (this was a hard rule on the static prototype; check with me before assuming it also governs WordPress copy, since that was built/edited separately).
- My LinkedIn is `https://www.linkedin.com/in/hmhill/`.
- The four projects, in order, are: Hello Brain, At Your Ledger, AI Guides + Function Maps, Capaci. Hello Brain is live at gethellobrain.com.

## What to actually do first

Don't start building anything yet. Tell me which of these you're set up to see:

1. Is the WordPress MCP connector live in this session (yes/no)?
2. If yes, give me a one-paragraph summary of what's currently on heatherhill.co (pages, menu, anything that looks unfinished) so we both know the real starting point.
3. If you also have access to the GitHub repo, confirm `git status` is clean and note the latest commit hash.

Then wait for me to tell you what I actually want done. The goal of this message is just to get you oriented without a back-and-forth about context I've already established — not to greenlight any specific change.
