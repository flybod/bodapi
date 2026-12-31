# LinkedIn 邮箱查找 API：通过个人资料 URL 查询

Bodapi 的 **Find Email by LinkedIn URL** 接口通过公开 LinkedIn 个人资料 URL 查询关联的已验证邮箱信息，供线索补全流程调用。

- 当前官方接口页：[Find Email by LinkedIn URL](https://bodapi.com/apis/linkedin-email-finder/v1/email-finder)
- 官方产品页：[LinkedIn Email Finder API](https://bodapi.com/apis/linkedin-email-finder)
- 方法：`GET`
- 路径：`/api/linkedin-email-finder/v1/email-finder`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。可在 Bodapi 控制台创建或查看密钥。以下示例使用占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `url` | Query | 是 | string | 公开 LinkedIn 个人资料的完整 URL；官方示例为 `https://www.linkedin.com/in/williamhgates`。 |
| `full_profile` | Query | 否 | boolean | 默认值为 `true`；设为 `true` 时，响应还包括扩展的个人资料元数据。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/linkedin-email-finder/v1/email-finder?url=https%3A%2F%2Fwww.linkedin.com%2Fin%2Fwilliamhgates&full_profile=true' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥。示例仅展示请求格式，不在此处调用接口。

## 官方页面公开的响应内容

官方页面说明，响应包含与提交的 LinkedIn 个人资料 URL 相关联的已验证邮箱信息。`full_profile=true` 时还会返回扩展的个人资料元数据。页面没有公开 JSON 响应示例或具体字段名；在线 Playground 要求登录后才能发送请求并查看响应，因此本指南不推测邮箱或资料字段的名称与结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Find Email by LinkedIn URL 接口文档](https://bodapi.com/apis/linkedin-email-finder/v1/email-finder)
- [LinkedIn Email Finder API 产品页](https://bodapi.com/apis/linkedin-email-finder)
- [仓库原收录页](https://bodapi.com/apis/fresh-linkedin-to-email-finder)
