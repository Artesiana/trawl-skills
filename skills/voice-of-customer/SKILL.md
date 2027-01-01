---
name: voice-of-customer
description: 'Use when the person wants to know what people think, complain about or wish for: "what do people say about X", "why do users leave X", "is there demand for X", "reactions to our launch", "what do customers hate about coworking spaces in Berlin". Themes with counts, quotes and links from Reddit, X and Google Maps, with the trawl MCP server.'
---

# Voice of customer

Turn what people wrote into themes the person can act on. The call rules are in the `trawl` skill.

## Calls

Pick the one start that fits. Name its total before the first call, and wait for a yes if it is over 200 credits. Make one call and read its answer; make the next only if the credits left, in the first line of that answer, cover it. Stop when the themes repeat.

- **A product, problem or topic (177 credits in all):** `search_posts {"platform": "reddit", "query": "<topic>", "since": "1y", "text_chars": 1000, "limit": 10}` (74 credits). Then the replies of the one thread that says most: `read_post {"urls": ["<Reddit thread URL>"], "comments": 20}` (103 credits).
- **People who write in another language than English (26 credits in all):** `search_posts {"platform": "x", "query": "<topic> lang:<code>", "since": "4w", "text_chars": 1000, "limit": 25}` (26 credits), the topic in their words, the code such as de, ja or pt (pt is Brazil and Portugal together; say so). This is the start when the person writes to you in that language and names no other market. Say in which language you searched, and offer English Reddit with its price instead of adding it.
- **A launch or fresh news (203 credits in all):** `search_posts {"platform": "x", "query": "<product>", "sort": "new", "since": "7d", "limit": 25}` (26 credits), then Reddit as above with `since: "7d"`. On a repeat, take the time since the last check and leave out what you reported.
- **A kind of place, or one business (105 credits in all):** `search_places {"query": "<kind of place>", "location": "<city>", "limit": 5}` (15 credits). The results are candidates: a search for "Apple Store" also returned an ad for an electronics chain. Keep the places whose name and category fit, then for the best three `read_reviews {"url": "<place URL>", "sort": "lowest", "limit": 30}` (30 credits).

Search again only if most results are about something else, with the product plus its category.

## The answer

- Three to five themes, most common first. Each: one sentence, how many of the posts, comments or reviews you read say it, and one short quote as written, with its link.
- What people praise, and what they ask for that they do not get, one line each.
- What this means for the person's product or plan: one to three concrete steps.
- The sample: how many you read, where, from when. It shows what these people say, not how common it is. Attribute claims about a business to its reviewers and leave out their names.
- Credits used and left.
