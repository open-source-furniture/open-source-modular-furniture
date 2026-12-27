# Ideas

The Ideas page is a board of pieces that are not in the configurator yet. Suggest one by
[opening an idea issue](https://github.com/open-source-furniture/open-source-modular-furniture/issues/new?template=idea.md).

Each idea keeps its issue **open**: it's where anyone who wants to help build it leaves
notes, links and pictures. The card on the board links to the issue and lists its
collaborators (everyone who opened or commented on it), loaded live from GitHub.

Ideas go on the board as proposed. Working out parts and assembly comes later, when
someone designs the piece.

## Adding an idea to the board (contributors)

Ideas are plain data in `src/ideas.js`. The `add-idea` skill in
`.agents/skills/add-idea/SKILL.md` turns an issue into a card and follows the rules for
what goes on one. To run it with an AI coding agent (Claude Code, Codex or another):

1. Clone the repo and start the agent in it. Claude Code loads the skills automatically
   (`/add-idea`); other agents find them through `AGENTS.md`.
2. Ask with the issue number:

   ```text
   add the idea from issue #12 to the board
   ```

   In Claude Code you can also type `/add-idea 12`.
3. The agent reads the issue, adds the entry to `src/ideas.js`, draws a sketch if the
   issue has a picture of the goal (for example "a square lamp like this" plus a photo) or
   a description clear enough to draw,
   runs `node --test`, takes a screenshot of the board and opens a PR that references the
   issue (`Refs #12`, never `Closes`, so the issue stays open).
4. Review the card wording against the issue, and the sketch against the picture or text, then
   merge.

Without an agent, follow the same rules by hand: copy an entry in `src/ideas.js`,
keep the proposer's words, add `issue`, and reference the issue in the PR without
closing it.
