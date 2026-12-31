---
name: competitor-watch
description: 'Use when the person asks what a company is doing, or wants a brief before a call: "what is our competitor posting", "what changed at X this week", "who are they hiring", "brief me before my call with X". A one-page brief from their newest LinkedIn and X posts, profile and job ads, with the trawl MCP server.'
---

# Competitor watch

One page on a company or a person, from what they published themselves. The call rules are in the `trawl` skill.

## Calls

- **A company:** `list_posts {"url": "linkedin:company/<slug>", "limit": 5}` (50 credits), `list_posts {"url": "x:@<handle>", "limit": 10}` (11 credits) and `search_jobs {"company": "<Company>", "limit": 10}` (25 credits). Add `read_profile {"urls": ["linkedin:company/<slug>"]}` (19 credits) when size or location matters.
- **A person before a call:** `read_profile {"urls": ["linkedin:in/<slug>"]}` (18 credits) and `list_posts {"url": "linkedin:in/<slug>", "limit": 5}` (50 credits).

Read Instagram, YouTube or TikTok only when the person asks or the company is mainly there.

## The answer

- Title: the name and today's date.
- What is new: the posts of the last 7 days, or the newest three if there are none. Each: date, one line, link, likes or views.
- What they push now, in one or two sentences, and what the job ads returned suggest about where they invest.
- What the person can do with it: for a competitor, one or two openings or threats; before a call, three things to ask or mention, each tied to a post or job above.
- Credits used and left.

If you covered this company earlier in the chat, start with what changed. When a person is there and the client can schedule tasks that keep this server (not in the Claude app: a scheduled run there can lose it), offer once, in one closing sentence, to repeat it weekly, with its price per month: a little over four times the credits just used.
