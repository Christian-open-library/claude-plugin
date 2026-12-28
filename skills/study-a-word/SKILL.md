---
name: study-a-word
description: Explains a Greek or Hebrew word in the Bible, or an old church word, from lexicons and dictionaries. Use when someone asks what a word means in the original language, gives a Strong's number, wants a verse word by word, or asks what a theological word used to mean or when it was first used.
---

# Study a word in the Christian Open Library

**A word in a Bible verse**

1. Call `read_scripture` with the verse and translation `original`. For up to three verses it gives every word with its grammar and Strong's number.
2. Call `define_term` with that Strong's number for the full entries and where else the Bible uses the word.

**A Greek or Hebrew word without a verse:** call `define_term` with the word, its transliteration or its Strong's number.

**The Greek or Hebrew behind an English word:** call `define_term` with the English word and `source` set to `greek` or `hebrew`. Several words may come back, so say how they differ.

**An old church or English word:** call `define_term` for the old dictionaries. For its history call `trace_phrase`. It gives the earliest use in this library, which may not be the earliest ever.

If `show_page` is available, call it once before you write the answer, with the ref of the entry, verse or passage you quote.

## The answer

Say first what the word means in the verse the person asked about. A lexicon lists everything a word can mean, so choose the sense that fits the sentence and say why. Name each lexicon or dictionary with its year, because most are over a century old. Give the link that came with each entry.

If the library's tools are missing, ask the person to connect Christian Open Library on this plugin's Connectors tab, or with `/mcp` in Claude Code. It asks them to sign in.
