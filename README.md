# FetchLayer Reddit SDK for JavaScript & TypeScript

<p align="center">
<a href="https://fetchlayer.dev/reddit-scraper">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fetchlayer-dev/reddit-scraper-js/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fetchlayer-dev/reddit-scraper-js/main/assets/banner-light.svg">
  <img alt="FetchLayer for Reddit: official Reddit SDK for JavaScript and TypeScript" src="https://raw.githubusercontent.com/fetchlayer-dev/reddit-scraper-js/main/assets/banner.png" width="100%">
</picture>
</a>
</p>

> Reddit scraper & API client: search posts, comments, subreddits and users as JSON.

<p align="center">
<a href="https://fetchlayer.dev/"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/requests.svg?theme=light"><img alt="FetchLayer Requests today (live)" src="https://fetchlayer.dev/api/badge/tile/requests.svg?theme=dark" width="200"></picture></a>&nbsp;
<a href="https://status.fetchlayer.dev/"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/uptime.svg?theme=light"><img alt="FetchLayer Uptime, 30 days (live)" src="https://fetchlayer.dev/api/badge/tile/uptime.svg?theme=dark" width="200"></picture></a>&nbsp;
<a href="https://fetchlayer.dev/mcp"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/mcp-tools.svg?theme=light"><img alt="FetchLayer MCP tools (live)" src="https://fetchlayer.dev/api/badge/tile/mcp-tools.svg?theme=dark" width="200"></picture></a>&nbsp;
<a href="https://fetchlayer.dev/documentation"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/platforms.svg?theme=light"><img alt="FetchLayer Platforms (live)" src="https://fetchlayer.dev/api/badge/tile/platforms.svg?theme=dark" width="200"></picture></a>
</p>

<p align="center">
<a href="https://www.npmjs.com/package/@fetchlayer/reddit"><img alt="npm" src="https://img.shields.io/npm/v/@fetchlayer/reddit"></a>&nbsp;
<a href="https://github.com/fetchlayer-dev/reddit-scraper-js/blob/main/LICENSE"><img alt="license" src="https://img.shields.io/npm/l/@fetchlayer/reddit"></a>&nbsp;
<a href="https://fetchlayer.dev/documentation/reddit"><img alt="docs" src="https://img.shields.io/badge/docs-fetchlayer.dev-111"></a>&nbsp;
<a href="https://www.npmjs.com/package/@fetchlayer/reddit"><img alt="types" src="https://img.shields.io/npm/types/@fetchlayer/reddit"></a>
</p>

