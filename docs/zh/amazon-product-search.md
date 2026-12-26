# Amazon 商品搜索 API：按关键词获取搜索结果

Bodapi 当前 Amazon 产品目录列出的关键词搜索接口名为 **Search Products**，用于按关键词读取 Amazon 商品搜索结果。官方示例以 `Pride and prejudice` 为查询词，响应示例包含商品列表、分页信息和筛选项。

本指南按 Bodapi 当前目录中的 [Search Products 官方页面](https://bodapi.com/apis/amazon/v1/search)整理，接口路径为 `/api/amazon/v1/search`。仓库此前收录的[原文档页](https://bodapi.com/apis/amazon/v1/api-v1-amazon-search)对应路径为 `/api/amazon/v1/api-v1-amazon-search`；两者是不同的请求路径，调用前请确认使用的官方页面和接口版本，不要混用路径与响应说明。

- 官方 API 目录：[Amazon Product & Pricing API](https://bodapi.com/apis/amazon)
- 方法：`GET`

## 鉴权

请求必须携带 `X-Bodapi-Key` 请求头。请在 Bodapi 控制台获取 API Key，并将真实密钥保存在环境变量或密钥管理服务中，不要提交到仓库。

## 请求参数

下表整理自当前 Search Products 官方页面列出的 Query 参数和请求头。官方页面将这些 Query 参数标记为非必填；表中示例值来自官方请求示例。

| 参数 | 位置 | 必填 | 类型 | 官方示例 |
| --- | --- | --- | --- | --- |
| `pages` | Query | 否 | string | `1` |
| `query` | Query | 否 | string | `Pride+and+prejudice` |
| `device` | Query | 否 | string | `desktop` |
| `domain` | Query | 否 | string | `com` |
| `sort_by` | Query | 否 | string | `bestsellers` |
| `start_page` | Query | 否 | string | `1` |
| `light_request` | Query | 否 | boolean | `true` |
| `X-Bodapi-Key` | Header | 是 | string | 从 Bodapi 控制台获取 API Key |

`pages` 与 `start_page` 都出现在官方参数列表中，示例值均为 `1`；如需调整分页，请以官方接口页及 Playground 中的最新说明为准。官方页面没有进一步说明这两个参数的关系。

## cURL 请求示例

下面使用当前 Search Products 官方页面的请求路径和参数，并以占位符表示密钥。执行前可先设置环境变量 `BODAPI_API_KEY`：

```bash
export BODAPI_API_KEY='YOUR_BODAPI_API_KEY'

curl -X GET 'https://gateway.bodapi.com/api/amazon/v1/search?pages=1&query=Pride%2Band%2Bprejudice&device=desktop&domain=com&sort_by=bestsellers&start_page=1&light_request=true' \
  -H "X-Bodapi-Key: ${BODAPI_API_KEY}"
```

官方页面列出的响应状态包括 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。状态码对应的具体错误信息应结合接口返回内容及 Bodapi 页面说明判断。

## 官方响应示例中的字段

当前 Search Products 官方响应示例采用 `cost`、`data`、`error`、`request_id` 作为顶层字段。示例的 `data` 中出现以下字段：

| 对象 | 官方示例字段 |
| --- | --- |
| `data` | `url`、`html`、`page`、`products`、`screenshot`、`refinements`、`products_count` |
| `products[]` | `url`、`asin`、`title`、`price`、`rating`、`currency`、`is_prime`、`is_video`、`url_image`、`variations`、`best_seller`、`is_sponsored`、`manufacturer`、`sales_volume`、`highest_price`、`pricing_count`、`reviews_count`、`organic_position`、`is_amazons_choice`、`sponsored_position`、`price_strikethrough`、`shipping_information` |
| `products[].variations[]` | `asin`、`price`、`title`、`not_available`、`price_strikethrough`、`no_price_reason` |
| `refinements` 中的筛选项 | `link`、`name`、`value`、`refinement_display_name` |

以上仅为官方页面响应样例中实际出现的字段，并不表示每次响应或每个商品都会包含全部字段。`refinements` 的类别与商品搜索条件相关，接入时应按实际返回值解析，并兼容字段缺失或变化。

## 集成建议

1. 将 API Key 放在服务端环境变量或密钥管理服务中。
2. 使用搜索词调用接口；其他 Query 参数可按官方示例及当前接口说明设置。
3. 解析 `data.products`，并对缺失、空值及字段变化做好处理。
4. 需要分页时，先核对官方页面对 `pages` 和 `start_page` 的当前说明，不要假设两者的具体关系。

参数、响应结构与服务状态可能变化。集成前请查看[当前 Search Products 官方页面](https://bodapi.com/apis/amazon/v1/search)及其 Playground；如果要调用仓库原先列出的路由，请以[原文档页](https://bodapi.com/apis/amazon/v1/api-v1-amazon-search)为准。
