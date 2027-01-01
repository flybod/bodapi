# Tripadvisor 地点详情 API：查询酒店、餐厅或景点资料

Get Place Details 根据地点类别和实体 ID，返回 TripAdvisor 酒店、餐厅或景点的统一资料。官方页面公开的内容包括描述、地址、坐标、设施和照片等。

- 官方接口页：[Get Place Details](https://bodapi.com/apis/tripadvisor/v1/places-details)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/places-details`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台的 API keys 中创建或查看。示例中的密钥为占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `kind` | Query | 是 | string | 地点类别，可选 `hotel`、`restaurant` 或 `attraction`。官方页面列出的默认值为 `hotel`；该值也可参考 Search Places 响应中的 `contentType`。 |
| `place_id` | Query | 是 | integer | TripAdvisor 地点 ID，须为正整数。可从 Search Hotels、Search Restaurants、Search Attractions 或 Search Places 响应中的 `id` 获取。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/places-details?kind=hotel&place_id=11854022' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。示例仅展示请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面列出的资料内容包括地点描述、街道地址、地理坐标、目的地排名、评分细项、设施、支持的语言和主图。页面没有给出这些内容对应的 JSON 字段名或响应样例，因此本指南不推测具体字段结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Get Place Details 接口文档](https://bodapi.com/apis/tripadvisor/v1/places-details)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Search Places](https://bodapi.com/apis/tripadvisor/v1/search)
