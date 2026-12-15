# Monster Finder

Monster Finder helps game masters find monsters and NPCs across the
tabletop RPG books they own. Search one spreadsheet to see which books
contain a creature and where each stat block starts. Different editions
keep separate entries.

## Getting started

The project is in early development. The first stage builds the NPC Master
Catalog one book at a time. You review each proposed entry before adding
it to your catalog.

- [Set up the Ruby pipeline](https://github.com/dtnorris/mf-pipeline) to
  identify stat blocks in page-marked Markdown from your books.
- [Explore the catalog design](https://github.com/dtnorris/monster-finder-design)
  for the blank workbook and the rules for including entries.

You supply the source books. Your files and populated catalog stay local.

## Run from this checkout

Place `mf-pipeline` and `monster-finder-design` beside this checkout. Put
[af-source-md](https://github.com/dtnorris/af-source-md) at
`../adventure-finder-components/af-source-md`. Install the pipeline's Ruby
dependencies in `mf-pipeline` with `bundle install`.

Copy `config/nmc.example.yml` to `config/nmc.yml` once. Git ignores the
local copy. Set the paths to your private library, Markdown sources,
registry, PDF collection and storage directories. Create separate work
and catalog directories before the first run. Keep the same pair for
future runs.

From this checkout, replace the quoted title with the exact name in your
library. These checks leave the work directory and catalog unchanged.

```sh
bin/nmc status
bin/nmc identify "Book title" --dry-run
```

Omit `--dry-run` to create a proposal. Follow the review instructions
in the pipeline output. Only `accept` advances the catalog. The launcher
sets the configuration and reader paths for each command automatically.

[MIT License](LICENSE)
