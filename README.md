# TikTok Shop Products API examples for SocQ

[![TikTok Shop Products API](https://img.shields.io/badge/API-TikTok%20Shop%20Products%20API-F64C31)](https://socq.ai/apis/tiktok-shop/products?utm_source=github&utm_medium=repository&utm_campaign=tiktok-shop-products-api)
[![API documentation](https://img.shields.io/badge/Docs-docs.socq.ai-111827)](https://docs.socq.ai/api-manual/tiktok-shop/products)
[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB)](LICENSE)
[![Check examples](https://github.com/SocQAPI/tiktok-shop-products-api/actions/workflows/check.yml/badge.svg)](https://github.com/SocQAPI/tiktok-shop-products-api/actions/workflows/check.yml)

Collect public products from one TikTok Shop store URL, returning identity, prices, images, seller context, ratings, reviews, and sold counts as normalized records.

[Try TikTok Shop Products API](https://socq.ai/apis/tiktok-shop/products?utm_source=github&utm_medium=repository&utm_campaign=tiktok-shop-products-api)
· [Get an API key](https://socq.ai/dashboard/api-key?utm_source=github&utm_medium=repository&utm_campaign=tiktok-shop-products-api)
· [Documentation](https://docs.socq.ai/api-manual/tiktok-shop/products)
· [All SocQ examples](https://github.com/SocQAPI/socq-examples)

## Use cases

- **Storefront catalog snapshots:** Use product IDs, titles, URLs, sellers, prices, images, categories, SKU structures, and collected_at to assemble a point-in-time public store catalog.
- **Top and new-release assortment comparison:** Collect the same store with top and new_releases ordering, then compare returned product identity, pricing, categories, and visible product signals.
- **Public price and signal tracking:** Compare independently collected price, discount, rating, review-count, sold-count, status, and collection-time fields for matching product IDs.
- **Product URL shortlist preparation:** Use canonical product URLs, titles, images, seller context, and visible metrics to select returned products for detail or review workflows.

## API behavior

- Submit one public TikTok Shop store URL using `/shop/store/{slug}/{numeric_shop_id}`.
- `results_limit` defaults to 100 and accepts integers from 20 through 2,000; `sort_by` accepts `top` or `new_releases`.
- The selected `region` controls market availability, so a valid store can return no products in that market.
- Source ordering is not a profitability or trend guarantee, and product fields are point-in-time public observations.

All requests use the shared asynchronous flow:

```text
submit -> task_id -> poll task -> read every cursor page -> save results
```

## Quick start

```bash
cp .env.example .env
export SOCQ_API_KEY="your-api-key"
```

Run the complete Node.js workflow:

```bash
cd node
npm start
```

Run the complete Python workflow:

```bash
python3 -m pip install -r python/requirements.txt
python3 python/main.py
```

Both examples load `payload.example.json`, retry transient API responses, wait
for task completion, read every cursor page, and save a paginated public store-product dataset with seller, price, media, rating, review, and sold-count context to
`output/results.json`.

Never expose `SOCQ_API_KEY` in browser code, mobile apps, public repositories,
screenshots, fixtures, or logs.

## Request

```http
POST https://api.socq.ai/v1/tiktok-shop/products
Authorization: Bearer <SOCQ_API_KEY>
Content-Type: application/json
```

```json
{
  "url": "https://www.tiktok.com/shop/store/example-store/7000000000000000000",
  "results_limit": 100,
  "sort_by": "top",
  "region": "US"
}
```

The submit response contains `data.task_id`. Poll the task endpoint until
`data.status` becomes `succeeded` or `failed`, then continue with
`data.results.next_cursor` while `data.results.has_more` is `true`.

## Complete workflow example

The Node.js and Python programs implement the production-shaped happy path:

1. Load and validate configuration.
2. Submit the endpoint-specific payload.
3. Retry rate-pressure and transient server responses with bounded backoff.
4. Poll the asynchronous task with a ten-minute application timeout.
5. Stop cleanly on a failed task and surface the public error message.
6. Read all cursor pages instead of silently returning only the first page.
7. Write a stable JSON artifact containing task metadata and normalized records.

Use the synthetic files in `fixtures/` for tests and documentation. They do
not contain customer, account, or production data.

## Production notes

See [`docs/production-notes.md`](docs/production-notes.md) for validation,
retry, timeout, pagination, deduplication, logging, and endpoint-specific
guidance.

## Responsible use and platform scope

- Use only publicly accessible TikTok Shop products, stores, reviews, showcases, and fields supported by the selected endpoint.
- Do not use the examples to access restricted content, login-only surfaces, authentication controls, private orders, or non-public customer information.
- SocQ is not an official API of the represented social platform and is not affiliated with or endorsed by that platform.
- Before production use, assess the laws, platform terms, privacy obligations, and retention requirements that apply to your organization and use case.
- Collect only the fields needed for a defined purpose, restrict access, set retention periods, and support correction or deletion workflows where required.
- Platform names and trademarks belong to their respective owners.

This section describes the public-data boundary; it is not legal advice or a
guarantee that every use case is permitted in every jurisdiction.

## Repository contents

| Path | Purpose |
| --- | --- |
| [`curl/request.md`](curl/request.md) | Copy-paste submit, poll, and pagination requests |
| [`node/index.mjs`](node/index.mjs) | Complete Node.js workflow |
| [`python/main.py`](python/main.py) | Complete Python workflow |
| [`payload.example.json`](payload.example.json) | Safe endpoint-specific request body |
| [`fixtures/`](fixtures) | Synthetic submit and task response shapes |
| [`docs/production-notes.md`](docs/production-notes.md) | Production integration guidance |
