---
name: daily-seo-blog-publisher
description: Publish ONE original SEO/AEO/GEO blog post per run through a server-side blog engine that renders the page, downloads the hero image, rebuilds the index + RSS feed, and merges new URLs into the sitemap. Use when a blog scheduler fires or the owner asks to publish a blog post. Never edit the site HTML by hand — always go through the engine's publish script.
---

# Daily SEO Blog Publisher

Publish one new, original, plagiarism-free article per run through a blog engine on the owner's server. The engine renders the SEO/AEO/GEO-optimised HTML, downloads the hero image, rebuilds the blog index + RSS feed, and merges new URLs into the sitemap. Generalized from a real daily-publish cron; the host, keys and brand live in the project's own config, not here.

> Tool placeholders like `~~server` and `~~scheduler` mean whatever tool you've connected in that category. See [CONNECTORS.md](../CONNECTORS.md).

## How it works

```
┌──────────────────────────────────────────────────────────────┐
│  STANDALONE (always works)                                    │
│  ✓ One original post per run via the engine's publish script  │
│  ✓ Engine renders page + hero + index + RSS + sitemap         │
│  ✓ Batched single SSH connection; never spray connections     │
├──────────────────────────────────────────────────────────────┤
│  SUPERCHARGED (when you connect your tools)                   │
│  + ~~scheduler: fire the run on cadence (e.g. twice daily)    │
│  + ~~server: key-only SSH; clear askpass vars under agents    │
└──────────────────────────────────────────────────────────────┘
```

## What I need from you

- The site, brand, author, and niche/tone (match the existing topic queue).
- The server host alias and the **authorized SSH key** (key-only auth; reference the vault, never paste keys).
- The cadence and per-run timeout (keep runs short, e.g. under ~10 minutes).

## Steps

1. **One post per run.** Pick the next topic from the queue; write original, plagiarism-free content in the brand's plain-English practical tone.
2. **Publish through the engine** (`publish_post.py` or equivalent) — never hand-edit site HTML. The engine renders the page, downloads the hero, rebuilds index + RSS, merges sitemap URLs.
3. **Connect once, batched.** Use key-only SSH in a single connection. On a timeout/filter, wait it out and probe the port rather than retrying SSH repeatedly.
4. **Under an agent host, clear askpass variables** (e.g. `SSH_ASKPASS`, `SSH_ASKPASS_REQUIRE`) so SSH doesn't hand the prompt to a GUI helper.
5. **Verify** the new URL is live, appears in the index/RSS/sitemap, and the hero rendered.

## Pitfalls

- **Do not spray connections.** Repeated failed key attempts can get the SSH port temporarily filtered/banned. Batch into one connection; probe with a port check, don't retry-loop SSH.
- Password auth may be disabled server-side (key-only). Don't rely on a password fallback unless someone re-enables it.
- Never print the password/key; reference the credential file by name (mode 600).
- One post per run — don't batch multiple articles into a single run.

## Verification

- The new post URL returns 200 and renders the hero image.
- The blog index, RSS feed, and sitemap include the new URL.
- The run completed within the timeout over a single SSH connection.
