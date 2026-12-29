---
name: content-research
description: 'Use when the person asks what to post or what does well: "what works in my niche", "what should I post about X", "give me LinkedIn post ideas", "why did this post take off". Post ideas with ready first lines, built on the best recent posts on LinkedIn, X, Reddit, YouTube, TikTok or Instagram, with the trawl MCP server.'
---

# Content research

Post ideas that copy the pattern of posts that did well, not their words. The call rules are in the `trawl` skill.

## Calls

**One post** ("why did this post take off?"): read it first, `read_post {"urls": ["<LinkedIn post URL>"]}` (22 credits) or the same with a link from another platform. Explain it from its own text and numbers. Search only if the person also wants ideas or a comparison.

**A niche or ideas:** search the one platform the person posts on, LinkedIn if they do not say. The search returns the posts with their numbers, so no second read is needed:

- `search_posts {"platform": "linkedin", "query": "<topic>", "since": "4w", "text_chars": 1000, "limit": 10}` (95 credits)
- `search_posts {"platform": "x", "query": "<topic>", "since": "4w", "text_chars": 1000, "limit": 25}` (26 credits)
- `search_posts {"platform": "reddit", "query": "<topic>", "since": "4w", "text_chars": 1000, "limit": 10}` (74 credits)
- `search_posts {"platform": "tiktok", "query": "<topic>", "since": "4w", "limit": 10}` (34 credits)
- `search_posts {"platform": "youtube", "query": "<topic>", "since": "1y", "limit": 10}` (31 credits), then the opening of the best video: `read_transcript {"url": "<YouTube video URL>", "max_chars": 1500}` (14 credits)
- `search_posts {"platform": "instagram", "query": "#<topic>", "limit": 10}` (120 credits)

Rank them yourself by likes, comments and views; the search does not.

## The answer

For one post: what its first line, format and topic do, which numbers show it, and one way to use that. Say what the post alone cannot show, such as how many saw it. Otherwise:

- The three to five best posts: link, numbers, first line.
- What they share: how they open, format, length.
- Three ideas for the person's own product or experience, each with a finished first line and the post it learns from.
- Credits used and left.

If they want one of the ideas written, write it in full without another read.
