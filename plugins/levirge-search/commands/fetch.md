---
description: Fetch a URL via routed fetch (auto-stealth) and summarize it
argument-hint: <url>
---

Call the levirge-search MCP `fetch` tool with url="$ARGUMENTS".

Report back:

- A concise summary of the page (a few bullets; keep code/config snippets verbatim if the page is
  technical).
- Which route served it (`direct` or `stealth`) — for a page, the tool result's first content block
  reads `[via …]`. A JSON or XML body is returned alone with no route block, so there is nothing to
  report in that case. If the domain was newly registered as stealth, mention that in one line.

For a JSON API, pass `select` to pull only the fields you need rather than reading the whole body,
e.g. `select=["ahead_by", "commits[].sha", "commits[].commit.message"]` — dot paths with `[]` array
wildcards. XML APIs and RSS/Atom feeds work the same way: the body is parsed to a tree (attributes
prefixed `@`, e.g. `select=["rss.channel.item[].title", "rss.channel.item[].enclosure.@url"]`) and
select results come back as JSON. On a markdown/text page, `select` entries are case-insensitive
content patterns instead: each heading section containing any pattern comes back whole, and a miss
returns the document's heading outline so you can retry. If you don't know the shape, pass
`schema=true` first — a JSON or XML body returns a compact inferred schema (keys in select-path
form, types, array lengths) and a markdown page returns its heading outline; then call again with
`select` (the body is cached, so the second call is cheap). `max_bytes` caps a large text body. A
JSON or XML body is returned verbatim in its own content block, so it parses directly.

A YouTube watch/shorts/youtu.be URL returns the video's title, channel, description, and full
timestamped transcript as markdown — summarize the transcript, don't dump it.

A Reddit thread or subreddit URL returns the post and its comments (or the subreddit's newest posts)
from a public archive: scores are as archived, so a post under ~3 days old shows ~1 point.

A PDF URL returns the document's text as markdown, one `## Page N of T` section per page. For a long
PDF, call with `schema: true` (page list) or `select: ["Page 7 of"]` / a keyword instead of reading
every page. A PDF with no text layer (scanned, or drawings with outlined text) is OCR'd (first 20
pages) and flagged as OCR — treat its numbers as needing a check against the source.

For tabular data pass `tables: true`: the body's tables come back as JSON
`[{heading, columns, rows:[{column: value}]}]` instead of the text (add `select` to take tables from
matching sections only). For a page's images pass `images: true`: you get
`[{src, alt, original_src?}]` with absolute URLs, where `original_src` is the full-size file behind
a CMS resize path.

If the fetch fails outright, report the error as-is — don't retry with made-up URL variants.
