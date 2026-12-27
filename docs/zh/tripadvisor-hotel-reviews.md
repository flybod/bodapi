# Tripadvisor 酒店评论 API

`Get Hotel Reviews` 用于获取酒店旅客评论。官方接口页说明，评论数据包括评分、旅行类型、到访日期、评论标题、作者资料、子评分、商家回复和评论照片；可通过分页读取评论。

- 官方接口页：[Tripadvisor 数据 API](https://bodapi.com/apis/tripadvisor34)
- 方法与路径：`GET /hotels/reviews`

## 鉴权与请求示例

Bodapi 官方首页说明，调用 API 时使用 `X-Bodapi-Key` 请求头，并以 `https://gateway.bodapi.com/api/...` 作为网关请求地址格式。下面的完整路径按此网关格式与 Tripadvisor 接口页列出的 `/hotels/reviews` 路径组合；API Key 仅使用占位符，请替换为有权限的密钥。

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor34/hotels/reviews?location_id=229968&limit=10&offset=0' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

此示例使用官方页面给出的 `location_id` 示例值。本文未执行生产 API 请求。

## 请求参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `location_id` | string | 是 | Tripadvisor 地点标识符或 canonical URL；示例值为 `229968`。官方页面说明，也可从 `Search Hotels` 响应中的 `id` 获取。 |
| `limit` | integer | 否 | 每页评论数，范围为 1–100，默认值为 10。 |
| `offset` | integer | 否 | 分页偏移，从 0 开始，默认值为 0。可使用前一页响应中的 `nextOffset`。 |

## 响应字段

官方示例响应的顶层字段：

| 字段 | 说明 |
| --- | --- |
| `success` | 请求状态标记。 |
| `results` | 评论记录数组。 |
| `limit` | 本次响应对应的每页数量参数。 |
| `offset` | 本次响应对应的分页偏移量。 |
| `count` | 当前响应中返回的记录数。 |
| `total` | 示例中的评论总数。 |
| `hasMore` | 是否还有后续评论页。 |
| `nextOffset` | 后续分页可使用的偏移量。 |

官方示例中的每条评论包含以下字段：

| 字段 | 官方示例中的内容 |
| --- | --- |
| `id` | 评论标识符。 |
| `title`、`body` | 评论标题与正文。 |
| `rating` | 评论评分。 |
| `subratings` | 子评分对象；示例键包括 `value`、`rooms`、`location`、`cleanliness`、`service`、`sleepquality`。 |
| `publishedDate`、`dateVisited` | 评论发布时间和到访日期字段。 |
| `tripType` | 旅行类型字段；示例值为 `null`。 |
| `helpfulVotes` | 有帮助票数字段；示例中出现 `null` 和字符串值。 |
| `author`、`authorProfileUrl`、`authorContributions` | 作者名称、作者资料路径和贡献数文本。 |
| `ownerResponse` | 商家回复字段；示例值为 `null`。 |
| `photos` | 评论照片数组；示例为空数组。 |

以上字段名和示例内容来自官方接口页；示例中的空值和类型不应被视为所有响应的固定值。

## 分页

先用 `offset=0` 获取第一页。若响应中的 `hasMore` 表示仍有后续内容，可将响应给出的 `nextOffset` 用作下一次请求的 `offset`；`limit` 用于设置每页数量，范围为 1–100。

## 官方来源

- [Tripadvisor 数据 API：Get Hotel Reviews](https://bodapi.com/apis/tripadvisor34)（接口路径、参数及响应示例）
- [Bodapi 官方首页](https://bodapi.com/)（统一网关格式、`X-Bodapi-Key` 鉴权说明）