The official JavaScript & TypeScript SDK for the [FetchLayer](https://fetchlayer.dev/) Reddit API. FetchLayer is the public-data API for 41 platforms — Reddit, X/Twitter, TikTok, Instagram, YouTube, app-store and Google reviews, ad libraries, storefronts and search — over REST or as an [MCP server](https://fetchlayer.dev/mcp) for AI agents.

Search posts. Scrape comments. Pull subreddit data. Get user profiles. All as clean JSON from a single API — no HTML parsing.

> **Open-source SDK, hosted API.** This package is MIT-licensed. The API requires a free [FetchLayer API key](https://fetchlayer.dev/signin) — 30 free requests, no card, no contract. Pay only for what you use.

---

## Install

```bash
npm install @fetchlayer/reddit
```

```bash
pnpm add @fetchlayer/reddit
```

```bash
yarn add @fetchlayer/reddit
```

## Get your API key

1. Go to [fetchlayer.dev](https://fetchlayer.dev/signin)
2. Sign in with your email
3. Copy your API key from the dashboard

That's it. No credit card. No trial expiration. You get free requests to start, then pay-as-you-go at $1.99 per 1,000 requests when you need more.

## Quick start

**Use it from your AI agent (no code):**

```bash
npx fetchlayer reddit
```

This finds Claude Code, Codex, Cursor, VS Code, Antigravity, OpenCode and Hermes on your machine, signs you up free and adds the FetchLayer MCP server to each one. Then ask your agent for Reddit data in plain words.

**Use it from code:**

```ts
import { FetchLayerReddit } from "@fetchlayer/reddit";

const reddit = new FetchLayerReddit({
  apiKey: process.env.FETCHLAYER_API_KEY!,
});

// Search Reddit for posts about any topic
const results = await reddit.searchPosts({
  query: "best CRM tools",
  sort: "top",
  time: "month",
  limit: 10,
});

console.log(results);
```

**That's 4 lines to get structured Reddit data.** No OAuth app, no HTML parsing.

---

## Why use this instead of scraping Reddit yourself

| Problem | FetchLayer |
| --- | --- |
| HTML structure changes break your parser | You get stable JSON |
| Reddit API has strict OAuth + rate limits | Simple Bearer token |
| Maintaining scraping infra is a full-time job | `npm install` and done |
| You need comments, users, AND search | 13 methods, one SDK |

---

## All methods

```ts
const reddit = new FetchLayerReddit({ apiKey });
```

| Method | What it does |
| --- | --- |
| `reddit.searchPosts(params)` | Search Reddit posts by keyword |
| `reddit.getPost(params)` | Get a post with its full comment tree |
| `reddit.getCommentPermalink(params)` | Get a specific comment thread |
| `reddit.getCommunityPosts(params)` | List posts from any subreddit |
| `reddit.getCommunityDetails(params)` | Get subreddit metadata and stats |
| `reddit.getUserProfile(params)` | Get a Reddit user's profile |
| `reddit.getUserPosts(params)` | List all posts by a user |
| `reddit.getUserComments(params)` | List all comments by a user |
| `reddit.searchCommunities(params)` | Find subreddits by keyword |
| `reddit.searchUsers(params)` | Find Reddit users by name |
| `reddit.getPopularPosts(params)` | Get what's trending on Reddit |
| `reddit.getLeaderboard(params)` | Get top communities by activity |
| `reddit.resolveUrlType(params)` | Detect what a Reddit URL points to |

---

## Examples

### Search posts across Reddit

```ts
const posts = await reddit.searchPosts({
  query: "side project ideas",
  subreddit: "startups", // optional — omit to search all of Reddit
  sort: "relevance",
  time: "week",
  limit: 25,
});
```

### Get a full post with comments

```ts
const thread = await reddit.getPost({
  url: "https://www.reddit.com/r/webdev/comments/abc123/my_post/",
  commentLimit: 100,
  commentDepth: 4,
});
```

### Browse a subreddit

```ts
const hot = await reddit.getCommunityPosts({
  subreddit: "javascript",
  sort: "hot",
  limit: 25,
});
```

### Look up a user

```ts
const profile = await reddit.getUserProfile({ username: "spez" });
const posts = await reddit.getUserPosts({ username: "spez", limit: 10 });
const comments = await reddit.getUserComments({ username: "spez", limit: 10 });
```

### Discover trending content

```ts
const popular = await reddit.getPopularPosts({ limit: 10 });
const topCommunities = await reddit.getLeaderboard({ limit: 10 });
```

---

## Error handling

```ts
import { FetchLayerReddit, FetchLayerError } from "@fetchlayer/reddit";

try {
  const posts = await reddit.searchPosts({ query: "test" });
} catch (err) {
  if (err instanceof FetchLayerError) {
    console.error(err.status); // 401, 429, etc.
    console.error(err.message); // Human-readable error from the API
  }
}
```

---

## Configuration

```ts
const reddit = new FetchLayerReddit({
  apiKey: "your-key",     // Required
  baseUrl: "...",         // Default: https://api.fetchlayer.dev/reddit
  timeoutMs: 30000,      // Default: 30s
  fetch: customFetch,    // Default: global fetch (Node 18+)
});
```

---

## What this package is

- **Zero dependencies** — uses native `fetch`, nothing else
- **Dual build** — ESM + CommonJS, works everywhere
- **Fully typed** — TypeScript declarations included
- **Tiny** — under 6 KB bundled
- **Open source** — MIT license, contributions welcome

## How it works

You call FetchLayer → FetchLayer returns structured Reddit data as JSON → you use it however you want.

No OAuth setup.

---

## Pricing

| | |
| --- | --- |
| **Free to start** | 30 free requests on every new account, no card |
| **Pay-as-you-go** | $1.99 per 1,000 requests. Credits never expire. |
| **Subscriptions** | Available for heavy use — predictable pricing at scale |
| **Rate limits** | No fixed limits on the shared API |

No credit card required to start. No monthly commitment. No overages. [Get your API key →](https://fetchlayer.dev/signin)

---

## Use cases

- **Market research** — find what people say about your product or competitors on Reddit
- **Lead generation** — discover posts where people ask for solutions you offer
- **Content research** — find trending topics and discussions in your niche
- **Sentiment analysis** — pull comments and run NLP on real user opinions
- **Competitive intelligence** — monitor mentions of any brand or product
- **AI agents** — give your LLM real-time Reddit context via FetchLayer's [MCP server](https://fetchlayer.dev/mcp)

---

## Using with AI agents and LLMs

Copy this into your agent's instructions or a coding assistant:

```ts
// npm i @fetchlayer/reddit   ·   export FETCHLAYER_API_KEY=...   (free key: https://fetchlayer.dev/signin)
import { FetchLayerReddit } from "@fetchlayer/reddit";
const reddit = new FetchLayerReddit({ apiKey: process.env.FETCHLAYER_API_KEY! });
const { items } = await reddit.searchPosts({ query: "best crm for startups", sort: "new", limit: 10 });
for (const post of items ?? []) console.log(post.subreddit, post.title, post.permalink);
```

Field names follow the [FetchLayer Reddit API reference](https://fetchlayer.dev/documentation/reddit). Paging: pass a response's `nextCursor` back as `cursor` with the same other parameters. Prefer no code? Connect FetchLayer's [MCP server](https://fetchlayer.dev/mcp) to Claude, Cursor or any MCP client and ask in plain English.

---

## Related SDKs

All official [FetchLayer](https://fetchlayer.dev/) SDKs live in the [fetchlayer-dev](https://github.com/fetchlayer-dev) organization:

- [@fetchlayer/sdk](https://github.com/fetchlayer-dev/fetchlayer-js) — every platform in one typed JavaScript & TypeScript client (`npm i @fetchlayer/sdk`)
- [fetchlayer-python](https://github.com/fetchlayer-dev/fetchlayer-python) — the Python SDK, every platform, sync and async (`pip install fetchlayer`)
- [fetchlayer-go](https://github.com/fetchlayer-dev/fetchlayer-go) — the Go SDK, every platform (`go get github.com/fetchlayer-dev/fetchlayer-go`)
- [fetchlayer-rust](https://github.com/fetchlayer-dev/fetchlayer-rust) — the Rust SDK, every platform, async and blocking (`cargo add fetchlayer`)
- [@fetchlayer/tiktok](https://github.com/fetchlayer-dev/tiktok-scraper-js) — TikTok videos, profiles, comments and transcripts with exact counts (`npm i @fetchlayer/tiktok`)
- [@fetchlayer/twitter](https://github.com/fetchlayer-dev/twitter-scraper-js) — Twitter/X (`npm i @fetchlayer/twitter`)
- [@fetchlayer/youtube](https://github.com/fetchlayer-dev/youtube-scraper-js) — YouTube comments & transcripts (`npm i @fetchlayer/youtube`)
- [@fetchlayer/appstore](https://github.com/fetchlayer-dev/appstore-scraper-js) — App Store reviews (`npm i @fetchlayer/appstore`)

---

## Links

| | |
| --- | --- |
| **Get API key** | [fetchlayer.dev/signin](https://fetchlayer.dev/signin) |
| **Product page** | [fetchlayer.dev/reddit-scraper](https://fetchlayer.dev/reddit-scraper) |
| **Homepage** | [fetchlayer.dev](https://fetchlayer.dev) |
| **npm** | [@fetchlayer/reddit](https://www.npmjs.com/package/@fetchlayer/reddit) |
| **Issues** | [GitHub Issues](https://github.com/fetchlayer-dev/reddit-scraper-js/issues) |

---

## License

MIT — see [LICENSE](LICENSE).
