# Zillow 房产详情 API：按 `zpid` 查询

Bodapi 的 **Get property details** 接口根据 Zillow 房产 ID `zpid` 返回单个住宅房产的详情。官方页面描述的内容包括价格、房产信息、照片、Zestimate、价格与税费历史、学校、气候风险和挂牌经纪人信息。

- 当前官方接口页：[Get property details](https://bodapi.com/apis/zillow/v1/property-details)
- 官方产品页：[Zillow Real Estate & Property Data API](https://bodapi.com/apis/zillow)
- 方法：`GET`
- 路径：`/api/zillow/v1/property-details`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台创建或查看密钥。示例中的密钥使用占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `zpid` | Query | 是 | integer | Zillow 房产 ID。官方示例为 `29833235`；可从 `/v1/search` 获取。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

官方页面还指出，可通过 [Search properties](https://bodapi.com/apis/zillow/v1/search)、[Get search autocomplete](https://bodapi.com/apis/zillow/v1/search-autocomplete) 或 [Resolve search location](https://bodapi.com/apis/zillow/v1/search-resolve) 获取 `zpid`。

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/zillow/v1/property-details?zpid=29833235' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

示例中的 `zpid` 来自官方接口页。将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥；本文不执行生产请求。

## 官方页面公开的响应内容

官方页面描述的响应内容包括价格、编辑说明、房产事实与特征、照片、Zestimate、历史价格与房产税记录、所属学校、附近及相似房产、挂牌经纪人与经纪公司信息、气候风险评分和当地市场温度。页面没有展示 JSON 响应示例或对应的字段名。在线 Playground 显示需登录后才能发送请求并查看响应，因此本文只列出页面描述的内容类别，不补写字段名或数据结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search properties](https://bodapi.com/apis/zillow/v1/search)
- [Get search autocomplete](https://bodapi.com/apis/zillow/v1/search-autocomplete)
- [Resolve search location](https://bodapi.com/apis/zillow/v1/search-resolve)
- [Zillow Real Estate & Property Data API](https://bodapi.com/apis/zillow)
