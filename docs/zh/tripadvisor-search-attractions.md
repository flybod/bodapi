# Tripadvisor 景点搜索 API：按目的地查找活动与景点

Search Attractions 用于按 TripAdvisor 目的地 ID 搜索景点、博物馆、地标、旅游项目和活动。接口支持排序、类别、时长、营业状态与评分等筛选，并可分页。

- 官方接口页：[Search Attractions](https://bodapi.com/apis/tripadvisor/v1/attractions)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/attractions`

## 鉴权

在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台的 API keys 中创建或查看。下方示例使用占位符，不会执行生产请求。

## 请求参数

以下参数均为 Query 参数；除特别说明外均为可选。

| 参数 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- |
| `geo_id` | 是 | integer | 目的地 TripAdvisor 地理位置 ID，须为正整数。可从 [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete) 响应的 `id` 获取。 |
| `sort` | 否 | string | 排序选项。参数说明文字列出 `TRAVELER_FAVORITE_V2`、`POPULARITY`、`RATING`、`DISTANCE`，默认 `TRAVELER_FAVORITE_V2`。 |
| `limit` | 否 | integer | 每页最多结果数，范围 1–100；默认 `10`。 |
| `offset` | 否 | integer | 分页偏移量，从 `0` 开始；默认 `0`。后续偏移量可使用响应中的 `nextOffset`。 |
| `category` | 否 | string 或 null | 活动和景点类别。参数说明列出的值为 `Museums`、`Sights`、`Spas`、`Nightlife`、`Fun`、`Nature`、`Classes`、`Boat Tours`、`Casinos`、`Theme Parks`、`Zoos`。可从 [Browse Experience Types](https://bodapi.com/apis/tripadvisor/v1/things-to-do-experience-types) 响应的 `experienceTypes` 获取。 |
| `currency` | 否 | string 或 null | 价格显示币种，使用三位 ISO 4217 代码，例如 `USD`。可从 [Get Supported Currencies](https://bodapi.com/apis/tripadvisor/v1/meta-currencies) 响应的 `code` 获取。 |
| `duration` | 否 | string 或 null | 预计游览或活动时长筛选：`UNDER_1_HOUR`、`ONE_TO_2_HOURS`、`TWO_TO_3_HOURS`、`OVER_3_HOURS`。 |
| `open_now` | 否 | boolean | 是否仅包含当前营业的地点；默认 `false`。 |
| `traveler_rating` | 否 | string 或 null | 最低旅客评分筛选值，范围选项为 `2`、`3`、`4`、`5`。 |
| `free_cancellation` | 否 | boolean | 是否筛选可提前免费取消的体验和旅游项目；默认 `false`。 |
| `X-Bodapi-Key` | 是 | string | 请求 Header 中的 Bodapi API Key。 |

**排序值说明：**官方页面的 `sort` 参数说明和 Overview 中列出的选项为 `TRAVELER_FAVORITE_V2`、`POPULARITY`、`RATING`、`DISTANCE`；同一页面参数卡片下方的 Enum 列表则显示 `TRAVELER_FAVORITE_V2` 和 `TRAVELER_RANKED`。页面对该枚举的展示不一致，使用前请以官方接口页当前参数说明或 Playground 为准。

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/attractions?geo_id=60763&limit=10&offset=0&open_now=false&free_cancellation=false' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

`geo_id=60763`、分页默认值和请求路径来自官方接口页示例或参数说明。将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。

## 官方页面公开的响应内容

官方页面描述结果为目的地的景点和旅游项目列表，并列出以下公开信息：`id`（页面标注为 `location_id`）、类别标签、旅客评分、评论数量和预览图片。分页说明提到 `offset` 与 `nextOffset`。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Attractions 接口文档](https://bodapi.com/apis/tripadvisor/v1/attractions)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete)
- [Browse Experience Types](https://bodapi.com/apis/tripadvisor/v1/things-to-do-experience-types)
- [Get Things To Do Details](https://bodapi.com/apis/tripadvisor/v1/things-to-do-detail)
- [Get Things To Do Reviews](https://bodapi.com/apis/tripadvisor/v1/things-to-do-reviews)
- [Get Supported Currencies](https://bodapi.com/apis/tripadvisor/v1/meta-currencies)
