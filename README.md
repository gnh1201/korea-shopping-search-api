# 🇰🇷 Korea Shopping Search API

A unified and marketplace-agnostic product search API for Korean online shopping platforms.

The **Korea Shopping Search API** provides structured product search results based on a keyword query.
It delivers normalized JSON data suitable for integration with web services, applications, AI systems, analytics pipelines, and search platforms.

---

## 🚀 Base URL

```
https://bts.wiki/api/v1
```

---

## 📦 Endpoint

### `GET /products/search`

Search for products using a keyword.

---

## 🔎 Query Parameters

| Parameter | Type   | Required | Description                          |
| --------- | ------ | -------- | ------------------------------------ |
| `keyword` | string | Yes      | Search keyword (UTF-8, URL-encoded). |

---

## 🧪 Example Request

```bash
curl "https://bts.wiki/api/v1/products/search?keyword=%EB%AC%BC"
```

Decoded keyword: `"물"` (water)

---

## ✅ Example Response

```json
{
  "ok": true,
  "keyword": "물",
  "count": 10,
  "items": [
    {
      "source": "marketplace",
      "name": "Premium Mineral Water 500ml (100 Pack)",
      "link": "https://example.com/product/123",
      "image": "https://example.com/image.jpg",
      "price": 119400
    }
  ]
}
```

---

## 📘 Response Schema

### Root Object

| Field     | Type    | Description              |
| --------- | ------- | ------------------------ |
| `ok`      | boolean | Indicates success status |
| `keyword` | string  | Original search keyword  |
| `count`   | number  | Number of returned items |
| `items`   | array   | List of product objects  |

---

### Item Object

| Field    | Type   | Description            |
| -------- | ------ | ---------------------- |
| `source` | string | Marketplace identifier |
| `name`   | string | Product title          |
| `link`   | string | Product detail URL     |
| `image`  | string | Product image URL      |
| `price`  | number | Product price in KRW   |

---

## ❌ Error Response

```json
{
  "ok": false,
  "message": "Invalid keyword parameter"
}
```

---

## 📡 HTTP Status Codes

| Code | Meaning                   |
| ---- | ------------------------- |
| 200  | Success                   |
| 400  | Invalid request parameter |
| 429  | Rate limit exceeded       |
| 500  | Internal server error     |
| 502  | Upstream service error    |

---

## 🛠 Design Principles

* Marketplace-agnostic response format
* Stable JSON structure
* UTF-8 keyword support
* Minimal and integration-friendly schema
* Suitable for AI, SEO, SERP, and data processing systems

---

## 💱 Currency

All prices are returned in **KRW (₩)**.

---

## 🔗 Try It Out — Live Search

You can test the API via the web interface:

👉 [https://bts.wiki/?keyword=물](https://bts.wiki/?keyword=물)

*(Replace `물` with any keyword you want to search for.)*

---

## 📄 License

The Korea Shopping Search API is provided free of charge without any conditions.
No authentication is required, and both personal and commercial use are permitted.
To the maximum extent permitted by applicable law, this API is provided "as is" without warranty of any kind, express or implied, and the provider shall not be liable for any direct, indirect, incidental, special, or consequential damages arising out of or in connection with the use of this API.
