# Airbnb 住宿详情 API：查询单个房源信息

Bodapi 的 **Get Stay Detail** 接口按 `listingId` 获取 Airbnb 住宿信息。官方页面描述的内容包括房间配置、住客容量、设施、房东资料、位置和房屋政策。

- 当前官方接口页：[Get Stay Detail](https://bodapi.com/apis/airbnb/v1/stays-detail)
- 官方产品页：[Airbnb Listings, Pricing & Reviews API](https://bodapi.com/apis/airbnb)
- 方法：`GET`
- 路径：`/api/airbnb/v1/stays-detail`

仓库原先收录的接口链接使用旧路径。本文和根 README 改用当前官方产品目录中的接口页。

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。可在 Bodapi 控制台创建或查看密钥。示例中的密钥为占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `pets` | Query | 否 | number | 帮助文字为 “Beds”；范围 `1`–`8`，示例 `3`。 |
| `adults` | Query | 否 | number | 13 岁及以上成人数；范围 `0`–`16`，默认 `0`，示例 `10`。 |
| `infants` | Query | 否 | number | 2 岁以下婴幼儿数；范围 `0`–`5`，默认 `0`，示例 `4`。 |
| `children` | Query | 否 | number | 页面描述为 2 岁以下婴幼儿数；范围 `0`–`15`，默认 `0`，示例 `7`。 |
| `listingId` | Query | 是 | string | 可从 Search Stays 响应的 `data->searchResults->listing->id` 获取。页面示例为 `931216252915282640`；参数卡另显示默认值 `ChIJOwg_06VPwokRYv534QaPC8g`。 |
| `checkinDate` | Query | 否 | string | 日期格式 `YYYY-MM-DD`；示例 `2024-04-23`。 |
| `checkoutDate` | Query | 否 | string | 日期格式 `YYYY-MM-DD`；示例 `2024-04-25`。 |
| `currencyCode` | Query | 否 | string | 可从 Common Currencies 的 `data->code` 获取；示例 `EUR`，默认 `USD`。 |
| `languageCode` | Query | 否 | string | 可从 Common Languages 的 `data->languageCode` 获取；示例和默认值均为 `en-US`。 |
| `X-Bodapi-Key` | Header | 是 | string | 在 Bodapi 控制台创建或查看。 |

官方页面有几处参数提示不一致：

- `pets` 的帮助文字写作 “Beds”。
- `children` 的说明与 `infants` 重复。
- `listingId` 标为必填，但参数卡默认值与页面示例及 cURL 示例不同。

表格分别记录页面显示的参数名、值和提示，不推断这些冲突的实际含义。

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/airbnb/v1/stays-detail?listingId=931216252915282640' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

示例中的 `listingId` 来自官方页面的请求示例。调用前应使用 Search Stays 返回的房源 ID，并替换为自己的 API Key。

## 官方页面公开的响应内容

官方页面说明，响应包含房源描述、卧室与床位布局、设施、房东资料、坐标、取消政策和房屋规则。页面没有展示响应 JSON 示例或这些项目对应的字段名。在线 Playground 显示需登录后运行。本文只列出官方明确描述的数据内容，不补写字段名或嵌套结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Stays](https://bodapi.com/apis/airbnb/v1/stays-search)
- [Common Currencies](https://bodapi.com/apis/airbnb/v1/common-currencies)
- [Common Languages](https://bodapi.com/apis/airbnb/v1/common-languages)
- [Airbnb Listings, Pricing & Reviews API](https://bodapi.com/apis/airbnb)

集成前请查看[当前官方接口页](https://bodapi.com/apis/airbnb/v1/stays-detail)。
