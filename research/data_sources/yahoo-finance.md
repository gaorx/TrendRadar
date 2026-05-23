# 雅虎财经 `yahoo-finance`

## 数据源概况

- 数据源名称：雅虎财经
- 数据源 ID：`yahoo-finance`
- 数据源类型：RSS 源
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:118)
- 订阅地址：`https://finance.yahoo.com/news/rssindex`
- 实际爬取 URL：`https://finance.yahoo.com/news/rssindex`

## 爬取方式

- 抓取方式：直接请求 RSS URL
- 使用框架/库：`requests`
- 解析库：`feedparser`
- 解析格式：RSS / XML
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否支持代理：支持
- 是否有数据源专属解析逻辑：否

## 数据源配置

```yaml
rss:
  feeds:
    - id: "yahoo-finance"
      name: "雅虎财经"
      url: "https://finance.yahoo.com/news/rssindex"
```

## 核心代码

```python
response = self.session.get(feed.url, timeout=self.timeout)
response.raise_for_status()
parsed_items = self.parser.parse(response.text, feed.url)
```

来源：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:139)

```python
for parsed in parsed_items:
    item = RSSItem(
        title=parsed.title,
        feed_id=feed.id,
        feed_name=feed.name,
        url=parsed.url,
        guid=parsed.guid or "",
        published_at=parsed.published_at or "",
        summary=parsed.summary or "",
        author=parsed.author or "",
        crawl_time=crawl_time,
        first_time=crawl_time,
        last_time=crawl_time,
        count=1,
    )
```

来源：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:154)

## 结论

`yahoo-finance` 当前走 RSS 直连抓取和 feed 解析，不抓 HTML，不使用无头浏览器。
