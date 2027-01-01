---
name: reddit-research
description: 'Use when the person wants something from Reddit itself: "find Reddit threads about X", "which subreddits talk about X", "what is r/X discussing", "summarize this Reddit thread", "what do the replies say". Finds the subreddits and threads on a topic and reads them with their replies, with links, using the trawl MCP server.'
---

# Reddit research

Find where a topic is discussed on Reddit and read what stands there. The call rules are in the `trawl` skill. For opinions on a product, a launch or a place, as themes with counts, use voice-of-customer.

## Calls

Start with the one that fits, and stop when the question is answered.

- **A thread the person links:** `read_post {"urls": ["<Reddit thread URL>"], "comments": 20}` (103 credits).
- **Threads on a topic:** `search_posts {"platform": "reddit", "query": "<topic>", "since": "1y", "text_chars": 1000, "limit": 10}` (74 credits). The posts come with their text, so read replies only for the thread the answer depends on (103 credits). A second thread brings the total over 200: name it and ask first.
- **Which subreddits:** the same search. Each post names its subreddit: count them. Then check the best three in one call, `read_profile {"urls": ["reddit:r/<name>", "reddit:r/<name>", "reddit:r/<name>"]}` (6 credits), and leave out the ones that do not fit.
- **What a subreddit talks about now:** `list_posts {"url": "reddit:r/<name>", "limit": 10}` (74 credits). The best of the week: `list_posts {"url": "https://www.reddit.com/r/<name>/top?t=week", "limit": 10}` (74 credits).

Two or three plain words find more than a full question. If most results are about something else, search once more with the product's category added.

## The answer

- Threads: title, subreddit, date, number of replies, link, and one line on what it says. The most useful first, not the newest.
- Subreddits: name, members, what people post there, and one thread as an example.
- A single thread: the question, the answers with the most votes, where people disagree, and what nobody answered. Quote as written.
- How many posts and replies you read and from when. A few threads show what was said, not what most people think.
- Credits used and left.

Trawl only reads. If the person wants to reply on Reddit, they do that themselves.
