# Tripadvisor 酒店搜索 API：按目的地筛选酒店

Search Hotels 用于按 TripAdvisor 地理位置搜索酒店，并支持排序、住宿设施筛选和分页。官方请求参数将 `geo_id` 标为必填项。

- 官方接口页：[Search Hotels](https://bodapi.com/apis/tripadvisor/v1/hotels)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/hotels`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台的 API keys 中创建或查看。示例中的密钥为占位符。

## 请求参数

所有参数均为 Query 参数。除 `geo_id` 外，表中参数均为可选项。

| 参数 | 类型 | 官方页面说明 |
| --- | --- | --- |
| `geo_id` | integer，必填 | 目的地的 TripAdvisor 地理位置 ID，须为正整数。官方示例为 `60763`；可从 [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete) 响应中取得 `id`。 |
| `limit` | integer | 每页最多返回条数，范围为 1–100；默认 `10`。 |
| `offset` | integer | 分页偏移量，从 `0` 开始；默认 `0`。后续偏移量可使用上一响应的 `nextOffset`。 |
| `sort` | string | 排序选项：`BEST_VALUE`、`POPULARITY`、`PRICE_LOW_TO_HIGH`、`DISTANCE_FROM_CITY_CENTER`；默认 `BEST_VALUE`。 |
| `rooms` | integer 或 null | 所需房间数，最少 1、最多 10。 |
| `adults` | integer 或 null | 成人总人数，最少 1、最多 20。 |
| `check_in` | string 或 null | 入住日期，格式 `YYYY-MM-DD`，须为当天或之后的日期。 |
| `check_out` | string 或 null | 退房日期，格式 `YYYY-MM-DD`，须晚于 `check_in`。 |
| `currency` | string 或 null | 价格显示币种，使用三位 ISO 4217 代码，例如 `USD`；代码可从 Get Supported Currencies 接口响应的 `code` 获取。 |
| `price_min` | integer 或 null | 最低每晚价格筛选值，须大于或等于 0。 |
| `price_max` | integer 或 null | 最高每晚价格筛选值，须大于或等于 0。 |
| `property_type` | string 或 null | 住宿类别：`hotel`、`resort`、`bb`、`hostel`、`condo`、`motel`、`all_inclusive`、`villa`、`specialty`。 |
| `star_rating_min` | string 或 null | 最低酒店星级筛选值：`2`、`3`、`4` 或 `5`。 |
| `review_score_min` | string 或 null | 最低旅客评分筛选值：`2`、`3`、`4` 或 `5`。 |
| `spa` | boolean | 是否筛选设有水疗或 wellness 设施的住宿；默认 `false`。 |
| `parking` | boolean | 是否筛选提供住客停车设施的住宿；默认 `false`。 |
| `free_wifi` | boolean | 是否筛选提供免费高速网络的住宿；默认 `false`。 |
| `gym_fitness` | boolean | 是否筛选设有健身中心或健身房的住宿；默认 `false`。 |
| `pet_friendly` | boolean | 是否筛选欢迎宠物或服务动物的住宿；默认 `false`。 |
| `swimming_pool` | boolean | 是否筛选设有住客泳池设施的住宿；默认 `false`。 |
| `travelers_choice` | boolean | 是否筛选获 TripAdvisor Travelers' Choice 标识的住宿；默认 `false`。 |
| `breakfast_included` | boolean | 是否筛选预订含免费早餐的住宿；默认 `false`。 |
| `X-Bodapi-Key` | Header，必填 | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/hotels?geo_id=60763&limit=10&offset=0' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。示例仅说明请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面说明，接口返回排序后的酒店列表，公开描述的内容包括 `location_id`、酒店名称、旅客评分、评论数量、每晚价格信息、照片，以及分页元数据 `offset` 和 `nextOffset`。页面还说明，提供 `check_in` 与 `check_out` 日期可启用实时房价，并在响应中填充 `price`、`priceAmount` 和 `provider`。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Hotels 接口文档](https://bodapi.com/apis/tripadvisor/v1/hotels)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete)
- [Get Supported Currencies](https://bodapi.com/apis/tripadvisor/v1/meta-currencies)
