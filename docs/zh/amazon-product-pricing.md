# Amazon 商品价格 API：按 ASIN 查询价格信息

Bodapi 当前 Amazon Product & Pricing API 的 **Get Product Pricing** 接口按 ASIN 查询商品价格信息。官方响应示例包含商品标识、标题及卖家报价列表。

- 当前官方接口文档：[Get Product Pricing](https://bodapi.com/apis/amazon/v1/pricing)
- 官方产品页：[Amazon Product & Pricing API](https://bodapi.com/apis/amazon)
- 方法：`GET`
- 路径：`/api/amazon/v1/pricing`

仓库原先收录的[Amazon 商品价格 API 页面](https://bodapi.com/apis/amazon/v1/api-v2-amazon-pricing)与当前接口页面路径不同。本指南按当前官方 Get Product Pricing 页面编写；请根据要调用的接口确认路径，不要混用旧路由和当前路由。

## 鉴权

请求必须携带 `X-Bodapi-Key` 请求头。请在 Bodapi 控制台创建或查看 API Key，并将密钥保存在环境变量或密钥管理服务中。

## 请求参数

下表来自当前官方接口页。Query 参数均标记为非必填，示例值取自官方请求示例。

| 参数 | 位置 | 必填 | 类型 | 官方示例 |
| --- | --- | --- | --- | --- |
| `asin` | Query | 否 | string | `B07KLPTNQJ` |
| `device` | Query | 否 | string | `desktop` |
| `domain` | Query | 否 | string | `com` |
| `light_request` | Query | 否 | boolean | `true` |
| `X-Bodapi-Key` | Header | 是 | string | 从 Bodapi 控制台获取 API Key |

## cURL 请求示例

下面的路径和参数来自当前官方示例；网关主机名沿用仓库根 README 中的 Bodapi 示例。请将密钥占位符替换为你在控制台取得的 API Key。

```bash
curl -X GET 'https://gateway.bodapi.com/api/amazon/v1/pricing?asin=B07KLPTNQJ&device=desktop&domain=com&light_request=true' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

官方页面列出的响应状态包括 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。具体错误信息以接口响应及官方页面为准。

## 官方响应示例中的字段

官方示例的顶层字段为 `cost`、`data`、`error` 和 `request_id`。示例 `data` 中出现的字段如下：

| 对象 | 官方示例字段 |
| --- | --- |
| `data` | `url`、`asin`、`html`、`page`、`title`、`pricing`、`asin_in_url`、`review_count` |
| `pricing[]` | `price`、`seller`、`currency`、`delivery`、`condition`、`seller_id`、`seller_link`、`rating_count`、`price_shipping`、`delivery_options` |
| `pricing[].delivery_options[]` | `date`、`type` |
| `pricing[].delivery_options[].date` | `by` |

以上字段来自官方响应示例，不保证每次响应都会包含全部字段。请按实际响应处理空值或缺失字段。

## 集成建议

1. 将 API Key 放在服务端环境变量或密钥管理服务中。
2. 使用 ASIN 调用接口，并按业务需要设置可选参数。
3. 遍历 `data.pricing` 中实际返回的报价；配送选项也可能不存在或为空。

参数、响应结构及服务状态可能变化。调用前请查看[当前 Get Product Pricing 官方页面](https://bodapi.com/apis/amazon/v1/pricing)及其 Playground。
