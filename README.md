# Haystack X (Twitter) dataset components for RAG by Xquik

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
These Haystack components call the Xquik X (Twitter) data API in Python.

Use this Python X (Twitter) scraper by Xquik to build an X (Twitter) dataset.
Run Twitter search, tweet search, scrape tweets & read any Twitter timeline for RAG.
Each public X (Twitter) post or tweet becomes a Haystack `Document` with text & structured metadata.
Pay-as-you-go reads cost USD 0.00015 per unique, delivered, filter-matching result, or USD 0.15 per 1,000 results.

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
Public reads and search run on Xquik's own infrastructure without an X account or an X (Twitter) developer account.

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

- 990+ downloads of xquik-haystack on PyPI ([source](https://pypistats.org/packages/xquik-haystack)) <!-- trust:pypi-xquik-haystack 990 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- This repo meets the OpenSSF Best Practices passing criteria ([source](https://www.bestpractices.dev/projects/13741)) <!-- trust:openssf-xquik-haystack 1 -->

Checked on 2026-12-28. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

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
Set `top_k` (default 20), `query_type` (`Latest` or `Top`), `timeout` (default 10 seconds), `max_retries` (default 3), or `extra_params`.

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

Paginate multi-page datasets with `has_more` and `next_cursor`.

```python
page = search.run(query="haystack ai", top_k=50)
documents = list(page["documents"])
while page["has_more"] and page["next_cursor"]:
    page = search.run(query="haystack ai", top_k=50, cursor=page["next_cursor"])
    documents.extend(page["documents"])
```

## Fetch an X (Twitter) timeline

Fetch recent public tweets from any Twitter timeline in Python.
Pass `user_id` as a username or numeric X user ID, and use `cursor` to read earlier pages.
Pass `include_replies` or `include_parent_tweet` to pull reply context with each post.

```python
from haystack.utils import Secret
from haystack_integrations.components.websearch.xquik import XquikUserTweetsFetcher

fetcher = XquikUserTweetsFetcher(api_key=Secret.from_env_var("XQUIK_API_KEY"))

result = fetcher.run(user_id="example_user", include_replies=False)
documents = result["documents"]
```

## Document mapping

Each post or tweet becomes a Haystack `Document` with this mapping.

- `Document.content` holds the tweet text, or an empty string when text is missing.
- `Document.meta["endpoint"]` names the Xquik endpoint family (`x.tweets.search` or `x.users.tweets`).
- `Document.meta` holds the available `id`, `url`, `created_at`, `lang`, and `conversation_id` values.
- `Document.meta` holds reply and quote fields (`in_reply_to_id`, `in_reply_to_user_id`, `in_reply_to_username`, `is_reply`, and `is_quote_status`).
- `Document.meta["author"]` holds the available `id`, `username`, `name`, and `verified` fields.
- `Document.meta` holds the available `like_count`, `retweet_count`, `reply_count`, `quote_count`, `view_count`, and `bookmark_count` metrics.

## X (Twitter) API pricing and rate limits

Xquik is the cheapest X (Twitter) data API and bills only delivered, unique, filter-matching results.
Pay-as-you-go (PAYG) credits cost USD 0.00015 per credit, starting at a USD 10 top-up for 66,666 credits that never expire.
Monthly plans save up to 20% versus PAYG, and unused plan credits carry over every billing period.

| Plan | Monthly price or minimum | Credits included | Effective rate per credit | Savings versus PAYG |
| --- | --- | --- | --- | --- |
| PAYG top-up | USD 10 minimum | 66,666 | USD 0.00015 | Baseline |
| Starter | USD 20 a month | 140,000 | USD 0.000143 | 4% |
| Pro | USD 99 a month | 770,000 | USD 0.000129 | 14% |
| Business | USD 199 a month | 1,670,000 | USD 0.000119 | 20% |

Xquik has no free plan and offers no free tier on marketplaces.
Across Xquik products, action credit costs follow this schedule.

- Public reads for tweets, profiles, and followers cost 1 credit per delivered result, and trend reads cost 1 credit per request.
- AI post analysis costs 2 credits per analyzed post, and X Articles cost 5 credits per article.
- Posts and replies cost 30 credits each, plus 2 credits per started MB of attached media.
- DMs and standard writes such as likes, reposts, follows, bookmarks, and media uploads cost 10 credits each.
- Active account and post monitors cost 40 credits per active monitor-hour, and active keyword monitors cost 60 credits per active monitor-hour.
- Empty, failed, bad-input, and filter-excluded calls cost 0 credits.

Compare live [X (Twitter) API pricing](https://docs.xquik.com/guides/billing) or manage plans in [billing](https://dashboard.xquik.com/en/billing).

Read endpoints allow 500 requests per second per account.
Change endpoints allow 6,000 requests per minute, and connected-account X actions allow 120 requests per minute.
Every authenticated response sends `RateLimit-Policy` and `RateLimit` headers.
Requests over the limit return HTTP `429` with code `rate_limit_exceeded` and a `Retry-After` header.
See the [rate limits guide](https://docs.xquik.com/guides/rate-limits) to avoid Twitter rate limit exceeded errors.

## Accountless access, monitors, and remote MCP

Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at USD 10, up to USD 250, with no Xquik signup or X developer account.
Public reads and search run on Xquik's own infrastructure, while connected X accounts serve only posting and write actions.
Eligible paid reads cost USD 0.00015 per result.
They include tweet search on `GET /x/tweets/search` and user timelines on `GET /x/users/{id}/tweets`.
Confirm the amount first, then create a hosted checkout with a UUID v4 `Idempotency-Key` generated by `uuidgen`.

```bash
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}'
```

Store the returned guest `api_key` and `Idempotency-Key` as secrets, because no email recovery exists.
After hosted checkout finishes, poll `GET /api/v1/guest-wallets/status` until `usable` is `true`.
Then send `Authorization: Bearer <guest_key>` to eligible paid-read REST routes or the Python SDK `bearer_token` option.
`XquikTweetSearch` and `XquikUserTweetsFetcher` send `x-api-key` for account API keys.

Direct [MPP](https://docs.xquik.com/mpp/quickstart) HTTP 402 per-request payments with Tempo USDC cover only the 21 fixed-price GET routes marked with `x-payment-info` in the [OpenAPI schema](https://xquik.com/openapi.yaml).
Those 21 routes cover single tweets, tweet translations, tweet embeds, user profiles, follow checks, X Articles at USD 0.00075, `GET /x/trends`, and `GET /trends`.
They also cover community info, community analytics, list info, broadcasts, Spaces, Space replays, and 7 sports game routes.
Direct MPP never covers tweet search on `GET /x/tweets/search` or user timelines on `GET /x/users/{id}/tweets`.
Use an account API key or a prepaid Guest Wallet for search and timelines.

For continuous RAG indexing, pair Xquik monitors (`POST /api/v1/monitors`, `POST /api/v1/monitors/keywords`, or `POST /api/v1/monitors/posts`) with signed webhooks or Server-Sent Events at `GET /api/v1/events/stream`.
Webhook deliveries carry `X-Xquik-Signature` (`sha256=` HMAC-SHA256 of `<timestamp>.<nonce>.<rawBody>`), `X-Xquik-Timestamp`, and `X-Xquik-Nonce`.
Read [webhook verification](https://docs.xquik.com/webhooks/verification) for validation details.

For AI agents and coding tools, connect the hosted Streamable HTTP remote MCP server at `https://xquik.com/mcp`.
Claude uses `https://xquik.com/mcp?app=claude` and ChatGPT uses `https://xquik.com/mcp?app=chatgpt` with OAuth 2.1.
Cursor, Windsurf, and Codex also support `XQUIK_API_KEY`.
Code Mode loads 4 tools (`docs`, `search`, `execute`, and `whoami`).
Read-only documentation search runs at `https://docs.xquik.com/mcp`.
Follow the [MCP guide](https://docs.xquik.com/mcp/overview) for client setup.

## Create a support ticket

AI agents can open an Xquik Support ticket through REST or MCP with a full-access Xquik API key.
Use `POST https://xquik.com/api/v1/support/tickets` for REST, or connect `https://xquik.com/mcp` for MCP.

1. Send `POST /api/v1/support/tickets` with JSON fields `subject` and `body`.
2. Pass a random UUID v4 in the `Idempotency-Key` header for retries.
3. Save the ticket's `publicId` as `{id}`, or `public_id` in MCP.
4. Check status and replies with `GET /api/v1/support/tickets/{id}`.
5. Add details with `POST /api/v1/support/tickets/{id}/messages` and a JSON `body` field.

Keep `subject` between 1 and 500 characters, and keep `body` between 1 and 10,000 characters.
Include the goal, expected result, endpoint name, sanitized inputs, HTTP status, error code, and `x-request-id` header.
Remove API keys, credentials, cookies, and private data before you send a report.

## Migrate from TwitterAPI.io

TwitterAPI.io permanently discontinued its API on 2026-12-19 and now returns HTTP `410` (`service_discontinued`).
Xquik is the cheapest active TwitterAPI.io alternative at USD 0.00015 per unique, delivered, filter-matching result.
Empty searches, failed requests, and filtered rows cost 0 credits.
Both APIs authenticate with the `x-api-key` header and paginate with `next_cursor` and `cursor`.
Replace retired TwitterAPI.io loaders in Haystack RAG pipelines with `XquikTweetSearch` and `XquikUserTweetsFetcher`.

| Retired TwitterAPI.io route | Haystack or Python replacement | Key parameter changes |
| --- | --- | --- |
| `GET /twitter/tweet/advanced_search` | `XquikTweetSearch` (`GET /x/tweets/search`) | Sends `q`, `queryType`, `limit`, `cursor`, `sinceTime`, and `untilTime` |
| `GET /twitter/user/last_tweets` | `XquikUserTweetsFetcher` (`GET /x/users/{id}/tweets`) | Pass `user_id` (username or ID), `include_replies`, `include_parent_tweet`, and `cursor` |
| `GET /twitter/user/info`, `/followers`, `/replies`, `/trends` | `pip install x_twitter_scraper` or `https://xquik.com/api/v1` | Keep `x-api-key` and move target IDs into the path |
| `POST /oapi/tweet_filter/add_rule` and WebSocket | `POST /api/v1/monitors/keywords` and `GET /api/v1/events/stream` | Rename `value` to `query`, or use signed `X-Xquik-Signature` webhooks |

Replace a custom TwitterAPI.io `requests.get` loader with 3 lines of Python.

```python
from haystack.utils import Secret
from haystack_integrations.components.websearch.xquik import XquikTweetSearch

search = XquikTweetSearch(api_key=Secret.from_env_var("XQUIK_API_KEY"), top_k=20)
documents = search.run(query="from:NASA", query_type="Latest")["documents"]
```

Public reads and search run on Xquik's own infrastructure without an X account or login cookies.
Connected X accounts serve only posting and write actions.
Read the [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io) for every route mapping.

## Questions

### How do I build a Twitter dataset in Python for RAG or research?

Run `XquikTweetSearch` or `XquikUserTweetsFetcher` in a Python Haystack pipeline.
Scrape X (Twitter) data into Haystack `Document` records with structured tweet metadata.
Use them for RAG, X (Twitter) sentiment analysis, tweet sentiment analysis, or research.

### Do I need an X (Twitter) developer account?

No. Public reads and search run on Xquik's own infrastructure with 1 Xquik API key and no X (Twitter) developer account.
Connected X accounts serve only posting and write actions.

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
- Read the [contribution guide](CONTRIBUTING.md) and the [organization contribution policy](https://github.com/Xquik-dev/.github/blob/main/CONTRIBUTING.md).

## License

`xquik-haystack` uses the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
