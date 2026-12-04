# skinguide-mcp-server

> **MCP server for SkinGuide: search skincare products by skin type (oily/dry, sensitive/resistant, pigmented, wrinkle-prone), category, ingredient, country and budget.**

[![Node.js >= 18](https://img.shields.io/badge/node-%3E%3D18-brightgreen)](https://nodejs.org/)
[![MCP Protocol](https://img.shields.io/badge/protocol-MCP%202024--11--05-blue)](https://modelcontextprotocol.io/)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)
[![Website](https://img.shields.io/badge/website-skinguide.beauty-pink)](https://skinguide.beauty/)

| | |
|---|---|
| Website | [skinguide.beauty](https://skinguide.beauty/) |
| GitHub | [robertozerbini/skinguide-mcp-server](https://github.com/robertozerbini/skinguide-mcp-server) |
| Protocol | [Model Context Protocol 2024-11-05](https://modelcontextprotocol.io/) |
| Transports | stdio (`npx` from GitHub, or local `node`); hosted streamable HTTP at `https://skinguide.beauty/mcp` |

---

## Hosted endpoint (no install)

A hosted, read-only MCP endpoint is available, so you can connect without installing anything:

```
https://skinguide.beauty/mcp
```

- **Transport:** streamable HTTP, stateless.
- **Authentication:** none.
- **Tools (5, read-only):** `search_products`, `get_skin_type_info`, `list_skin_types`, `get_routine`, `get_ingredient_info`.

**Claude:** open Settings, then Connectors, and choose to add a custom connector. Paste the URL above and save. No credentials are needed.

**ChatGPT:** turn on developer mode in the settings, create a new connector, paste the URL above and choose no authentication.

Menu names in both apps change from time to time. If you can't find these options, look for "connectors" or "custom MCP server" in the app's settings.

The hosted endpoint covers the most common lookups. For the full tool set (reviews, ingredient lists, product comparison, routine building, the skin type questionnaire and more), run the local stdio server described in [Quick Start](#quick-start).

---

## Table of Contents

- [Hosted endpoint (no install)](#hosted-endpoint-no-install)
- [Overview](#overview)
- [Tools](#tools)
- [Repository Structure](#repository-structure)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Tool Reference and Examples](#tool-reference-and-examples)
  - [list_skin_types](#list_skin_types)
  - [get_product_types](#get_product_types)
  - [get_skin_type_info](#get_skin_type_info)
  - [search_products](#search_products)
  - [get_routine](#get_routine)
  - [get_brands](#get_brands)
  - [get_test_questions](#get_test_questions)
  - [submit_test_answers](#submit_test_answers)
  - [get_product_reviews](#get_product_reviews)
  - [get_product_ingredients](#get_product_ingredients)
  - [get_ingredient_info](#get_ingredient_info)
  - [compare_products](#compare_products)
  - [build_routine](#build_routine)
- [Baumann Skin Type System](#baumann-skin-type-system)
- [AI Agent Integration](#ai-agent-integration)
- [Direct API Usage (Python)](#direct-api-usage-python)
- [Google Colab Notebook](#google-colab-notebook)
- [Example Clients](#example-clients)
- [API Discovery](#api-discovery)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

SkinGuide MCP Server implements the [Model Context Protocol](https://modelcontextprotocol.io/) to expose skincare product search and skin type information as structured AI tools.

AI agents, LLM applications, and developer tools can:

- **Discover** all 16 Baumann skin types and their characteristics
- **Search** a curated skincare product catalogue filtered by skin type, category, budget, ingredients, and keywords
- **Recommend** personalised routines based on Baumann axes (O/D, S/R, P/N, W/T)

---

## Tools

The server exposes **13 tools**, listed below. These are the tools registered in `src/index.ts` and advertised in `.well-known/mcp.json`. (`get_skin_type_image`, documented under [Tool Reference](#get_skin_type_image), is implemented but **not exposed**.)

| Tool | Description |
|---|---|
| `search_products` | Search products by skin type, brand, category, budget, keyword, and ingredient |
| `get_skin_type_info` | Detailed info for a Baumann skin type code |
| `list_skin_types` | All 16 Baumann codes with names, categories, and descriptions |
| `get_product_types` | All available product categories |
| `get_routine` | Step-by-step skincare routine for a Baumann skin type (AM/PM, gender) |
| `get_brands` | All available brands in the database |
| `get_test_questions` | SkinGuide skin type quiz questions (grouped by dimension) |
| `submit_test_answers` | Submit quiz answers and compute the user's 4-letter skin type code (only listed when `SKINGUIDE_AUTH_TOKEN` is set) |
| `get_product_reviews` | User reviews for a product — rating, comment, reviewer skin type, date |
| `get_product_ingredients` | Ingredient list (INCI names) for a product (by product_id) |
| `get_ingredient_info` | Structured facts for a cosmetic ingredient (functions, comedogenicity, irritancy), credited to Incidecoder |
| `compare_products` | Top-N products of a category side-by-side (cheapest first by default, or by rating) |
| `build_routine` | Full routine for a skin type with product candidates per step and cost summary |

---

## Repository Structure

```
skinguide-mcp-server/
├── Dockerfile             # Optional containerized runtime
├── src/
│   ├── index.ts           # MCP stdio entry-point (TypeScript)
│   ├── tools.ts           # Tool handlers + live API proxy
│   └── types.ts           # Shared interfaces/types
├── dist/                  # Compiled output (generated)
├── package.json
├── tsconfig.json
├── examples/
│   ├── blogcreation.ipynb # Colab notebook: autonomous blog-writing agent
│   ├── direct_api_client.py
│   ├── node_client.js     # Node.js demo (built-in fetch)
│   └── python_client.py   # Python MCP stdio demo
└── .well-known/
    └── mcp.json           # MCP discovery document
```

---

## Quick Start

### Run locally (recommended for development)

```bash
npm install
npm start
```

### Run via npx (from GitHub)

The package is **not published on npm**; `npx` installs it straight from this GitHub repository. The `prepare` script compiles TypeScript to `dist/` during install, so nothing needs to be built by hand. The server fetches live data from `https://skinguide.beauty/api`.

```bash
npx -y github:robertozerbini/skinguide-mcp-server#v1.2.0
```

The package has a single executable (`skinguide`), so `npx` runs it without a `--package` flag. The first run takes a little longer while it installs and compiles.

### Run with Docker

```bash
docker build -t skinguide-mcp .
docker run -i --rm skinguide-mcp
```

### Connect to Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "skinguide": {
      "command": "npx",
      "args": ["-y", "github:robertozerbini/skinguide-mcp-server#v1.2.0"]
    }
  }
}
```

### Connect to Cursor

Edit `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "skinguide": {
      "command": "npx",
      "args": ["-y", "github:robertozerbini/skinguide-mcp-server#v1.2.0"]
    }
  }
}
```

### Connect via VS Code with GitHub Copilot

Edit `.vscode/mcp.json`:

```json
{
  "servers": {
    "skinguide": {
      "type": "stdio",
      "command": "node",
      "args": ["dist/index.js"]
    }
  }
}
```

### Verify

```bash
curl https://skinguide.beauty/.well-known/mcp.json
```

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `LIVE_API_URL` | `https://skinguide.beauty/api` | Base URL for the live SkinGuide API |
| `SKINGUIDE_FUNCTIONS_URL` | `https://us-central1-vanity-e971f.cloudfunctions.net` | Base URL for the Cloud Functions that serve reviews, product ingredients and ingredient info |
| `SKINGUIDE_AUTH_TOKEN` | *(unset)* | Optional, **local single-user use only**. Firebase ID token for a signed-in SkinGuide account. When it is set, the server also registers `submit_test_answers`; when it is unset, that tool is not offered at all. Every other tool reads public data and works without it. See [submit_test_answers](#submit_test_answers). |

> **Never set `SKINGUIDE_AUTH_TOKEN` on a shared or hosted deployment.** The token identifies one SkinGuide account, and every caller of a server that holds it would submit test answers as, and save results to, that account.

### Product links

A product's `link` field, when present, is a retailer page (usually Amazon) and may be an affiliate link: SkinGuide may earn a commission on purchases made through it. Results that carry product links include a one-line `_link_disclosure` that clients can show alongside them. The server instructs clients to include each product's link whenever they present that product, alongside the `_link_disclosure`.

---

## Tool Reference and Examples

All tools are invoked by the MCP client (Claude, Cursor, VS Code) over stdio. The JSON-RPC 2.0 envelope used internally:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "<tool_name>",
    "arguments": {}
  }
}
```

### list_skin_types

List all 16 Baumann skin types. Input: none.

Response excerpt:

```json
{
  "skinTypes": [
    {
      "code": "DSPW",
      "name": "Dry, Sensitive, Pigmented, Wrinkled",
      "category": "dry-sensitive",
      "difficulty": 5,
      "description": "The most complex skin type. Needs rich hydration, anti-inflammatory care, brightening, and anti-aging support simultaneously."
    },
    {
      "code": "DSNW",
      "name": "Dry, Sensitive, Non-pigmented, Wrinkled",
      "category": "dry-sensitive",
      "difficulty": 4,
      "description": "Dry and sensitive with visible aging but even tone. Prioritise deep hydration, barrier repair, and anti-aging actives."
    }
  ],
  "total": 16
}
```

_(14 more types omitted — all 16 returned in the real response)_

### get_product_types

List all available product categories. Input: none.

```json
{
  "productTypes": [
    { "id": "Acne Treatment" },
    { "id": "Anti-age Product" },
    { "id": "Anti-inflammatory Product" },
    { "id": "Antioxidant Serum" },
    { "id": "Cleanser" },
    { "id": "Eye Cream" },
    { "id": "Facial Water" },
    { "id": "Foundation" },
    { "id": "Mask" },
    { "id": "Moisturizer" },
    { "id": "Moisturizer Night" },
    { "id": "Oil-control Product" },
    { "id": "Scrub" },
    { "id": "Self-tanning" },
    { "id": "Skin Lightener" },
    { "id": "Sunscreen" }
  ],
  "total": 16
}
```

### get_skin_type_info

Input: `skinType` (string, required) — 4-letter Baumann code, e.g. `OSPT`, `DRNT`, `DSPW`.

Response:

```json
{
  "code": "OSPT",
  "name": "Oily, Sensitive, Pigmented, Tight",
  "category": "oily-sensitive",
  "difficulty": 4,
  "description": "Very common in teens and young adults. Oily, acne-prone, and sensitive with post-inflammatory dark spots."
}
```

### search_products

> **Tip:** If `total=0`, retry with fewer filters. If `ingredient` returns 0, try `keyword=<ingredient_name>` instead — many products have incomplete ingredient data. `skinType` must be a 4-letter Baumann code (e.g. `OSPT`), not natural language.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `type` | string | Product category — one of the 16 values returned by `get_product_types` |
| `skinType` | string | 4-letter Baumann code, e.g. `OSPT`. Do NOT use natural language like "oily". |
| `od` | "O" or "D" | Oily or Dry axis |
| `sr` | "S" or "R" | Sensitive or Resistant axis |
| `pn` | "P" or "N" | Pigmented or Non-pigmented axis |
| `wt` | "W" or "T" | Wrinkled or Tight axis |
| `brand` | string | Filter by brand name (partial match, case-insensitive). E.g. `CeraVe`, `La Roche`. |
| `keyword` | string | Search keyword matched against product name and tags. Use as fallback when `ingredient` returns 0. |
| `ingredient` | string | Exact text match against the stored ingredient list. Returns 0 when data is incomplete — use `keyword` instead. |
| `budget` | number | Maximum price in dollars (use 5, 10, 20, 50, 100, or 101 for over $100) |
| `country` | "US" or "AE" | Country market filter. Defaults to `US`. Aliases: UAE→AE, USA→US. |
| `sort` | "price-asc", "price-desc" or "rating-desc" | Optional. Omit it for the fast default order (lowest price first). `rating-desc` is slow (about 10s or more) and only a few hundred products have ratings |
| `limit` | integer | Max results, 1–50 (default 50) |

When `ingredient` is used, the response includes `available_without_ingredient_filter` — the number of products that matched all other filters before the ingredient check. If that value is > 0 but `total` is 0, retry with `keyword` instead.

Example — oily + sensitive skin (`od=O`, `sr=S`), budget $30:

```json
{ "od": "O", "sr": "S", "budget": 30, "limit": 5 }
```

Example — search by skin type with ingredient fallback to keyword:

```json
{ "skinType": "OSPT", "keyword": "niacinamide", "limit": 10 }
```

Response:

`total` is the number of matching products across the whole catalog; `returned` is how many are in this response (at most `limit`). All filters are applied by the SkinGuide API.

Each product's `id` is a 32-character hex string. Pass it unchanged as `product_id` to `get_product_reviews` and `get_product_ingredients`. Product fields are passed through from the live API, so the category is in `category` (not `type`). The excerpt below is from a live response; values change as the catalog and prices are refreshed.

```json
{
  "total": 8873,
  "returned": 1,
  "query": { "type": "all", "brand": null, "skinType": null, "od": "O", "sr": "S", "pn": null, "wt": null, "budget": 30, "keyword": null, "ingredient": null },
  "products": [
    {
      "id": "63edd23a257fd7df5212867be411cd02",
      "name": "Age Perfect 4-in-1 Tinted Face Balm Foundation with Firming Serum, Deep 20, 0.61 Ounce",
      "brand": "L'Oreal Paris",
      "category": "Foundation",
      "price": 1.52,
      "currency": "$",
      "country": "US",
      "sizeLabel": "0.61 oz",
      "image": "https://m.media-amazon.com/images/I/71LdS8U9N8L._AC_UL320_.jpg",
      "link": "https://www.amazon.com/dp/B09HLB78JP/?tag=robertoz-20",
      "isVegan": false,
      "skinTypes": ["ORNT", "ORNW", "ORPT", "ORPW", "OSNT", "OSNW", "OSPT", "OSPW"],
      "avg_rating": 0,
      "review_count": 0,
      "ingredients": []
    }
  ]
}
```

### get_routine

Get the step-by-step skincare routine for a Baumann skin type.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `skinType` | string, **required** | 4-letter Baumann code, e.g. `OSPT` |
| `gender` | "male" or "female" | Optional — filter steps by gender |
| `timeOfDay` | "AM" or "PM" | Optional — filter to morning or evening steps |

Example — AM routine for OSPT:

```json
{ "skinType": "OSPT", "timeOfDay": "AM" }
```

Response (excerpt from a live response; some steps omitted):

```json
{
  "skinType": "OSPT",
  "title": "💫 OSPT Skin Type: The Balancer",
  "url": "https://skinguide.beauty/routine/OSPT",
  "routineDescription": "...",
  "steps": [
    { "step": 1, "productType": "Cleanser",       "action": "Wash with cleanser",                                   "timeOfDay": "AM", "gender": "All" },
    { "step": 3, "productType": "Skin Lightener", "action": "Apply a skin lightener",                               "timeOfDay": "AM", "gender": "All" },
    { "step": 4, "productType": "Acne Treatment", "action": "Apply a benzoyl peroxide product to acne-prone areas", "timeOfDay": "AM", "gender": "All" },
    { "step": 6, "productType": "Sunscreen",      "action": "Apply sunscreen",                                      "timeOfDay": "AM", "gender": "All" },
    { "step": 7, "productType": "Foundation",     "action": "Apply SPF-containing makeup",                          "timeOfDay": "AM", "gender": "Women" }
  ],
  "total": 7
}
```

Each step's `productType` is one of the `get_product_types` categories, so it can be passed as `type` to `search_products` or `compare_products`.

---

### get_brands

Get the skincare brands in the catalog. The full list has several thousand entries, so pass the optional `query` (case-insensitive substring) to narrow it.

| Parameter | Type | Description |
|---|---|---|
| `query` | string | Optional — e.g. `"cera"` |

Response (unfiltered):

```json
{
  "total": 5986,
  "brands": [
    "Acure",
    "Biossance",
    "CeraVe",
    "Clean & Clear",
    "La Roche-Posay",
    "Neutrogena"
  ]
}
```

---

### get_test_questions

Get all SkinGuide skin type quiz questions. Input: none.

Returns the 15 questions, each tagged with its skin dimension (`section`: `O_D`, `S_R`, `P_N`, `W_T`) and answer options with numeric scores. Source: `GET https://skinguide.beauty/api/testQuestions`.

Response excerpt:

```json
{
  "questions": [
    {
      "id": "0",
      "section": "O_D",
      "text": "How does your skin generally feel and look throughout the day (including after cleansing, without moisturizer, facial shine, and pore visibility)?",
      "options": [
        { "text": "Very Dry: Feels very dry, flaky, or cracks without moisturizer; ...", "score": 8 },
        { "text": "Balanced: Feels tight but not flaky, ...", "score": 16 }
      ]
    }
  ],
  "total": 15,
  "sections": ["O_D", "S_R", "P_N", "W_T"],
  "sectionLabels": { "O_D": "Oily vs. Dry", "S_R": "Sensitive vs. Resistant", "P_N": "Pigmented vs. Non-Pigmented", "W_T": "Wrinkled vs. Tight" }
}
```

---

### submit_test_answers

Submit answers for the skin type test and receive the computed 4-letter skin type code.

> **Requires a signed-in SkinGuide account, and is only registered when `SKINGUIDE_AUTH_TOKEN` is set.** The live endpoint (`POST https://skinguide.beauty/api/submitTestAnswers`) returns 401 without a Firebase ID token and saves the result to that user's profile. The server reads the token from the `SKINGUIDE_AUTH_TOKEN` environment variable; without it the tool is not listed, and users should take the test at [skinguide.beauty](https://skinguide.beauty). The score-to-type thresholds are stored server-side, so the tool does not compute the type locally. This is for local, single-user stdio use: never set the token on a shared or hosted deployment.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `answers` | array | One entry per question: `{ "questionId": "0", "value": 3 }` |

Send all 15 answers. `questionId` is the `id` returned by `get_test_questions`, and `value` is the `score` of the selected option.

Example:

```json
{
  "answers": [
    { "questionId": "0", "value": 3 },
    { "questionId": "1", "value": 2 }
  ]
}
```

Response:

```json
{
  "skinType": "OSPT",
  "scores": { "O_D": 3.2, "S_R": 2.8, "P_N": 3.5, "W_T": 1.1 },
  "acne": true,
  "darkSpots": false
}
```

---

### get_product_reviews

Get user reviews for a specific product. Source: the `productReviews` Cloud Function (`https://us-central1-vanity-e971f.cloudfunctions.net/productReviews?product_id=<id>`), because reviews are not behind the `skinguide.beauty/api` routes.

> `sort=rating` currently fails upstream (HTTP 500). When that happens the tool fetches reviews newest-first, sorts them by rating locally, and adds a `_note` saying so.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `product_id` | string, **required** | The product ID as returned by `search_products` |
| `sort` | "recent" or "rating" | Sort order — newest first (default) or highest rated first |
| `limit` | number | Max reviews to return (default 50, max 100) |

Example:

```json
{ "product_id": "0be8e8e29fe881af821bed6979799c32", "limit": 10 }
```

Response:

```json
{
  "product_id": "0be8e8e29fe881af821bed6979799c32",
  "product_name": null,
  "avg_rating": null,
  "review_count": null,
  "total": 1,
  "reviews": [
    {
      "reviewId": "0be8e8e29fe881af821bed6979799c32_...",
      "rating": 5,
      "comment": "I have dry, slightly sensitive skin, and this Hydro Jelly Fruit Mask was such a pleasant surprise...",
      "userSkinType": "DSNW",
      "userAgeRange": "35–44",
      "createdAt": "2026-05-05T03:27:45.446Z"
    }
  ]
}
```

---

### get_product_ingredients

Get the full ingredient list for a specific product. Source: the `productIngredients` Cloud Function (`…cloudfunctions.net/productIngredients?product_id=<id>`).

> At the time of writing the live function returns ingredient names only. If an entry ever carries a `detail` object, the server passes through only the same structured fields as `get_ingredient_info` (never prose) and adds a `_data_credit`. Use `get_ingredient_info` for an ingredient's functions and ratings.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `product_id` | string, **required** | The product ID as returned by `search_products` |

Example:

```json
{ "product_id": "f839d81fabc8bfd2662226c7579738a7" }
```

Response (excerpt):

```json
{
  "product_id": "f839d81fabc8bfd2662226c7579738a7",
  "total": 74,
  "ingredients": [
    { "name": "Aqua" }
  ]
}
```

---

### get_ingredient_info

Look up detailed information about a cosmetic ingredient. Pass `slug` (kebab-case) or `name` (label text); at least one is required. Source: the `ingredientInfo` Cloud Function (`…cloudfunctions.net/ingredientInfo?name=<name>` or `?slug=<slug>`). An unknown ingredient returns `found: false`.

> **Data credit.** Only structured fields are returned: functions, comedogenicity, irritancy, the editorial rating (`our_take`), and also-called names. They come from [Incidecoder](https://incidecoder.com) (now INKEEDecoder), and `_data_credit` says so. The catalog's prose `description` and `quick_facts` are Incidecoder's text and are deliberately **not** returned. This follows skinguide.beauty's own rule: "Functions and safety ratings sourced from Incidecoder." When you present these fields, credit Incidecoder with the `source_url`.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `slug` | string | Kebab-case slug, e.g. `"niacinamide"` or `"hyaluronic-acid"` |
| `name` | string | Label name, e.g. `"Niacinamide"` or `"Hyaluronic Acid"` |

Example:

```json
{ "slug": "niacinamide" }
```

Response:

```json
{
  "found": true,
  "ingredient": {
    "name": "Niacinamide",
    "slug": "niacinamide",
    "also_called": "vitamin B3, nicotinamide",
    "what_it_does": "cell-communicating ingredient, skin brightening, anti-acne, ...",
    "all_functions": "smoothing",
    "comedogenicity": null,
    "irritancy": null,
    "our_take": "superstar",
    "source_url": "https://incidecoder.com/ingredients/niacinamide"
  },
  "_data_credit": "Functions and safety ratings sourced from Incidecoder (now INKEEDecoder): https://incidecoder.com/ingredients/niacinamide. Ingredient descriptions are not included.",
  "_source": "skinguide.beauty",
  "_note": "Ingredient data is served by skinguide.beauty, but these fields come from Incidecoder (INKEEDecoder). ..."
}
```

---

### compare_products

Return the top-N products of a given category structured for side-by-side comparison.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `type` | string, **required** | Product category (same enum as `search_products`) |
| `skinType` | string | 4-letter Baumann code to filter the pool |
| `country` | "US" or "AE" | Country market. Defaults to `US`. |
| `budget` | number | Maximum price per product |
| `sortBy` | "rating" or "price" | Optional. Omit it for the fast default (lowest price first). `rating` is slow (about 10s) and few products are rated. |
| `limit` | integer 2–5 | Number of products to return. Defaults to 3. |

Example:

```json
{ "type": "Cleanser", "skinType": "OSPT", "country": "US", "limit": 3 }
```

Response:

```json
{
  "type": "Cleanser",
  "skinType": "OSPT",
  "country": "US",
  "sortBy": "default",
  "total": 3,
  "products": [
    { "id": "622eb30e541627f1a0f6539b70c21a6e", "name": "Face Cleansing Bar - Fragrance Free - 3.5 oz", "brand": "Neutrogena", "category": "Cleanser", "price": 2.97, ... },
    { "id": "728093386e30397b4a7a04a8f4fb1f02", "name": "Original Transparent Facial Cleansing Bar, ...", "brand": "Neutrogena", "category": "Cleanser", "price": 2.97, ... },
    { "id": "edf6dd5179e226468873b92fa327196d", "name": "Face Cleansing Bar - Fragrance Free - 3.5 oz - 2 pk", "brand": "Neutrogena", "category": "Cleanser", "price": 2.97, ... }
  ]
}
```

---

### build_routine

Build a complete skincare routine for a Baumann skin type with ranked product candidates per step and a cost summary.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `skinType` | string, **required** | 4-letter Baumann code |
| `budget` | number | Budget cap (interpretation depends on `budgetMode`) |
| `budgetMode` | "per-product" or "total" | `per-product` (default) caps each step independently; `total` allocates greedily across all steps |
| `country` | "US" or "AE" | Country market. Defaults to `US`. |
| `sortBy` | "rating" or "price" | Candidate sort within each step. Omit it for the fast default (lowest price first). `rating` is slow (about 10s per step). |
| `gender` | "male" or "female" | Restrict to gendered steps. Omit for all. |
| `timeOfDay` | "AM" or "PM" | Restrict to morning or evening steps. Omit for both. |
| `limit` | integer 1–5 | Candidate products per step. Defaults to 3. |

Example — AM routine for OSPT, max $30 per product:

```json
{ "skinType": "OSPT", "timeOfDay": "AM", "budget": 30, "budgetMode": "per-product", "limit": 2 }
```

Response:

```json
{
  "skinType": "OSPT",
  "country": "US",
  "budgetMode": "per-product",
  "budgetCap": 30,
  "totalSteps": 7,
  "estimatedMinCost": ...,
  "steps": [
    {
      "step": 1,
      "productType": "Cleanser",
      "action": "Cleanse",
      "timeOfDay": "AM",
      "lowestPrice": 2.97,
      "candidates": [
        { "id": "622eb30e541627f1a0f6539b70c21a6e", "name": "Face Cleansing Bar - Fragrance Free - 3.5 oz", "price": 2.97, ... },
        { "id": "728093386e30397b4a7a04a8f4fb1f02", "name": "Original Transparent Facial Cleansing Bar, ...", "price": 2.97, ... }
      ]
    }
  ]
}
```

---

### get_skin_type_image

> ⚠️ This tool is available in the server but is **not exposed** in the current MCP discovery document. It can be re-enabled by adding it back to `.well-known/mcp.json` and `src/index.ts`.

Get illustration image URL(s) for a Baumann skin type. Returns portrait images (hosted on Firebase Storage) representing the skin type across different ethnicities.

Input parameters:

| Parameter | Type | Description |
|---|---|---|
| `skinType` | string, **required** | 4-letter Baumann code, e.g. `OSPT` |
| `race` | "Asian", "Black", "Latin", or "White" | Optional — filter to a specific ethnicity. Omit for all four. |

## Baumann Skin Type System

> SkinGuide's 16 skin types follow the four-axis framework described by dermatologist Dr. Leslie Baumann. SkinGuide is independent and is not affiliated with, licensed by, or endorsed by Dr. Baumann or Skin Type Solutions.

The framework classifies skin along four binary axes:

| Axis | Options | Meaning |
|---|---|---|
| O/D | O = Oily, D = Dry | Sebum production |
| S/R | S = Sensitive, R = Resistant | Skin reactivity |
| P/N | P = Pigmented, N = Non-pigmented | Pigmentation tendency |
| W/T | W = Wrinkled, T = Tight | Aging / wrinkle tendency |

Combined: 16 unique types (DRNT = easiest, DSPW = most complex).

### All 16 Types

| Code | Name | Category | Difficulty |
|---|---|---|---|
| DRNT | Dry, Resistant, Non-pigmented, Tight | dry-resistant | 1 |
| DRNW | Dry, Resistant, Non-pigmented, Wrinkled | dry-resistant | 2 |
| DRPT | Dry, Resistant, Pigmented, Tight | dry-resistant | 2 |
| DRPW | Dry, Resistant, Pigmented, Wrinkled | dry-resistant | 3 |
| DSNT | Dry, Sensitive, Non-pigmented, Tight | dry-sensitive | 2 |
| DSNW | Dry, Sensitive, Non-pigmented, Wrinkled | dry-sensitive | 4 |
| DSPT | Dry, Sensitive, Pigmented, Tight | dry-sensitive | 3 |
| DSPW | Dry, Sensitive, Pigmented, Wrinkled | dry-sensitive | 5 |
| ORNT | Oily, Resistant, Non-pigmented, Tight | oily-resistant | 1 |
| ORNW | Oily, Resistant, Non-pigmented, Wrinkled | oily-resistant | 2 |
| ORPT | Oily, Resistant, Pigmented, Tight | oily-resistant | 2 |
| ORPW | Oily, Resistant, Pigmented, Wrinkled | oily-resistant | 3 |
| OSNT | Oily, Sensitive, Non-pigmented, Tight | oily-sensitive | 3 |
| OSNW | Oily, Sensitive, Non-pigmented, Wrinkled | oily-sensitive | 4 |
| OSPT | Oily, Sensitive, Pigmented, Tight | oily-sensitive | 4 |
| OSPW | Oily, Sensitive, Pigmented, Wrinkled | oily-sensitive | 5 |

---

## AI Agent Integration

The MCP server communicates over stdio and works with any AI client that supports MCP. Configure it as shown in the [Quick Start](#quick-start) section above.

For a deeper look at the JSON-RPC 2.0 request/response format used over the wire, see the demo clients in the `examples/` directory.

An agent skill that teaches AI agents when and how to use these tools (the source of the Agensi listing) lives in [`agensi-skill/`](agensi-skill/).

---

## Google Colab Notebook

A Jupyter notebook demonstrating an AI agent that writes blog posts using SkinGuide:

```
examples/blogcreation.ipynb
```

**Features:**
- Runs natively in Google Colab
- Uses LangChain + LangGraph to create an autonomous agent
- Bridges MCP server stdio with OpenAI GPT-4o for real-time product research
- Generates Markdown blog posts with real skincare recommendations

**Usage:**
1. Open the notebook in [Google Colab](https://colab.research.google.com/)
2. Add your `OPENAI_API_KEY` to Colab Secrets
3. Clone/mount the repo and run cells sequentially
4. Modify the `user_topic` variable to generate custom blog posts

---

## Direct API Usage (Python)

You can also call the live API directly without the MCP server. The API accepts POST requests with JSON payload:

```python
import requests
import json

url = "https://skinguide.beauty/api/products"

payload = {
    "type": "Moisturizer Day",
    "od": "D",              # Dry
    "sr": "S",              # Sensitive
    "budget": 20,
    "country": "US",
    "limit": 20
}

response = requests.post(url, json=payload)

print("Status Code:", response.status_code)
print("Response:", json.dumps(response.json(), indent=2))
```

**Supported parameters:**

| Parameter | Type | Description |
|---|---|---|
| `type` | string | Product category (see `get_product_types` for full list) |
| `country` | `"US"` or `"UAE"` | Country for product availability |
| `od` | `"O"` or `"D"` | Oily or Dry |
| `sr` | `"S"` or `"R"` | Sensitive or Resistant |
| `pn` | `"P"` or `"N"` | Pigmented or Non-pigmented |
| `wt` | `"W"` or `"T"` | Wrinkled or Tight |
| `budget` | number | Maximum price in dollars (5, 10, 20, 50, 100, or 101 for over $100) |
| `limit` | number | Maximum number of results (default 50) |

---

## Example Clients

Three demo clients are included in the `examples/` directory:

```bash
# Direct API client (stdlib only — no Node.js required, works in Colab)
python3 examples/direct_api_client.py

# MCP stdio clients (require Node.js + npm install)
node examples/node_client.js
python3 examples/python_client.py
```

---

## API Discovery

```
GET https://skinguide.beauty/.well-known/mcp.json
```

The document describes server name, version, URL, transport options, and all tools with full JSON Schema input/output definitions — ready for AI agent auto-discovery.

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Commit: `git commit -m 'feat: add my feature'`
4. Push and open a PR

Please follow [Conventional Commits](https://www.conventionalcommits.org/).

---

## License

MIT — © SkinGuide · [skinguide.beauty](https://skinguide.beauty/)
