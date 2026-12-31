# Tripadvisor 地点搜索 API：按关键词查找地点

Bodapi 的 **Search Places** 接口通过关键词搜索 TripAdvisor 地理位置、酒店、餐厅、景点和旅游项目，并返回可用于后续详情、评论或图库查询的实体 ID。

- 当前官方接口页：[Search Places](https://bodapi.com/apis/tripadvisor/v1/search)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/search`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台创建或查看密钥。示例使用占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `query` | Query | 是 | string | 非空的自由文本地点或关键词；官方示例为 `pizza`。 |
| `limit` | Query | 否 | integer | 返回结果数量上限，必须大于或等于 1；默认值为 `10`。 |
| `geo_id` | Query | 否 | integer 或 null | TripAdvisor 地理位置标识符，用于偏向指定区域；官方说明可从 Location Auto-Complete 接口响应的 `id` 获取。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/search?limit=10&query=pizza' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。此示例展示请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面说明，结果按匹配度排序，并包含实体 `id`、`contentType`、显示名称、地点层级和缩略图元数据。`contentType` 的示例类型包括 `hotel`、`restaurant` 和 `attraction`。页面没有展示 JSON 响应示例或其他内容的字段名；在线 Playground 需登录后才能发送请求并查看响应，因此本文不补写字段结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Places 接口文档](https://bodapi.com/apis/tripadvisor/v1/search)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Location Auto-Complete](https://bodapi.com/apis/tripadvisor/v1/locations-auto-complete)
- [仓库原收录页](https://bodapi.com/apis/tripadvisor34)
