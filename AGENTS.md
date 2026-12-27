# Open Source Modular Furniture

Instructions for AI coding agents (Codex, Claude Code, Cursor, Gemini CLI and others).

A static site with no build step: `index.html` plus ES modules in `src/`. Serve the folder
(`node scripts/serve.mjs`, port 8000) and run the tests with `node --test`. See `README.md`.

## Setup

Run `node scripts/setup.mjs` once per checkout. It installs the `web-design-guidelines`
skill and gives Claude Code and Codex a Playwright browser for screenshots and checks.

## Design

Anything visible (a page, a panel, the 3D view, the PDF) follows [`DESIGN.md`](DESIGN.md).
It wins over general design advice, including the `frontend-design` skill.

## Skills

Step-by-step procedures live in `.agents/skills/<name>/SKILL.md`. When a request matches
one, read that file and follow it, even if your agent doesn't load skills by itself.

| Skill | Use when |
|---|---|
| [`contribute`](.agents/skills/contribute/SKILL.md) | Someone says "let's work on this", wants to contribute, add a feature, design a new piece or configurator, or make a pull request. Also when you're started here with no clear task. |
| [`add-idea`](.agents/skills/add-idea/SKILL.md) | Adding an idea to the Ideas board from a GitHub issue or a description. |
| [`frontend-design`](.agents/skills/frontend-design/SKILL.md) | Designing new UI or reshaping existing UI. From [anthropics/skills](https://github.com/anthropics/skills); `DESIGN.md` overrides it. |
| `web-design-guidelines` | Reviewing changed UI for accessibility and interface best practices. Installed by `scripts/setup.mjs` from [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills). |

Contributors are often designers who don't code: explain in plain words, run the commands
yourself, and show results with screenshots.

Just cloned this repository for someone ("clone it and let's start working there")? Work
inside the clone and follow the `contribute` skill from the start: ask what they want to
do, then start the site.

## Site layout

The home page (`#home`) is the first page on a first visit: what the project is, how it
works, a card per piece and the latest ideas. The site name in the top bar links back to it.

The top bar groups the pieces by furniture type (Shelving, Desks & tables, …), one menu per
type, with the Ideas board at the end. Each piece has its own URL hash, so
`…/open-source-modular-furniture/#desk` opens the profile desk directly.

To add a piece, add it to its group in `src/catalog.js` (or start a new group) and give it
an entry in `TABS` in `src/main.js` with the same id. Give it a `render` too: a still of its
3D view at the default settings in `assets/renders/`, shown on its home page card.

How each piece is built, and the sizes still to verify, are in
[`docs/construction.md`](docs/construction.md).

## Working here

- **Start from the latest version.** When you open the repo, pull `main` first. In Claude
  Code the SessionStart hook in `.claude/settings.json` does it (`scripts/pull-main.mjs`);
  in other agents, run `node scripts/pull-main.mjs`. It only fast-forwards; if it reports a
  problem, tell the user before changing anything.
- **New work gets its own branch**, made from the latest `main` and named
  `<username>-<title>`: the contributor's GitHub username and a short title in lower case
  with hyphens, e.g. `mfprado-sidebar-navigation`.
- **Everything reaches `main` through a pull request.**
- **Conflicts are normal.** Several people can work on the same thing; if a PR conflicts
  with `main`, merge `main` into the branch, keep both sides' intent, run the tests, and
  explain to the contributor in plain words what you combined.

## Pull requests

Follow `.github/pull_request_template.md`; the `contribute` skill explains how to fill it
in, including the test output and screenshots it asks for.
