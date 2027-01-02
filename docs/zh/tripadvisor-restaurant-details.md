# Tripadvisor 餐厅详情 API：查询餐厅资料

Get Restaurant Detail 根据餐厅的 TripAdvisor `location_id` 或规范餐厅页面 URL，获取单个餐厅资料。官方页面列出的内容包括营业时间、菜系、价格范围、旅客评分、坐标和网站链接。

- 官方接口页：[Get Restaurant Detail](https://bodapi.com/apis/tripadvisor/v1/restaurants-detail)
- 官方产品页：[TripAdvisor Travel & Reviews Data API](https://bodapi.com/apis/tripadvisor)
- 方法：`GET`
- 路径：`/api/tripadvisor/v1/restaurants-detail`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台的 API keys 中创建或查看。示例中的密钥为占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `location_id` | Query | 是 | string | TripAdvisor 地点标识符或规范餐厅页面 URL。可从 Search Restaurants 响应的 `id` 获取；格式为数字 ID 或 `Restaurant_Review` 规范 URL。官方示例 ID 为 `970327`。 |
| `currency` | Query | 否 | string 或 null | 价格显示币种，使用三位 ISO 4217 代码，例如 `USD`；可从 Get Supported Currencies 响应的 `code` 获取。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/tripadvisor/v1/restaurants-detail?location_id=970327&currency=USD' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。示例展示请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面说明，详情内容包括营业时间、菜系分类、价格范围、旅客评分摘要、街道地址、纬度和经度，以及官方网站链接。页面没有提供完整 JSON 响应样例或这些内容对应的字段名。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Get Restaurant Detail 接口文档](https://bodapi.com/apis/tripadvisor/v1/restaurants-detail)
- [TripAdvisor Travel & Reviews Data API 产品页](https://bodapi.com/apis/tripadvisor)
- [Search Restaurants](https://bodapi.com/apis/tripadvisor/v1/restaurants)
- [Get Supported Currencies](https://bodapi.com/apis/tripadvisor/v1/meta-currencies)
