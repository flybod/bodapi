# Tripadvisor 附近酒店搜索 API：按地点查找周边酒店

Search Nearby Hotels 根据 TripAdvisor 地理位置 ID 和兴趣点 ID，搜索周边酒店。官方页面说明结果按旅客相关排名，并支持住宿设施筛选和分页。

- 官方接口页：[Search Nearby Hotels](https://bodapi.com/apis/tripadvisor/v1/hotels-nearby)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/hotels-nearby`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台的 API keys 中创建或查看。示例中的密钥为占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `geo_id` | Query | 是 | integer | 包含兴趣点的 TripAdvisor 地理位置 ID，须为正整数。可从 [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete) 响应的 `id` 获取。 |
| `near_id` | Query | 是 | integer | 用于搜索周边酒店的 TripAdvisor 兴趣点 ID，须为正整数。可从 Search Attractions 或 Search Places 响应中的 `id` 获取。 |
| `limit` | Query | 否 | integer | 每页最多结果数，范围为 1–100；默认 `10`。 |
| `offset` | Query | 否 | integer | 分页偏移量，从 `0` 开始；默认 `0`。后续偏移量可使用上一响应的 `nextOffset`。 |
| `sort` | Query | 否 | string | 排序选项：`BEST_VALUE`、`POPULARITY`、`PRICE_LOW_TO_HIGH`、`DISTANCE_FROM_CITY_CENTER`；默认 `BEST_VALUE`。 |
| `rooms` | Query | 否 | integer 或 null | 所需房间数，最少 1、最多 10。 |
| `adults` | Query | 否 | integer 或 null | 成人总人数，最少 1、最多 20。 |
| `check_in` | Query | 否 | string 或 null | 入住日期，格式 `YYYY-MM-DD`，须为当天或之后的日期。 |
| `check_out` | Query | 否 | string 或 null | 退房日期，格式 `YYYY-MM-DD`，须晚于 `check_in`。 |
| `currency` | Query | 否 | string 或 null | 价格显示币种，使用三位 ISO 4217 代码，例如 `USD`；可从 Get Supported Currencies 响应的 `code` 获取。 |
| `price_min` | Query | 否 | integer 或 null | 最低每晚价格筛选值，须大于或等于 0。 |
| `price_max` | Query | 否 | integer 或 null | 最高每晚价格筛选值，须大于或等于 0。 |
| `property_type` | Query | 否 | string 或 null | 住宿类别：`hotel`、`resort`、`bb`、`hostel`、`condo`、`motel`、`all_inclusive`、`villa`、`specialty`。 |
| `star_rating_min` | Query | 否 | string 或 null | 最低酒店星级筛选值：`2`、`3`、`4` 或 `5`。 |
| `review_score_min` | Query | 否 | string 或 null | 最低旅客评分筛选值：`2`、`3`、`4` 或 `5`。 |
| `spa` | Query | 否 | boolean | 是否筛选设有水疗或 wellness 设施的住宿；默认 `false`。 |
| `parking` | Query | 否 | boolean | 是否筛选提供住客停车设施的住宿；默认 `false`。 |
| `free_wifi` | Query | 否 | boolean | 是否筛选提供免费高速网络的住宿；默认 `false`。 |
| `gym_fitness` | Query | 否 | boolean | 是否筛选设有健身中心或健身房的住宿；默认 `false`。 |
| `pet_friendly` | Query | 否 | boolean | 是否筛选欢迎宠物或服务动物的住宿；默认 `false`。 |
| `swimming_pool` | Query | 否 | boolean | 是否筛选设有住客泳池设施的住宿；默认 `false`。 |
| `travelers_choice` | Query | 否 | boolean | 是否筛选获 TripAdvisor Travelers' Choice 标识的住宿；默认 `false`。 |
| `breakfast_included` | Query | 否 | boolean | 是否筛选预订含免费早餐的住宿；默认 `false`。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/hotels-nearby?geo_id=60763&near_id=11854022&limit=10&offset=0' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。示例仅展示请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面说明，结果为按旅客相关性排序的附近酒店条目，公开描述包括距离信息、评分、评论数量、价格信息和照片。分页信息包括 `offset` 与 `nextOffset`。页面还说明，提供 `check_in` 和 `check_out` 可启用实时房价，并在响应中填充 `price`、`priceAmount` 和 `provider`。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Nearby Hotels 接口文档](https://bodapi.com/apis/tripadvisor/v1/hotels-nearby)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete)
- [Search Attractions](https://bodapi.com/apis/tripadvisor/v1/attractions)
- [Search Places](https://bodapi.com/apis/tripadvisor/v1/search)
- [Get Supported Currencies](https://bodapi.com/apis/tripadvisor/v1/meta-currencies)
