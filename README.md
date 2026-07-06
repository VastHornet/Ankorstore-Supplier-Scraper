[Ankorstore Supplier Scraper](https://apify.com/shahidirfan/Ankorstore-Supplier-Scraper?fpr=data)

# Ankorstore Supplier Scraper ⚡

Extract comprehensive wholesale product data from Ankorstore.com **10-50x faster** with structured, reliable extraction. Collect product names, brand information, pricing details, and supplier badges quickly and consistently. Ideal for retail sourcing, market research, and competitive analysis.

## 🚀 What's New: Performance Improvements

This actor delivers dramatically faster and more reliable extraction compared to older approaches that relied on full page rendering:

- ⚡ **10-50x Speed Increase** — Collect thousands of products in minutes instead of hours
- 💰 **Lower Costs** — Efficient network usage reduces compute overhead
- 🎯 **Better Reliability** — Structured responses mean fewer missing fields and more consistent results
- 📊 **Rich Filtering** — Price ranges, brands, categories, and more

## Features

- **Lightning Fast** — API-based extraction is 10-50x faster than browser scraping
- **Complete Product Data** — Extract product names, brands, MSRP prices, and images
- **Badge Detection** — Identify bestsellers, new arrivals, and proven success products
- **Advanced Filtering** — Filter by price range, brand names, and product badges
- **Multi-Category Support** — Scrape single or multiple categories simultaneously
- **Search Capability** — Search for specific products by keywords
- **Language Support** — Available in English, French, German, Spanish, Italian, Dutch
- **Structured Output** — Clean, organized JSON data ready for analysis

## Use Cases

### Wholesale Product Sourcing

Discover unique wholesale products from independent brands across Europe. Find products across 10+ categories with transparent MSRP pricing for your retail store.

### Market Research

Analyze Ankorstore's product catalog trends, pricing strategies, and popular brands. Collect large datasets quickly for comprehensive market analysis.

### Competitive Analysis

Track wholesale product offerings and pricing across different suppliers. Monitor bestsellers and new product trends to understand market dynamics.

### Supplier Discovery

Build comprehensive databases of suppliers and brands available on Ankorstore. Maintain up-to-date information on product availability and pricing.

---

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `startUrl` | String | Yes | — | Ankorstore category, brand, or search URL to scrape |
| `searchQuery` | String | No | `""` | Optional query override for search URLs |
| `resultsWanted` | Integer | No | `100` | Maximum number of products to collect (1-10,000) |
| `language` | String | No | `"en"` | Product catalog language (en, fr, de, es, it, nl) |
| `minPrice` | Number | No | — | Filter products by minimum MSRP price in euros |
| `maxPrice` | Number | No | — | Filter products by maximum MSRP price in euros |
| `onlyBestsellers` | Boolean | No | `false` | Only collect products marked as bestsellers |
| `onlyNew` | Boolean | No | `false` | Only collect products marked as new arrivals |
| `proxyConfiguration` | Object | No | Residential | Proxy settings (Residential recommended for Cloudflare) |

Country targeting and API page size are managed internally by the actor at runtime.

---

## Output Data

Each product in the dataset contains:

| Field | Type | Description |
| --- | --- | --- |
| `productName` | String | Product title/name |
| `brandName` | String | Brand or supplier name |
| `brandId` | Integer | Unique brand identifier |
| `productId` | String | Unique product identifier |
| `productUrl` | String | Direct link to product page |
| `brandUrl` | String | Direct link to brand/supplier page |
| `msrp` | Number | Manufacturer's Suggested Retail Price (€) |
| `wholesalePrice` | Number | Wholesale price (null without authentication) |
| `currency` | String | Currency code (usually EUR) |
| `imageUrl` | String | Product image URL |
| `isBestseller` | Boolean | Whether product is marked as brand's bestseller |
| `isNew` | Boolean | Whether product is marked as new |
| `isProvenSuccess` | Boolean | Whether product has "Proven Success" badge |
| `outOfStock` | Boolean | Whether product is currently out of stock |
| `discount` | String | Discount percentage (if applicable) |
| `tags` | Array | Product tags |

---

## Usage Examples

### Category URL Scraping

```
{
  "startUrl": "https://www.ankorstore.com/shop/beauty-wellness-1279/bath-shower-1280",
  "resultsWanted": 50,
  "language": "en"
}
```

### Brand URL Scraping

```
{
  "startUrl": "https://www.ankorstore.com/brand/la-savonnerie-du-pilon-du-roy-3118",
  "resultsWanted": 100,
  "language": "en"
}
```

### Search-Based Collection

Search for specific products:

```
{
  "startUrl": "https://www.ankorstore.com/search?q=soap",
  "searchQuery": "organic soap",
  "resultsWanted": 100,
  "minPrice": 5,
  "maxPrice": 50
}
```

### Filtered Collection

Collect only bestsellers within a price range:

```
{
  "startUrl": "https://www.ankorstore.com/shop/beauty-wellness-1279/bath-shower-1280",
  "onlyBestsellers": true,
  "minPrice": 10,
  "maxPrice": 30,
  "resultsWanted": 100
}
```

---

## Sample Output

```
{
  "productId": 171730,
  "productUuid": "1eb55b0f-c464-6200-9ed2-de180edaec6a",
  "productName": "Marseille liquid soap with shea butter, 500 ml",
  "productUrl": "https://www.ankorstore.com/brand/la-savonnerie-du-pilon-du-roy-3118/savon-liquide-de-marseille-karite-500-ml-171730",
  "imageUrl": "https://cdn.ankorstore.com/products/images/171730-47ccfda737ff0e.jpg",
  "brandId": 3118,
  "brandName": "La Savonnerie du Pilon du Roy",
  "brandUrl": "https://www.ankorstore.com/brand/la-savonnerie-du-pilon-du-roy-3118",
  "brandCountryCode": "FR",
  "msrp": 16.9,
  "wholesalePrice": 6,
  "originalWholesalePrice": 6,
  "discount": null,
  "currency": "EUR",
  "isBestseller": false,
  "isNew": false,
  "isProvenSuccess": false,
  "outOfStock": false,
  "tags": ["Cruelty free", "Vegan"],
  "_source": "ankorstore-api",
  "_scrapedAt": "2026-01-28T10:30:00.000Z"
}
```

---

## Finding Category IDs

Category IDs can be found in Ankorstore URLs:

```
https://www.ankorstore.com/shop/beauty-wellness-1279/bath-shower-1280
                                                                    ^^^^
                                                              Category ID: 1280
```

**Popular Categories:**

- Bath & Shower: `1280`
- Beauty & Wellness: `1279`
- Home & Kitchen: Various IDs
- Fashion & Accessories: Various IDs

---

## Performance & Speed

### API vs DOM Comparison

| Metric | API Method (This Actor) | Traditional DOM Parsing |
| --- | --- | --- |
| 100 products | ~30 seconds | ~5-10 minutes |
| 1000 products | ~2-3 minutes | ~30-60 minutes |
| Compute units | Low | High |
| Reliability | Very High | Medium |
| Data quality | Perfect | Selector-dependent |

### Why is it faster?

1. **Direct API Access** - No browser rendering, JavaScript execution, or DOM parsing
2. **Structured Data** - JSON responses are immediate and complete
3. **Efficient Pagination** - Fetch 100 products per request vs clicking through pages
4. **No Resource Loading** - Bypass images, CSS, and other assets

---

## Notes & Limitations

- **Anti-bot protections** may be present on the website; using reliable residential proxies is recommended for large-scale runs.
- **Rate limits** may apply — use respectful delays and modest concurrency during testing.
- **Wholesale prices** often require authenticated retailer sessions and may appear as `null` in public data.
- **Stock levels and some detailed product fields** may not be publicly available.
- For best results, test with small `resultsWanted` values, validate category IDs, and scale up once you have stable runs.

---

## Tips for Best Results

### Optimize Collection Speed

- Use larger `resultsWanted` values for bulk collection
- API can efficiently handle 1000-5000 products
- Pagination is automatic and fast

### Use Filters Wisely

- Combine price filters with category IDs for targeted collection
- Brand filters help focus on specific suppliers
- Badge filters (bestsellers, new) identify trending products

### Multiple Categories

- Run separate tasks with different category `startUrl` values
- Reusing the same actor with different inputs is the most reliable approach

### Proxy Configuration

For reliable results in large runs, residential proxies are recommended:

```
{
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

If you use custom proxies, ensure they rotate IPs and have sufficient bandwidth.

---

## Common Category IDs

Here are some useful category IDs to get started:

```
{
  "Bath & Shower": 1280,
  "Beauty & Wellness": 1279,
  "Skincare": 1282,
  "Home Decor": 1300,
  "Kitchen": 1350,
  "Food & Drinks": 1400,
  "Fashion": 1500,
  "Jewelry": 1600,
  "Baby & Kids": 1700,
  "Pets": 1800
}
```

*(Note: These are examples. Actual IDs may vary. Check category URLs for correct IDs)*

---

## Integrations

Connect your data with:

- **Google Sheets** — Export product data for analysis
- **Airtable** — Build searchable supplier databases
- **Slack** — Get notifications on new scrapes
- **Webhooks** — Send data to custom endpoints
- **Make/Zapier** — Create automated workflows

### Export Formats

- **JSON** — For developers and APIs
- **CSV** — For spreadsheet analysis
- **Excel** — For business reporting
- **XML** — For system integrations

---

## Frequently Asked Questions

### How is this different from the previous version?

This version uses a more efficient access method to deliver **10-50x faster** performance and more consistent data. Older approaches that relied on full page rendering were slower and less resilient.

### Can I get wholesale prices?

Wholesale prices require an authenticated retailer session. The public API returns MSRP only. Wholesale prices show as `null`.

### How many products can I scrape?

You can set `resultsWanted` up to 10,000. The API is very efficient and can handle large volumes quickly.

### What if I don't know the category ID?

Visit the category page on Ankorstore and check the URL. The number at the end is the category ID.

### Can I scrape all categories?

Yes. Run the actor multiple times with different category `startUrl` values.

### How do I search for products?

Use a search `startUrl` such as `https://www.ankorstore.com/search?q=soap`, then optionally override with `searchQuery`.

### What languages are supported?

English (en), French (fr), German (de), Spanish (es), Italian (it), Dutch (nl).

### Is this against Ankorstore's terms?

This scraper uses public API endpoints. Always respect rate limits and use data responsibly. Review Ankorstore's terms of service.

---

## Troubleshooting

### Getting 403 errors?

- Ensure residential proxies are enabled
- Check if Cloudflare is blocking your requests
- Try reducing `resultsWanted` or adding delays

### No results returned?

- Verify the category ID is correct
- Check if filters are too restrictive
- Try without filters first

### Missing wholesale prices?

- This is expected - wholesale prices require authentication
- Public API only returns MSRP prices

---

## Support

For issues or feature requests, contact support through the Apify Console.

### Resources

- [Apify Documentation](https://docs.apify.com/)
- [API Reference](https://docs.apify.com/api/v2)
- [Scheduling Runs](https://docs.apify.com/schedules)

---

## Legal Notice

This actor is designed for legitimate data collection purposes. Users are responsible for ensuring compliance with website terms of service and applicable laws. Use data responsibly and respect rate limits.

---

**Maintained by the author. For issues or feature requests, please use the Apify Console.**