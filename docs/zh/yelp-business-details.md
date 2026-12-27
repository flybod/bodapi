# Yelp 商家详情 API：按商家别名获取扩展信息

Bodapi 的 **Get Extended Business Details** 接口按 Yelp 商家别名查询公开商家信息。官方页面说明，内容涵盖位置与坐标、时区、营业时间、设施、评价统计、检查记录和照片预览。

- 当前官方接口页：[Get Extended Business Details](https://bodapi.com/apis/yelp/v1/business-details)
- 官方产品页：[Yelp Business & Reviews Data API](https://bodapi.com/apis/yelp)
- 方法：`GET`
- 路径：`/api/yelp/v1/business-details`

仓库原收录页仍指向旧路径 [`/api/yelp-scraper1/v1/api-business-details`](https://bodapi.com/apis/yelp-scraper1/v1/api-business-details)。本指南使用当前产品目录中的接口路径。

## 鉴权

请求需要在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。请使用占位符或环境变量，不要将真实密钥写入代码库。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方示例 |
| --- | --- | --- | --- | --- |
| `alias` | Query | 是 | string | `molinari-delicatessen-san-francisco` |
| `X-Bodapi-Key` | Header | 是 | string | 从 Bodapi 控制台创建或查看 |

`alias` 应填写来自搜索结果的完整 Yelp 商家别名，或 Yelp 商家页面 `/biz/` 后面的别名。官方页面要求其为标量字符串，长度不超过 1024 个字符；不要传完整 URL 或显示名称。

## cURL 请求示例

官方示例给出相对路径。下面使用仓库既有示例中的网关主机，并将 API Key 放入环境变量：

```bash
export BODAPI_API_KEY='YOUR_BODAPI_API_KEY'

curl -X GET 'https://gateway.bodapi.com/api/yelp/v1/business-details?alias=molinari-delicatessen-san-francisco' \
  -H "X-Bodapi-Key: ${BODAPI_API_KEY}"
```

官方页面列出的响应状态包括 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。页面还说明，输入校验错误可能以 HTTP `200` 搭配 JSON `status: "error"` 返回；上游错误可能返回 HTTP `404`、`502` 或 `429`，其中 `429` 带有 `Retry-After`。

## 官方页面提及的响应内容

当前接口页没有提供完整 JSON 示例或完整响应 schema。页面明确提到以下内容与命名字段：

| 类别 | 页面明确描述 |
| --- | --- |
| 商家信息 | 结构化位置、经纬度坐标、时区、服务区域、每周营业时间与特殊营业时间 |
| 设施与链接 | 可用设施，以及 about 和 menu 链接 |
| 评价与检查记录 | 来源方提供的评价统计、`counts_by_rating_source_order`、已发布的历史检查记录 |
| 照片预览 | `photos_preview`，其中包含 `total`、`count` 和 `items`；该预览没有分页，也不承诺覆盖完整相册 |

官方页面说明，设施值为 `false` 时表示明确为否，`null` 表示不可用。历史检查记录是历史快照，不是当前安全认证。页面没有给出这些内容的完整字段名与嵌套结构，因此接入时应依据实际响应处理。

## 集成建议

1. 从 Yelp 商家搜索结果或公开商家页面取得完整 `alias`。
2. 将 API Key 存放在服务端环境变量或密钥管理服务中。
3. 同时检查 HTTP 状态码和 JSON 中的 `status` 字段。
4. 遇到 `429` 时遵循响应中的 `Retry-After`。

参数和响应说明可能调整。集成前请查看[当前官方接口页](https://bodapi.com/apis/yelp/v1/business-details)及其 Playground。
