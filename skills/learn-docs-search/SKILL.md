---
name: learn-docs-search
description: Use when the user asks how a Microsoft product, service or API works. Searches official Microsoft Learn documentation and answers with citations.
---

# Learn docs search

1. Call `microsoft_docs_search` with a focused query built from the user's question (product name + task).
2. If a result looks relevant but is truncated, call `microsoft_docs_fetch` on its URL to read the full page.
3. Answer from the retrieved content only. Cite every page you used with its title and URL.
4. If nothing relevant is found, say so and suggest a more specific query; do not guess.
5. Keep answers under 200 words.
