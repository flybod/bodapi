# Bodapi API 接口文档目录

> Bodapi 提供面向应用集成的网页数据 API。本文汇总 Bodapi 发布的接口文档入口，方便按平台与业务场景查找。接口参数、返回字段、调用额度、价格及可用地区请以各接口页面和控制台的最新信息为准。

- 官网：[bodapi.com](https://bodapi.com)
- API 产品目录：[浏览全部 API](https://bodapi.com/apis)
- 联系方式：[联系 Bodapi](https://bodapi.com/contact)

## 定制采集需求

如果你有定制数据采集需求，欢迎通过 [Bodapi 联系页面](https://bodapi.com/contact) 联系我们。无论是数据采集、爬虫方案、海外数据，还是其他定制数据需求，都可以沟通。具体数据来源、采集范围、交付方式与可行性将根据需求确认，并遵守相关平台规则和适用法律。

## 接口调用提示

请先打开对应接口文档，查看请求参数、示例、计费和使用限制，并在 Bodapi 控制台获取 API Key。官方文档示例使用 `X-Bodapi-Key` 请求头；请将密钥保存在服务端或环境变量中，不要提交真实密钥到仓库。

下面以 Amazon 商品详情接口为例，`YOUR_BODAPI_API_KEY` 仅为占位符：

```bash
curl -X GET 'https://gateway.bodapi.com/api/amazon/v1/api-v2-amazon-product?query=B07KLPTNQJ&device=desktop&domain=com&light_request=true' \
  -H 'X-Bodapi-Key: YOUR_BODAPI_API_KEY'
```

## 接口目录

### 电商与商品数据

| 接口 | 文档 | 状态说明 |
| --- | --- | --- |
| TikTok App Data API | [查看文档](https://bodapi.com/apis/tiktok-app-data) | 商品、评论、搜索及店铺相关接口；请查看页面了解支持范围 |
| Amazon 商品搜索 API | [当前官方文档](https://bodapi.com/apis/amazon/v1/search) · [原收录页](https://bodapi.com/apis/amazon/v1/api-v1-amazon-search) · [中文指南](docs/zh/amazon-product-search.md) | Amazon 站内商品搜索 |
| Amazon 商品详情 API | [官方文档](https://bodapi.com/apis/amazon/v1/api-v2-amazon-product) · [中文指南](docs/zh/amazon-product-details.md) | 根据 ASIN 查询商品详情 |
| Amazon 商品价格 API | [当前官方文档](https://bodapi.com/apis/amazon/v1/pricing) · [原收录页](https://bodapi.com/apis/amazon/v1/api-v2-amazon-pricing) · [中文指南](docs/zh/amazon-product-pricing.md) | Amazon 商品价格相关数据 |
| Amazon Data Service | [查看文档](https://bodapi.com/apis/amazon-data-service1) | Amazon 数据服务；具体能力以文档为准 |
| Realtime Amazon Data | [查看文档](https://bodapi.com/apis/realtime-amazon-data) | Amazon 实时数据服务 |
| eBay 平均成交价 | [官方 categories 接口](https://bodapi.com/apis/ebay-average-selling-price/v1/categories) · [类目查询中文指南](docs/zh/ebay-category-lookup.md) · [官方 search 接口](https://bodapi.com/apis/ebay-average-selling-price/v1/search) · [已售商品搜索中文指南](docs/zh/ebay-sold-listings-search.md) | eBay 商品平均售价相关接口 |
| Walmart 数据 | [查看文档](https://bodapi.com/apis/walmart-data) | Walmart 数据服务 |
| AliExpress DataHub | [查看文档](https://bodapi.com/apis/aliexpress-datahub) | AliExpress 数据服务 |
| Mercari 商品与已售列表搜索 | [查看文档](https://bodapi.com/apis/mercari-data-search-products-and-sold-listings) | 商品搜索及已售列表相关数据 |
| Coupang 数据抓取 API | [查看文档](https://bodapi.com/apis/best-coupang-scraper) | Coupang 数据服务 |
| Zalando 数据 API | [查看文档](https://bodapi.com/apis/zalando7) | Zalando 数据服务 |

### 社交媒体与内容平台

| 接口 | 文档 | 状态说明 |
| --- | --- | --- |
| TikTok Mobile Video API | [查看文档](https://bodapi.com/apis/tiktok-mobile-video-api) | TikTok 移动端视频相关 API |
| Instagram Scraper API | [当前 Get User Profile 接口](https://bodapi.com/apis/instagram-scraper54/v1/api-instagram-user) · [中文指南](docs/zh/instagram-user-profile.md) · [当前产品页](https://bodapi.com/apis/instagram-scraper54) · [原套餐页](https://bodapi.com/apis/instagram-scraper-stable-api/plans) | Instagram 公开用户资料接口 |
| Facebook Scraper API | [查看文档](https://bodapi.com/apis/facebook-scraper-v1) | Facebook 数据服务 |
| YouTube Media Downloader | [查看文档](https://bodapi.com/apis/youtube-media-downloader) | YouTube 媒体下载相关服务；请先核对其使用条款与适用限制 |
| Reddit API | [当前 Get User Stats & Karma 接口](https://bodapi.com/apis/reddit/v1/user-stats) · [中文指南](docs/zh/reddit-user-stats.md) · [当前产品页](https://bodapi.com/apis/reddit) · [原收录页](https://bodapi.com/apis/reddit3) | Reddit 用户公开统计与 Karma 接口 |
| Twitter API | [查看文档](https://bodapi.com/apis/twitter283) | **暂时不通**（按维护者提供的信息标注；使用前请重新确认） |

### 商务与招聘数据

| 接口 | 文档 | 状态说明 |
| --- | --- | --- |
| LinkedIn Data Scraper | [查看文档](https://bodapi.com/apis/linkedin-data-scraper1) | **上游接口失效**（按维护者提供的信息标注；使用前请重新确认） |
| LinkedIn 邮箱查找 | [当前 Find Email by LinkedIn URL 接口](https://bodapi.com/apis/linkedin-email-finder/v1/email-finder) · [中文指南](docs/zh/linkedin-email-finder.md) · [当前产品页](https://bodapi.com/apis/linkedin-email-finder) · [原收录页](https://bodapi.com/apis/fresh-linkedin-to-email-finder) | LinkedIn Email Finder API |
| Indeed 数据 API | [当前 Get Job Details 接口](https://bodapi.com/apis/indeed/v1/job-details) · [中文指南](docs/zh/indeed-job-details.md) · [原收录页](https://bodapi.com/apis/indeed12) | Indeed 职位详情接口（按 `job_id` 查询） |
| Yelp 商家详情 API | [当前官方文档](https://bodapi.com/apis/yelp/v1/business-details) · [原收录页](https://bodapi.com/apis/yelp-scraper1/v1/api-business-details) · [中文指南](docs/zh/yelp-business-details.md) | Yelp 商家扩展详情接口 |

### 旅行与住宿

| 接口 | 文档 | 状态说明 |
| --- | --- | --- |
| Tripadvisor 数据 API | [当前 Search Places 接口](https://bodapi.com/apis/tripadvisor/v1/search) · [地点搜索中文指南](docs/zh/tripadvisor-search-places.md) · [当前 Search Hotels 接口](https://bodapi.com/apis/tripadvisor/v1/hotels) · [酒店搜索中文指南](docs/zh/tripadvisor-search-hotels.md) · [当前 Search Nearby Hotels 接口](https://bodapi.com/apis/tripadvisor/v1/hotels-nearby) · [附近酒店搜索中文指南](docs/zh/tripadvisor-search-nearby-hotels.md) · [当前 Search Attractions 接口](https://bodapi.com/apis/tripadvisor/v1/attractions) · [景点搜索中文指南](docs/zh/tripadvisor-search-attractions.md) · [当前 Search Restaurants 接口](https://bodapi.com/apis/tripadvisor/v1/restaurants) · [餐厅搜索中文指南](docs/zh/tripadvisor-search-restaurants.md) · [当前 Get Restaurant Detail 接口](https://bodapi.com/apis/tripadvisor/v1/restaurants-detail) · [餐厅详情中文指南](docs/zh/tripadvisor-restaurant-details.md) · [当前 Get Place Details 接口](https://bodapi.com/apis/tripadvisor/v1/places-details) · [地点详情中文指南](docs/zh/tripadvisor-place-details.md) · [酒店评论中文指南](docs/zh/tripadvisor-hotel-reviews.md) · [当前产品页](https://bodapi.com/apis/tripadvisor) · [原收录页](https://bodapi.com/apis/tripadvisor34) | Tripadvisor 旅行与地点数据服务 |
| Airbnb 住宿详情 | [当前官方文档](https://bodapi.com/apis/airbnb/v1/stays-detail) · [中文指南](docs/zh/airbnb-stay-detail.md) | Airbnb 住宿详情接口 |
| Expedia 酒店评价摘要 | [当前官方文档](https://bodapi.com/apis/expedia/v1/hotel-reviews-summary) · [中文指南](docs/zh/expedia-hotel-review-summary.md) | Expedia 酒店住客评价汇总 |

### 房产数据

| 接口 | 文档 | 状态说明 |
| --- | --- | --- |
| Zillow 数据 API | [当前 Get property details 接口](https://bodapi.com/apis/zillow/v1/property-details) · [中文指南](docs/zh/zillow-property-details.md) · [原收录页](https://bodapi.com/apis/zillow191) | Zillow 房产详情接口（按 `zpid` 查询） |
| Realtor 房产详情 | [当前 Get Property Detail 接口](https://bodapi.com/apis/realtor/v1/properties-detail) · [中文指南](docs/zh/realtor-property-detail.md) · [原收录页](https://bodapi.com/apis/realtor-search/v1/properties-detail) | Realtor 房产详情接口 |

## 已下架

以下项目按维护者提供的信息归入下架列表，不计入当前接口目录；旧链接可能仍可访问，但不代表服务仍受支持。

| 接口 | 原文档链接 | 状态 |
| --- | --- | --- |
| Booking.com API | [打开旧链接](https://bodapi.com/apis/booking-com18) | 已下架 |
| Agoda API | [打开旧链接](https://bodapi.com/apis/agoda12) | 已下架 |

## 说明

- 本仓库是 Bodapi 接口文档的导航索引，不替代各接口页面的参数、响应结构、价格或服务条款。
- 接口能力、状态和可用范围可能变化；调用前请以 Bodapi 官方页面和控制台为准。本文中的暂不可用、上游失效与下架标记来自维护者提供的信息，不代表实时探测结果。
- Amazon、TikTok、eBay、Walmart、AliExpress、Mercari、Coupang、Zalando、Instagram、Facebook、YouTube、Reddit、X/Twitter、LinkedIn、Indeed、Yelp、Tripadvisor、Airbnb、Expedia、Zillow 与 Realtor 等名称为其各自权利人的商标或服务标识。本仓库仅用于整理第三方 API 文档链接，不代表与这些平台存在官方关联或背书。

## 平台数据 API 搜索关键词

正在搜索以下平台的 API、商品数据、内容数据或第三方数据服务？请先查看上方现有接口目录，或通过 [Bodapi 联系页面](https://bodapi.com/contact) 咨询具体的平台覆盖、字段和可用性。

以下标签用于平台与相关数据需求的搜索发现；**不代表本仓库已发布或当前提供每个平台对应的可调用 API**。实际接口范围请以 Bodapi 官方目录和产品页面为准。

**电商与商品数据**
- #淘宝API
- #天猫API
- #淘宝商品数据API
- #天猫商品详情API
- #抖音电商API
- #抖音商品数据API
- #京东API
- #京东商品数据API
- #闲鱼API
- #闲鱼商品数据API
- #1688API
- #1688商品数据API
- #得物API
- #得物商品数据API
- #毒API

**短视频、社交与内容平台**
- #抖音API
- #抖音数据API
- #抖音巨量星图API
- #巨量星图数据API
- #快手API
- #快手数据API
- #微信公众号API
- #公众号文章数据API
- #微信视频号API
- #视频号数据API
- #微博API
- #微博数据API
- #哔哩哔哩API
- #B站API
- #B站视频数据API
