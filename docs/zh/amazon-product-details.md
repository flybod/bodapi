# Amazon 商品详情 API：按 ASIN 获取商品信息

Bodapi 的 Amazon 商品详情接口通过 ASIN 查询 Amazon 商品信息。可将结果接入商品目录、价格观察或内部商品研究流程；实际返回内容以接口响应为准。

- 官方接口文档：[Amazon Product Details API](https://bodapi.com/apis/amazon/v1/api-v2-amazon-product)
- 官方 API 目录：[Bodapi APIs](https://bodapi.com/apis)
- 方法：`GET`
- 路径：`/api/amazon/v1/api-v2-amazon-product`

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方示例 |
| --- | --- | --- | --- | --- |
| `query` | Query | 是 | string | `B07KLPTNQJ` |
| `device` | Query | 否 | string | `desktop` |
| `domain` | Query | 否 | string | `com` |
| `light_request` | Query | 否 | boolean | `true` |
| `X-Bodapi-Key` | Header | 是 | string | 从 Bodapi 控制台获取 API Key |

`query` 使用 ASIN 作为商品标识。`domain`、`device` 和 `light_request` 的可选值及更详细含义，请以官方接口页为准。

## cURL 调用示例

将 `YOUR_BODAPI_API_KEY` 替换为在 Bodapi 控制台获取的密钥。不要把真实密钥提交到代码仓库。

```bash
curl -X GET 'https://gateway.bodapi.com/api/amazon/v1/api-v2-amazon-product?query=B07KLPTNQJ&device=desktop&domain=com&light_request=true' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

官方文档列出的成功响应状态为 `200`。页面还列出 `401`、`402`、`403`、`422`、`423`、`429` 和 `502` 等响应状态；具体错误含义应以实时响应及 Bodapi 文档为准。

## 响应示例字段

官方示例采用 `cost`、`data`、`error`、`request_id` 结构。示例中的 `data` 展示了以下字段：

- 商品标识与页面信息：`asin`、`parent_asin`、`url`、`asin_in_url`、`page`、`page_type`
- 商品描述信息：`title`、`product_name`、`brand`、`manufacturer`、`description`、`product_details`
- 价格和库存信息：`price`、`currency`、`stock`、`price_buybox`、`price_shipping`、`pricing_str`、`other_sellers`
- 评价、分类及排名信息：`rating`、`reviews_count`、`reviews`、`category`、`sales_rank`
- 商品图片与变体：`images`、`variations`
- 卖家与配送信息：`buybox`、`featured_merchant`、`delivery`、`is_prime`

以上是页面示例中出现的字段，不保证每个商品或每次响应都会包含所有字段；示例中的价格、库存、评价和配送信息也会因商品及请求时点而变化。接入时应按实际响应处理可选、空值或变化字段。

## 集成建议

1. 将 API Key 放在服务端环境变量或密钥管理服务中。
2. 用需要查询的 ASIN 调用接口，并按需传入可选参数。
3. 在业务代码中解析 `data`，并对缺失或空字段做好处理。
4. 如需长期监测商品信息，在自己的系统中保存带查询时间的结果；接口页面未承诺历史快照或固定更新频率。

接口参数、返回结构及费用可能随 Bodapi 文档调整。调用前请查看[官方接口页面](https://bodapi.com/apis/amazon/v1/api-v2-amazon-product)中的最新说明和 Playground。
