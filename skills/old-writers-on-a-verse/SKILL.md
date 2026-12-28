---
name: old-writers-on-a-verse
description: Shows how the Church Fathers, the Reformers, the Puritans and old commentators explained a Bible verse or passage, quoted with links to the source. Use when someone asks what an old writer or tradition said about a verse, or wants old commentaries or sermons on a text they are studying, teaching or preaching.
---

# Old writers on a Bible verse, from the Christian Open Library

1. Call `find_scripture_citations` with the reference. Set `author`, `tradition` or years if the person named a writer or a period. For the Church Fathers use `year_to` 600. For the Puritans use 1560 to 1700. The years go by when a writer lived, so a Father in an 1886 translation is still found.
2. Also call `search_library` with the reference and a few words of the verse, using the same settings. The first call lists every passage that cites the verse. This one finds the passages that explain it.
3. Keep the passages where the writer explains the verse. Leave out footnote lists, indexes and places that only repeat its words. If too few are left, get more with `offset`.
4. Read the ones you will quote with `read_passage`, so you have the whole comment.
5. If `show_page` is available, call it once before you write the answer. Put the reference in `verse` and the other passages in `also`.

## The answer

Give the verse. Then take the writers in order of time. For each one say who the writer was, quote the sentence or two that carry the reading, and give the title, year, page and link. Where the writers read the verse in different ways, say what the difference is.

If the library's tools are missing, ask the person to connect Christian Open Library on this plugin's Connectors tab, or with `/mcp` in Claude Code. It asks them to sign in.
