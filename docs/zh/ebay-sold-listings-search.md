# eBay 已售商品搜索 API

`search` 接口按关键词、价格、日期和类目搜索 eBay 已售商品记录。官方响应示例包含匹配记录及筛选信息。若需要先查找类目 ID，可参考[类目查询指南](ebay-category-lookup.md)。

- 官方产品页：[eBay Average Selling Price](https://bodapi.com/apis/ebay-average-selling-price)
- 接口文档：[search](https://bodapi.com/apis/ebay-average-selling-price/v1/search)
- 方法与路径：`GET /api/ebay-average-selling-price/v1/search`

## 鉴权与请求示例

接口要求在 `X-Bodapi-Key` 请求头中传入 API Key。Bodapi 官方首页展示的网关地址格式为 `https://gateway.bodapi.com/api/...`。下面的示例将网关域名与接口页面中的路径组合，密钥使用占位符。

```bash
curl -X GET 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/search?page=1&limit=240&query=iphone+14+pro&exclude=broken+cracked&category=9355&max_price=800&min_price=200' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

## 请求参数

| 参数 | 类型 | 必填 | 官方页面列出的默认值或示例 |
| --- | --- | --- | --- |
| `page` | number | 否 | 默认值 `1`。 |
| `site` | string | 否 | 默认值 `EBAY_US,EBAY_GB`。 |
| `limit` | number | 否 | 默认值 `240`。 |
| `query` | string | 是 | 默认值 `iphone xs max`；示例 `iphone 14 pro`。 |
| `date_to` | string | 否 | 默认值 `2026-07-22`。 |
| `exclude` | string | 否 | 默认值和示例值为 `broken cracked`。 |
| `category` | number | 否 | 默认值和示例值为 `9355`。 |
| `condition` | string | 否 | 默认值为 `used,new,unknown,new_other,open_box,parts,refurbished`。 |
| `date_from` | string | 否 | 默认值 `2026-07-26`。 |
| `max_price` | number | 否 | 默认值 `200`；示例 `800`。 |
| `min_price` | number | 否 | 默认值 `50`；示例 `200`。 |

官方页面列出的 `date_from` 默认值晚于 `date_to` 默认值。该页面没有解释这两个默认日期的顺序。上述请求示例没有传入这两个可选参数。

## 响应字段

官方响应示例的顶层字段为 `page`、`site`、`count`、`query`、`exclude`、`filters`、`results`、`took_ms` 和 `currency`。`filters` 示例字段为 `category`、`condition`、`max_price`、`min_price` 和 `category_name`。

每条 `results` 记录在官方示例中包含 `bids`、`epid`、`title`、`item_id`、`currency`、`location`、`condition`、`date_sold`、`image_url`、`item_link`、`categoryId`、`sale_price`、`buying_format`、`condition_raw`、`shipping_price`、`location_country` 和 `best_offer_available`。

官方响应示例节选：

```json
{
  "page": 1,
  "site": "EBAY_US",
  "count": 100,
  "query": ["iphone", "14", "pro"],
  "exclude": ["broken", "cracked"],
  "filters": {
    "category": "9355",
    "condition": ["used"],
    "max_price": 800,
    "min_price": 200,
    "category_name": "Cell Phones & Smartphones"
  },
  "results": [
    {
      "bids": null,
      "epid": null,
      "title": "Apple iPhone 14 Pro 128GB Space Black Unlocked 5G Good Condition",
      "item_id": "336951448845",
      "currency": "$",
      "location": "Australia",
      "condition": "used",
      "date_sold": "2026-12-20T21:59:00.000Z",
      "image_url": "https://i.ebayimg.com/images/g/Bs0AAeSwxzRrJ4vv/s-l225.jpg",
      "item_link": "https://www.ebay.com/itm/336951448845",
      "categoryId": "9355",
      "sale_price": 290.66,
      "buying_format": "Buy It Now",
      "condition_raw": "Pre-Owned",
      "shipping_price": 23.94,
      "location_country": "Australia",
      "best_offer_available": false
    }
  ],
  "took_ms": 166,
  "currency": "USD"
}
```

这段 JSON 保留官方响应样例中的第一条记录，并省略其余结果。

## 官方来源

- [eBay Average Selling Price 产品页](https://bodapi.com/apis/ebay-average-selling-price)
- [search 接口文档](https://bodapi.com/apis/ebay-average-selling-price/v1/search)：参数、鉴权、调用示例及响应 JSON。
- [Bodapi 官方首页](https://bodapi.com/)：网关地址格式与 `X-Bodapi-Key` 的通用用法。
