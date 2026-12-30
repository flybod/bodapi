# Instagram 用户资料 API：按用户名查询

Bodapi 的 **Get User Profile** 接口按用户名查询公开 Instagram 个人资料。官方页面描述的资料包括简介、粉丝数量、验证状态、简介链接和精选动态。

- 当前官方接口页：[Get User Profile](https://bodapi.com/apis/instagram-scraper54/v1/api-instagram-user)
- 官方产品页：[Instagram Scraper API](https://bodapi.com/apis/instagram-scraper54)
- 方法：`GET`
- 路径：`/api/instagram-scraper54/v1/api-instagram-user`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台创建或查看密钥。示例中的密钥使用占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `username` | Query | 是 | string | Instagram 用户名，可带或不带 `@`；官方示例为 `natgeo`。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/instagram-scraper54/v1/api-instagram-user?username=natgeo' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。本文不执行生产请求。

## 官方页面公开的响应内容

官方页面将响应描述为公开用户资料，并列出简介、粉丝数量、验证状态、简介链接和精选动态等内容类别。页面没有展示 JSON 响应示例或对应的字段名。在线 Playground 显示需登录后才能发送请求并查看响应，因此本文只记录这些内容类别，不补写字段名或数据结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Instagram Scraper API 产品页](https://bodapi.com/apis/instagram-scraper54)
