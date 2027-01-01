# Tripadvisor 餐厅搜索 API：按目的地筛选餐厅

Search Restaurants 根据目的地搜索 TripAdvisor 餐厅，并提供菜系、用餐时段、评分、价格级别和设施筛选，以及分页参数。

- 官方接口页：[Search Restaurants](https://bodapi.com/apis/tripadvisor/v1/restaurants)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/restaurants`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台的 API keys 中创建或查看。示例中的密钥为占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `geo_id` | Query | 是 | integer | 目的地的 TripAdvisor 地理位置 ID，须为正整数。官方示例为 `60763`；可从 [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete) 响应中的 `id` 获取。 |
| `limit` | Query | 否 | integer | 每页最多结果数，范围为 1–100；默认 `10`。 |
| `offset` | Query | 否 | integer | 分页偏移量，从 `0` 开始；默认 `0`。后续偏移量可使用上一响应中的 `nextOffset`。 |
| `sort` | Query | 否 | string | 默认值为 `FEATURED`。参数说明中的格式枚举列为 `FEATURED`、`POPULARITY`、`RATING`、`DISTANCE`；页面另一个枚举列表列为 `FEATURED`、`POPULARITY`、`RELEVANCE`，两处内容不一致。 |
| `cuisine` | Query | 否 | string 或 null | 菜系筛选。页面列出的值包括 `American`、`Italian`、`Asian`、`Pizza`、`Japanese`、`Chinese`、`Mexican`、`Seafood`、`Sushi`、`Cafe`、`Fast Food`、`Mediterranean`、`Bar` 和 `Pub`；文档说明该参数可为枚举字符串或 ID。 |
| `currency` | Query | 否 | string 或 null | 价格显示币种，使用三位 ISO 4217 代码，例如 `USD`；代码可从 Get Supported Currencies 响应中的 `code` 获取。 |
| `michelin` | Query | 否 | boolean | 只显示米其林获奖餐饮场所的筛选开关；默认 `false`。 |
| `open_now` | Query | 否 | boolean | 仅显示当前营业场所的筛选开关；默认 `false`。 |
| `meal_type` | Query | 否 | string 或 null | 用餐时段：`Breakfast`、`Brunch`、`Lunch` 或 `Dinner`。 |
| `min_rating` | Query | 否 | string 或 null | 最低旅客评分筛选值：`3`、`4` 或 `5`。 |
| `price_level` | Query | 否 | string 或 null | 餐饮价格级别：`$`（较低）、`$$ - $$$`（中等）或 `$$$$`（较高）。 |
| `dietary_restriction` | Query | 否 | string 或 null | 饮食筛选：`Vegetarian`、`Vegan`、`Gluten Free`、`Halal` 或 `Kosher`。 |
| `online_reservations` | Query | 否 | boolean | 筛选可即时在线预订餐桌的场所；默认 `false`。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/restaurants?geo_id=60763&limit=10&offset=0' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。示例仅展示请求格式，不在此处调用接口。排序参数的枚举值以官方页面更新为准。

## 官方页面公开的响应内容

官方页面说明，结果按排名返回餐厅条目，描述内容包括 `location_id`、餐厅名称、菜系标签、价格级别、旅客评分、评论数量和照片缩略图。页面没有提供完整 JSON 响应样例。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Restaurants 接口文档](https://bodapi.com/apis/tripadvisor/v1/restaurants)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete)
- [Get Supported Currencies](https://bodapi.com/apis/tripadvisor/v1/meta-currencies)
