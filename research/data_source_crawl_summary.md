# TrendRadar 数据源爬取方式索引

## 说明

本文档现在作为索引页使用。

原先的总览内容已经拆分为“每个数据源一个独立文件”，每个文件都包含：

- 数据源概况
- 爬取方式说明
- 使用的框架和库
- 是否支持代理
- 是否直接抓取 HTML
- 是否使用无头浏览器
- 对应的核心代码片段

## 热榜平台

- [今日头条 `toutiao`](./data_sources/toutiao.md)
- [百度热搜 `baidu`](./data_sources/baidu.md)
- [华尔街见闻 `wallstreetcn-hot`](./data_sources/wallstreetcn-hot.md)
- [澎湃新闻 `thepaper`](./data_sources/thepaper.md)
- [bilibili 热搜 `bilibili-hot-search`](./data_sources/bilibili-hot-search.md)
- [财联社热门 `cls-hot`](./data_sources/cls-hot.md)
- [凤凰网 `ifeng`](./data_sources/ifeng.md)
- [贴吧 `tieba`](./data_sources/tieba.md)
- [微博 `weibo`](./data_sources/weibo.md)
- [抖音 `douyin`](./data_sources/douyin.md)
- [知乎 `zhihu`](./data_sources/zhihu.md)

## RSS / Atom / JSON Feed

- [Hacker News `hacker-news`](./data_sources/hacker-news.md)
- [阮一峰的网络日志 `ruanyifeng`](./data_sources/ruanyifeng.md)
- [雅虎财经 `yahoo-finance`](./data_sources/yahoo-finance.md)
- [自定义 RSS `custom-feed`](./data_sources/custom-feed.md)

## 总体结论

- 热榜平台统一走第三方聚合 API，技术上是 `requests + JSON`。
- RSS 数据源统一走订阅流抓取，技术上是 `requests + feedparser`，并兼容 JSON Feed。
- 当前代码中没有 Playwright、Selenium、Puppeteer、Chromium 等无头浏览器抓取方案。
- 当前代码中也没有“直接请求网页 HTML 再做正文抽取”的实现。

