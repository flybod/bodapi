# Realtor 房产详情 API：查询房源信息

Bodapi 的 **Get Property Detail** 接口用于查询单条 Realtor.com 房源详情。官方页面列出的内容包括房源描述、卧室与卫浴数量、面积、室内外特征、照片、价格与税费历史、HOA 费用和经纪人信息。

- 当前官方接口页：[Get Property Detail](https://bodapi.com/apis/realtor/v1/properties-detail)
- 官方产品页：[Realtor Real Estate & Agents Data API](https://bodapi.com/apis/realtor)
- 方法：`GET`
- 路径：`/api/realtor/v1/properties-detail`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台创建或查看密钥。示例中的密钥使用占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `listingId` | Query | 页面标注不一致 | string | 参数说明写为必填，参数类型详情却显示非必填并给出示例默认值 `2964420807`。可从搜索接口响应的 `data->results->listing_id` 获取。 |
| `propertyId` | Query | 是 | string | 可从搜索接口响应的 `data->results->property_id` 获取；示例为 `4752427680`。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

官方页面列出可用于获取 `listingId` 和 `propertyId` 的接口：Search Homes for Sale、Search Homes for Rent、Search Recently Sold Homes 和 Search by MLS ID。`listingId` 的必填标注存在冲突；官方 cURL 示例同时传入两个参数。

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/realtor/v1/properties-detail?listingId=2964420807&propertyId=4752427680' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

示例中的两个 ID 来自官方接口页。将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥；本文不执行生产请求。

## 官方页面公开的响应内容

官方页面描述的响应内容包括房源描述、卧室与卫浴数量、面积、室内外特征、照片、价格与税费历史、HOA 费用和挂牌经纪人元数据。页面没有展示 JSON 响应示例或这些内容对应的字段名。在线 Playground 显示需登录后才能发送请求并查看响应，因此本文不补写字段名或数据结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Homes for Sale](https://bodapi.com/apis/realtor/v1/properties-search-buy)
- [Search Homes for Rent](https://bodapi.com/apis/realtor/v1/properties-search-rent)
- [Search Recently Sold Homes](https://bodapi.com/apis/realtor/v1/properties-search-sold)
- [Search by MLS ID](https://bodapi.com/apis/realtor/v1/properties-search-mls-id)
- [Realtor Real Estate & Agents Data API](https://bodapi.com/apis/realtor)
