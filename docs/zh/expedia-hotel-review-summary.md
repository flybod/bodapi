# Expedia 酒店评价摘要 API：查询住客评分概览

Bodapi 的 **Get Hotel Review Summary** 接口用于读取 Expedia 酒店的住客评价汇总。官方页面说明，返回内容包括总体评分、评价总数、评分分布和分项评分。

- 当前官方接口页：[Get Hotel Review Summary](https://bodapi.com/apis/expedia/v1/hotel-reviews-summary)
- 官方产品页：[Expedia Hotels, Flights & Cars API](https://bodapi.com/apis/expedia)
- 方法：`GET`
- 路径：`/api/expedia/v1/hotel-reviews-summary`

仓库原先收录的 Expedia 页面链接使用旧路径。本文和根 README 改用当前官方产品目录中的接口页。

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。可在 Bodapi 控制台创建或查看密钥。示例密钥为占位符，请勿提交真实密钥到仓库。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方说明 |
| --- | --- | --- | --- | --- |
| `locale` | Query | 否 | string | 默认 `en_US`；语言值可从 Get Languages & Currencies 接口的 `data->language->value` 获取。 |
| `region` | Query | 否 | string | 默认 `1`；地区值可从 Get Regions 接口的 `data->id` 获取。 |
| `currency` | Query | 否 | string | 默认 `USD`；Get Languages & Currencies 页面列出 `data->currency->value`，本接口页的帮助提示则指向 `/regions` 的 `data->id`。 |
| `propertyId` | Query | 是 | string | 示例和默认值为 `42579`；参数说明称可从 `/hotel/search` 响应的 `data->propertySearch->propertySearchListings->id` 获取。 |
| `X-Bodapi-Key` | Header | 是 | string | 在 Bodapi 控制台创建或查看。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/expedia/v1/hotel-reviews-summary?propertyId=42579' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

示例使用官方文档提供的 `propertyId` 示例值。调用时请换成目标酒店的 ID，并使用自己的 API Key。

## 官方页面公开的响应内容

官方页面描述的评价汇总信息包括总体住客评分、评价总数和评分分布。页面还列出清洁度、服务、房况、设施和环保表现五项分项评分。

页面没有展示响应 JSON 示例或这些数据的 JSON 字段名。在线 Playground 显示需登录后运行。本文只列出官方明确说明的数据项，不补写字段名或嵌套结构。

官方页面列出的响应状态码包括 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Get Languages & Currencies](https://bodapi.com/apis/expedia/v1/language-and-currency)
- [Get Regions](https://bodapi.com/apis/expedia/v1/regions)
- [Expedia Hotels, Flights & Cars API](https://bodapi.com/apis/expedia)

请求参数和公开说明可能更新。集成前请查看[当前官方接口页](https://bodapi.com/apis/expedia/v1/hotel-reviews-summary)。
