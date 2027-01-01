# Malls.com Data API

Store addresses, shopping mall tenants, mall profiles, new projects and store closures as JSON. Built on the Malls.com database: 8,200+ shopping centers in 90+ countries and territories, 25,000+ brands and 230,000+ store records.

> **Beta, in development.** This repository describes the planned first version. The address `api.malls.com` does not answer yet, and details can still change. Pilot keys are issued on request: [request access](https://www.malls.com/databases/#api-request).

**Documentation:** https://www.malls.com/api/

## What you can ask

- all stores of a brand in a country, state or city
- all tenants of a shopping center, with floor and phone where held
- stores within a radius of a point, the closest first
- the profile of a center: address, type, class, GLA, operator, owner, hours
- centers under construction and planned
- store closures, checked against a second source, with dates and reasons

## Example

```bash
# the id of a brand, free
curl -H "Authorization: Bearer $MALLS_KEY" \
  "https://api.malls.com/v1/brands?q=levis"

# its stores in Texas, one credit per store
curl -H "Authorization: Bearer $MALLS_KEY" \
  "https://api.malls.com/v1/stores?country=US&state=TX&brand_id=BRAND_ID"
```

```json
{
  "store_id": "st_9QX4TB7K2M9Q",
  "brand": { "brand_id": "br_7K2M9QX4T8WD", "name": "Example Brand" },
  "category": "Fashion",
  "mall": { "mall_id": "ml_4T8XWD9QX4TB", "name": "Example Galleria", "city": "Houston", "state": "TX", "country": "US" },
  "address": { "line": "100 Example Rd", "city": "Houston", "state": "TX", "postal_code": "77000", "country": "US", "precision": "mall" },
  "location": { "lat": 29.7, "lng": -95.4, "precision": "mall" },
  "position_in_mall": { "level": "Level 2", "zone": null, "unit": null, "near": "Example Department Store" },
  "status": "open",
  "last_confirmed": "2026-12-22"
}
```

The store is invented and some fields are left out. All fields are in [`openapi.json`](openapi.json).

## Methods

| Method | Answer | Credits |
| --- | --- | --- |
| `GET /stores` | Stores by brand, mall, state, city or distance | 1 per store |
| `GET /stores/{store_id}` | One store | 1 |
| `GET /malls` | Search for a mall and its id | Free |
| `GET /malls/{mall_id}` | Mall profile | 5 |
| `GET /brands` | Search for a brand and its id | Free |
| `GET /changes` | Store closures with dates | 1 per closure |
| `GET /usage` | Balance and limits of the key | Free |

## Files

- [`openapi.json`](openapi.json): OpenAPI 3.1, a copy of https://www.malls.com/api/openapi.json
- [`apis.json`](apis.json): the index that API directories read

- [`docs/`](docs): a page for GitHub Pages with an open dataset, see below

## Open dataset

[`docs/`](docs) holds a small dataset that is separate from the API: which of 41 store brands share the same malls, in 71 large US malls, as of December 28, 2026. Two CSV files and a page with a searchable table. License: CC BY 4.0. Archived copy: [10.5281/zenodo.25768130](https://doi.org/10.5281/zenodo.25768130).

## Use of the data

Prepaid credits, no subscription. Storage is allowed while the agreement is active. Resale and public redistribution need a written license. Apart from the open dataset in `docs/`, this repository holds the description of the API, not the data.

Questions: sales@malls.com
