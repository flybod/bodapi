# Indeed 职位详情 API：按 `job_id` 查询

Bodapi 的 **Get Job Details** 接口根据 Indeed 职位 ID 返回单条职位的详情。官方页面说明内容包括职位标题、描述、公司信息、地点、薪酬（如有）、职位类型和发布时间。

- 当前官方接口页：[Get Job Details](https://bodapi.com/apis/indeed/v1/job-details)
- 官方产品页：[Indeed Jobs & Companies Data API](https://bodapi.com/apis/indeed)
- 方法：`GET`
- 路径：`/api/indeed/v1/job-details/{job_id}`

## 鉴权

请求需在 `X-Bodapi-Key` 请求头中提供 Bodapi API Key。可在 Bodapi 控制台创建或查看密钥。示例中的密钥为占位符。

## 请求参数

| 参数 | 位置 | 必填 | 类型 | 官方页面说明 |
| --- | --- | --- | --- | --- |
| `job_id` | Path | 是 | string | 职位 ID。官方示例为 `8a8507bee5b34497`；可从 Search Jobs 或 List Company Jobs 获取。 |
| `locality` | Query | 否 | string | 省略时默认值为 `us`。 |
| `X-Bodapi-Key` | Header | 是 | string | Bodapi API Key。 |

`locality` 的参数详情还将 `us, ae, at, be, bh, ch, ch-fr, cz, de, dk, eg, es, fi, fr, gb, gr, hu, ie, il, in, it, kw, lu, ma, ng, nl, no, om, pk, pl, pt, qa, ro, ru, sa, se, tr, ua, za, au, ca, nz, id, ph, my` 列在 `Default` 一栏。页面没有解释这组值与“省略时默认为 `us`”之间的关系，因此本文不将其表述为可用值列表。

## cURL 请求示例

```bash
curl -X GET 'https://gateway.bodapi.com/api/indeed/v1/job-details/8a8507bee5b34497' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

示例中的职位 ID 来自官方接口页。将 `YOUR_BODAPI_API_KEY` 替换为自己的密钥；此处不执行生产请求。

## 官方页面公开的响应内容

官方页面说明，成功响应包含职位标题、完整 HTML 或文本职位描述、公司名称及链接、地点、薪酬或补偿详情（页面有列出时）、职位类型和发布时间戳。页面没有展示 JSON 响应示例或这些内容对应的字段名。在线 Playground 显示需登录后才能发送请求并查看响应，因此本文只列出页面明确描述的内容，不补写字段名或数据结构。

页面列出的响应状态码为 `200`、`401`、`402`、`403`、`422`、`423`、`429` 和 `502`。

## 相关官方页面

- [Search Jobs](https://bodapi.com/apis/indeed/v1/jobs-search)
- [List Company Jobs](https://bodapi.com/apis/indeed/v1/company-jobs)
- [Indeed Jobs & Companies Data API](https://bodapi.com/apis/indeed)
