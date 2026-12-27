# eBay 类目查询 API

`categories` 接口按名称查找 eBay 叶子类目及其 ID。官方文档说明，结果按销量排序，名称匹配不区分大小写和重音符号。类目 ID 与 marketplace 相关，应使用计划查询的同一 `site` 查找。

- 官方产品页：[eBay Average Selling Price](https://bodapi.com/apis/ebay-average-selling-price)
- 接口文档：[categories](https://bodapi.com/apis/ebay-average-selling-price/v1/categories)
- 方法与路径：`GET /api/ebay-average-selling-price/v1/categories`

## 鉴权与请求示例

接口要求在 `X-Bodapi-Key` 请求头中传入 API Key。Bodapi 官方首页给出的网关格式为 `https://gateway.bodapi.com/api/...`。以下示例将该网关域名与接口文档提供的路径组合，密钥使用占位符。

```bash
curl -X GET 'https://gateway.bodapi.com/api/ebay-average-selling-price/v1/categories?site=EBAY_US&query=cell+phones' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

## 请求参数

| 参数 | 类型 | 必填 | 官方文档说明 |
| --- | --- | --- | --- |
| `site` | string | 否 | marketplace；默认值和示例值为 `EBAY_US`。 |
| `query` | string | 是 | 类目名称查询词；官方页面列出的默认值和示例值为 `cell phones`。 |

## 响应字段

官方 JSON 示例的顶层字段为 `site`、`count`、`total` 和 `categories`。`categories` 数组中的每个对象包含 `name`、`group` 和 `categoryId`。

官方示例节选：

```json
{
  "site": "EBAY_US",
  "count": 37,
  "total": 37,
  "categories": [
    {
      "name": "Cell Phones & Smartphones",
      "group": "Cell Phones & Accessories",
      "categoryId": "9355"
    },
    {
      "name": "Cases, Covers & Skins",
      "group": "Cell Phones & Accessories",
      "categoryId": "20349"
    }
  ]
}
```

以上仅展示官方样例中的前两条类目记录。接口说明称 `categoryId` 为数字类目 ID；响应样例将其值表示为字符串。

## 官方来源

- [categories 接口文档](https://bodapi.com/apis/ebay-average-selling-price/v1/categories)：方法、参数及响应 JSON 示例。
- [Bodapi 官方首页](https://bodapi.com/)：网关地址格式。
