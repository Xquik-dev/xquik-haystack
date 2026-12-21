# Haystack X (Twitter) Dataset Components for RAG by Xquik

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
These Haystack components call the Xquik X (Twitter) data API in Python.

Use this Python X (Twitter) scraper by Xquik to build an X (Twitter) dataset.
Run Twitter search, tweet search, scrape tweets & read any Twitter timeline for RAG.
Each public tweet becomes a Haystack `Document` with text & tweet metadata.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.15 per 1,000. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.173 per 1,000. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

## Install the Haystack X (Twitter) components

The package needs Python 3.10 or newer.

```bash
pip install xquik-haystack
```

Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup).
Copy an X (Twitter) API key from [dashboard.xquik.com](https://dashboard.xquik.com/en/api-keys), then set it.

```bash
export XQUIK_API_KEY=xq_your_key
```

## Build an X (Twitter) dataset for RAG

Each `Document` in `dataset` is ready to embed & store.
Run Twitter search without account credentials or an X (Twitter) developer account.

```python
from haystack.utils import Secret
from haystack_integrations.components.websearch.xquik import XquikTweetSearch

search = XquikTweetSearch(api_key=Secret.from_env_var("XQUIK_API_KEY"), top_k=10)

dataset = search.run(query="haystack ai")["documents"]
```

Next, read the [Xquik Haystack guide](https://docs.xquik.com/guides/haystack), the [component table](#components) or the [document mapping](#document-mapping).

<!-- trust:start -->

## Benchmarks & usage

[![xquik-haystack downloads on PyPI](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fpypi-xquik-haystack.json)](https://pypistats.org/packages/xquik-haystack)
[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/13741/badge)](https://www.bestpractices.dev/projects/13741)

- 980+ downloads of xquik-haystack on PyPI ([source](https://pypistats.org/packages/xquik-haystack)) <!-- trust:pypi-xquik-haystack 983 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- This repo meets the OpenSSF Best Practices passing criteria ([source](https://www.bestpractices.dev/projects/13741)) <!-- trust:openssf-xquik-haystack 1 -->

Checked on 2026-12-21. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Components

| Task | Haystack component | Xquik route | Output |
| --- | --- | --- | --- |
| Run X (Twitter) search for RAG | `XquikTweetSearch` | `GET /x/tweets/search` | Matching Twitter posts as `Document` objects |
| Fetch an X (Twitter) timeline | `XquikUserTweetsFetcher` | `GET /x/users/{id}/tweets` | Recent user tweets as `Document` objects |

Import both read-only components from the Haystack integration namespace.

```python
from haystack_integrations.components.websearch.xquik import XquikTweetSearch, XquikUserTweetsFetcher
```

Both components read `XQUIK_API_KEY` by default and accept a Haystack `Secret`.
They call `https://xquik.com/api/v1` with `x-api-key` and `xquik-api-contract: 2026-04-29` headers.
Both support sync `run` and async `run_async` calls with cursor pagination.
Results include `documents`, `links`, `has_more` & `next_cursor`.

Use an [Xquik SDK](https://docs.xquik.com/sdks) for follower exports or posting.

## Search tweets in a Haystack pipeline

Run advanced Twitter search & Twitter scraping in Python for RAG pipelines.
Search tweets by date with `since_time` and `until_time`.
Use `since:` and `until:` operators for X (Twitter) search by date.
Pass X (Twitter) search operators to `query` for X (Twitter) search user filters.
Set `top_k` (default 20), `query_type` (`Latest` or `Top`), or `extra_params`.

```python
from haystack import Pipeline
from haystack.utils import Secret
from haystack_integrations.components.websearch.xquik import XquikTweetSearch

search = XquikTweetSearch(api_key=Secret.from_env_var("XQUIK_API_KEY"), top_k=10)

pipeline = Pipeline()
pipeline.add_component("x_search", search)

result = pipeline.run({"x_search": {"query": "haystack ai"}})
documents = result["x_search"]["documents"]
```

## Fetch an X (Twitter) timeline

Fetch recent public tweets from any Twitter timeline in Python.
Pass `include_replies` or `include_parent_tweet` to pull reply context with each post.

```python
from haystack.utils import Secret
from haystack_integrations.components.websearch.xquik import XquikUserTweetsFetcher

fetcher = XquikUserTweetsFetcher(api_key=Secret.from_env_var("XQUIK_API_KEY"))

result = fetcher.run(user_id="example_user", include_replies=False)
documents = result["documents"]
```

## Document mapping

Each tweet becomes a Haystack `Document` with this mapping.

- `Document.content` holds the tweet text, or an empty string when text is missing.
- `Document.meta["endpoint"]` names the Xquik endpoint family the component used.
- `Document.meta` holds the available `id`, `url` & `created_at` source values.
- `Document.meta["author"]` holds the available author identity & verification data.
- `Document.meta` holds the available like, repost, reply, quote, view & bookmark counts.

## X (Twitter) API pricing and rate limits

Pay-as-you-go X (Twitter) API pricing costs $0.00015 per delivered tweet or profile.
Empty filtered searches cost nothing.
Monthly plans start at $20 a month, down to $0.00012 per credit on Business.
That saves up to 20% per credit, and unused plan credits carry over.
Compare live [X (Twitter) API pricing](https://docs.xquik.com/guides/billing) or check [billing](https://dashboard.xquik.com/en/billing) before scaling.

Read endpoints allow 500 requests per second per account.
Requests over the limit return HTTP `429` with code `rate_limit_exceeded` and a `Retry-After` header.
See the [rate limits guide](https://docs.xquik.com/guides/rate-limits) to avoid Twitter rate limit exceeded errors.

## Accountless access & remote MCP

Need accountless REST access outside Haystack pipelines?
Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at $10 with no signup, at $0.00015 per result.
For per-call HTTP 402 reads with Tempo USDC, follow the [MPP quickstart](https://docs.xquik.com/mpp/quickstart).
For MCP clients, connect `https://xquik.com/mcp` per the [MCP guide](https://docs.xquik.com/mcp/overview).

## Questions

### How do I build a Twitter dataset in Python for RAG or research?

Run `XquikTweetSearch` or `XquikUserTweetsFetcher` in a Python Haystack pipeline.
Scrape X (Twitter) data into Haystack `Document` records with structured tweet metadata.
Use them for RAG, X (Twitter) sentiment analysis, tweet sentiment analysis, or research.

### Do I need an X (Twitter) developer account?

No. Public reads run on Xquik's infrastructure with 1 Xquik API key.
Connected X (Twitter) accounts power posting and write actions, never public reads.

### Is this the official X (Twitter) API?

No. Xquik is an independent [X (Twitter) API alternative](https://docs.xquik.com/alternatives/x-api) with its own REST API.
This Python X (Twitter) API package calls Xquik, not the official X (Twitter) API.

## More Xquik tools

- [X (Twitter) scraper API & MCP server](https://github.com/Xquik-dev/x-twitter-scraper) with REST, MCP & Skill setup.
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go), [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby), [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp) & [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli) for terminal workflows.
- The [X (Twitter) API alternative skill](https://github.com/Xquik-dev/x-api) & [X (Twitter) advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search).
- X (Twitter) agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) & [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- The [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs).
- X (Twitter) integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik), [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase) & [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/xquik-mcp), [VS Code](https://github.com/Xquik-dev/xquik-vscode) & [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X (Twitter) API & scraper](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

## Develop

Use [Hatch](https://hatch.pypa.io/) for builds and environment management.

```bash
pip install hatch==1.18.0
hatch run fmt-check
hatch run test:types
hatch run test:unit
hatch build
```

Unit tests mock all Xquik HTTP calls.
Run `bin/check-local` before you open a pull request.

## Help & contributing

- Ask usage questions through the [organization support policy](https://github.com/Xquik-dev/.github/blob/main/SUPPORT.md).
- Report vulnerabilities through the [organization security policy](https://github.com/Xquik-dev/.github/blob/main/SECURITY.md).
- Read the [contribution guide](https://github.com/Xquik-dev/.github/blob/main/CONTRIBUTING.md).

## License

`xquik-haystack` uses the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
