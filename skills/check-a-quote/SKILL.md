---
name: check-a-quote
description: Checks who really said a quotation and finds its real wording, book and page. Use when someone asks if a Christian writer really said something, who said it, where a quotation comes from, or what the exact words are.
---

# Check a quotation in the Christian Open Library

1. Call `check_quote` with the quoted words only. Put the person it is credited to in `author`. If the quotation is longer than 150 words, use its most distinctive part.
2. Report the verdict the tool gives:
   - **Scripture, or close to it:** give the Bible verse.
   - **Found word for word:** give the author, title, year and page.
   - **Found, but worded differently:** give the library's wording and say which words changed.
   - **Found, but not by the person credited:** say who used the words first in the library, and in which book.
   - **Not found:** go to step 3.
   - **No answer:** time ran out, so call it again.
3. When it is not found, search once with `search_library`, with `author` set and the idea in a few plain words. A translated writer may say the same thing in other words. A match like that is on the same subject. It does not prove who said the words.
4. If you found the words and `show_page` is available, call it once before you write the answer.

## The answer

Start with the verdict in one sentence. Then give the real words, their source and the link that came with them.

"Not found" means the library can't confirm the quotation. It does not mean the quotation is false, so say both. If you know from elsewhere where a quotation comes from, say that this part is not from the library.

If the library's tools are missing, ask the person to connect Christian Open Library on this plugin's Connectors tab, or with `/mcp` in Claude Code. It asks them to sign in.
