# Open Source Modular Furniture

Free, open source furniture you size yourself. Pick a piece, set the dimensions and get the
parts list, a 3D preview and a PDF build guide. Everything is made from standard parts: rods,
profiles, clamps and sheets.

**[Open the site](https://open-source-furniture.github.io/open-source-modular-furniture/)**

![Profile desk configurator: settings on the left, 3D view in the middle, Your build panel on the right](docs/screenshot-profile-desk.png)

## Pieces

- **Rod shelf**: chrome rods and clamps with acrylic or wood shelves, in the style of the
  HushLume 3 tier keyboard stand
- **Profile desk**: aluminium T-slot frame, based on the open source Profile Desk Frame by
  CPlot ([@c.plot_](https://www.instagram.com/c.plot_/))
- **Coffee table**: aluminium T-slot frame with a folded steel top, designed by CPlot
- **Clamp lamp**: rod frame with a paper shade

How each one is built, and which sizes still need checking: [docs/construction.md](docs/construction.md).

## Team

Created by María Florencia Prado ([@mfprado](https://github.com/mfprado)), who started the
project and maintains it together with:

- **Palmer Purcell** ([@cplot-design](https://github.com/cplot-design)), industrial designer
  and founder of CPlot. Designed the Profile Desk Frame and the coffee table.
- **Sebastián Cala** ([@srcg54](https://github.com/srcg54)), electrical engineer and creator of
  [Ranura](https://ranura.srcg-labs.online), a T-slot furniture configurator.

## Contributing

You don't need to code. Designers are welcome: the AI agent does the programming, you make
the design decisions.

https://github.com/user-attachments/assets/7c24820d-a20d-40ba-b46a-5c2258b0ef55

1. In the Claude desktop app, open **Code**, pick **This computer** and choose a folder such
   as Documents. Other AI coding agents work too.
2. Say:

   ```text
   I want to work on this repository https://github.com/open-source-furniture/open-source-modular-furniture. Clone it and let's start working there.
   ```

The agent sets everything up, builds the change with you in small steps and opens the pull
request. Next time, open the same folder and say `let's work on this`.

- **Step by step guide**: [Google Slides](https://docs.google.com/presentation/d/1I9-3j3nR0PeYaLsFDj4lVqFOk5Pe61Ug/edit)
  or [PDF](docs/contributing-guide.pdf)
- **Only have an idea?** [Open an idea issue](https://github.com/open-source-furniture/open-source-modular-furniture/issues/new?template=idea.md).
  [How ideas work](docs/ideas.md)
- **How the site should look, and why**: [DESIGN.md](DESIGN.md)
- **How the code is organised**: [AGENTS.md](AGENTS.md)

## Run it on your computer

No build step, you only need [Node](https://nodejs.org) 18 or later:

```sh
node scripts/serve.mjs        # http://localhost:8000
node --test                   # tests
```

## Support

This project is free and open source. If it helped you build something, [buy the maintainers a coffee](https://cafecito.app/mfprado).
