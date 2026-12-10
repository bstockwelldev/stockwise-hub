# stockwise-hub

Personal homepage for Stockwise Productions / bstockwelldev — a single static page linking out to pinned tools, live apps, GitHub repos, and Vercel projects. Built to be set as a browser homepage/new-tab page, with an optional PWA install.

No build step: `index.html` is self-contained (inline CSS/JS, no external dependencies besides the Google favicon proxy). Deployed as a static site on Vercel.

Design record: [`docs/design/stockwise-hub-v2-plan.md`](docs/design/stockwise-hub-v2-plan.md) (locked SPEC — read this before making structural changes).

## Updating the data

Edit the `ITEMS` array in `index.html`. Each entry:

```js
{
  id: "kebab-case-id",       // stable — pins are stored against this
  type: "app" | "tool" | "project" | "package",
  name: "Project Name",
  desc: "One-line description.",  // omit for type "tool"; use `label` instead
  label: "Short label",           // type "tool" only, e.g. "Deployments"
  url: "https://project.vercel.app",
  repo: "https://github.com/bstockwelldev/project",  // omit for type "tool"
  private: true,           // repo is private: hides the "Code" button (visitors would hit a GitHub 404)
  domain: "project.vercel.app",   // drives the favicon (Google favicon service)
  icon: "project.png",     // optional: local file in icons/ instead; `false` = letter badge (site has no favicon)
  iconOnLight: true,       // optional: icon art is dark-on-transparent, so show it on a light tile
  lang: "TypeScript",
  tags: ["ai", "tabletop", "utility"],
  live: true,
  version: "1.1.0",        // type "package" only
  npmUrl: "https://www.npmjs.com/package/@bstockwelldev/prompt-guardrails-core",  // type "package" with an npm listing only
}
```

- `app` — flagship project: shown in both the Tools row (green accent) and the Projects grid.
- `tool` — platform dashboard (GitHub, Vercel, Supabase, ...): Tools row only (blue accent), no repo link.
- `project` — Projects grid only.
- `package` — published npm/GitHub library: Packages grid only (shows an "npm" badge when `npmUrl` is set, "unpublished" otherwise).

Renaming or removing an `id` that's currently pinned in someone's browser is harmless — pins are pruned automatically against the live `ITEMS` list on next load.

The footer "last synced" date comes from the file's last-modified date (the deploy date) — don't hand-edit it.

## Deploy discipline

The Vercel project is git-linked: a push to `master` deploys production automatically
(verified 2026-12-10 — deployments carry the merge commit SHA). Merge to `master`; no manual upload step.
