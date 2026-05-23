# Hacker News `hacker-news`

## 数据源概况

- 数据源名称：Hacker News
- 数据源 ID：`hacker-news`
- 数据源类型：RSS 源
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:108)
- 订阅地址：`https://hnrss.org/frontpage`
- 实际爬取 URL：`https://hnrss.org/frontpage`

## 爬取方式

- 抓取方式：直接请求 RSS URL
- 使用框架/库：`requests`
- 解析库：`feedparser`
- 解析格式：RSS / XML
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否使用浏览器内核工具：否
- 是否支持代理：支持
- 是否有数据源专属解析逻辑：否

## 数据源配置

```yaml
rss:
  feeds:
    - id: "hacker-news"
      name: "Hacker News"
      url: "https://hnrss.org/frontpage"
```

## 核心代码

### 请求 RSS 地址

```python
response = self.session.get(feed.url, timeout=self.timeout)
response.raise_for_status()
parsed_items = self.parser.parse(response.text, feed.url)
```

来源：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:139)

### 创建 Session 和代理

```python
session = requests.Session()
session.headers.update({
    "User-Agent": "TrendRadar/2.0 RSS Reader (https://github.com/trendradar)",
    "Accept": "application/feed+json, application/json, application/rss+xml, application/atom+xml, application/xml, text/xml, */*",
    "Accept-Language": "zh-CN,zh;q=0.9,en;q=0.8",
})

if self.use_proxy and self.proxy_url:
    session.proxies = {
        "http": self.proxy_url,
        "https": self.proxy_url,
    }
```

来源：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:70)

### 使用 feedparser 解析 RSS

```python
def parse(self, content: str, feed_url: str = "") -> List[ParsedRSSItem]:
    if self._is_json_feed(content):
        return self._parse_json_feed(content, feed_url)

    feed = feedparser.parse(content)

    if feed.bozo and not feed.entries:
        raise ValueError(f"RSS 解析失败 ({feed_url}): {feed.bozo_exception}")

    items = []
    for entry in feed.entries:
        item = self._parse_entry(entry)
        if item:
            items.append(item)

    return items
```

来源：[trendradar/crawler/rss/parser.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/parser.py:50)

## 结论

`hacker-news` 是 `requests + feedparser` 的 RSS 直连解析方式，不抓 HTML，不使用无头浏览器。
