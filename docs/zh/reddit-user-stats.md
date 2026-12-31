# Reddit 用户统计 API：按用户名查询 Karma

Bodapi 的 **Get User Stats & Karma** 接口按 Reddit 用户名查询公开资料统计和 Karma 分类信息。

- 当前官方接口页：[Get User Stats & Karma](https://bodapi.com/apis/reddit/v1/user-stats)
- 官方产品页：[Reddit Posts, Comments & Search API](https://bodapi.com/apis/reddit)
- 方法：`GET`
- 路径：`/api/reddit/v1/user-stats`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。官方页面说明可在控制台创建或查看密钥。示例使用占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `username` | Query | 是 | string | 有效的公开 Reddit 用户名，不带 `u/` 前缀；官方示例为 `spez`。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/reddit/v1/user-stats?username=spez' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。此示例展示请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面说明，响应包含总 Karma、帖子或链接 Karma、评论 Karma、奖励者 Karma 和受奖者 Karma。页面还列出账号创建时间、验证或状态标记及公开资料属性。页面没有展示 JSON 响应示例或这些内容对应的字段名；在线 Playground 要求登录后才能发送请求并查看响应，因此本文不补写字段名或数据结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Get User Stats & Karma 接口文档](https://bodapi.com/apis/reddit/v1/user-stats)
- [Reddit Posts, Comments & Search API 产品页](https://bodapi.com/apis/reddit)
- [仓库原收录页](https://bodapi.com/apis/reddit3)
