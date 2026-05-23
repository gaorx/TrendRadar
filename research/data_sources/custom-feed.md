# 自定义 RSS `custom-feed`

## 数据源概况

- 数据源名称：自定义源
- 数据源 ID：`custom-feed`
- 数据源类型：RSS / Atom / JSON Feed
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:122)
- 当前状态：示例配置，默认未启用
- 实际爬取 URL：取决于用户在 `config/config.yaml` 中配置的 `url` 字段，例如 `https://example.com/feed.xml`

## 爬取方式

- 抓取方式：直接请求用户配置的 feed URL
- 使用框架/库：`requests`
- 解析库：`feedparser`
- JSON Feed 解析：内置 JSON 解析逻辑
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否使用浏览器内核工具：否
- 是否支持代理：支持
- 是否有数据源专属解析逻辑：否

## 数据源配置

```yaml
# - id: "custom-feed"
#   name: "自定义源"
#   url: "https://example.com/feed.xml"
#   enabled: false
#   max_age_days: 0
```

## 核心代码

### 请求 feed URL

```python
response = self.session.get(feed.url, timeout=self.timeout)
response.raise_for_status()
parsed_items = self.parser.parse(response.text, feed.url)
```

来源：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:139)

### 自动识别 JSON Feed

```python
def parse(self, content: str, feed_url: str = "") -> List[ParsedRSSItem]:
    if self._is_json_feed(content):
        return self._parse_json_feed(content, feed_url)

    feed = feedparser.parse(content)
    ...
```

```python
def _is_json_feed(self, content: str) -> bool:
    content = content.strip()
    if not content.startswith("{"):
        return False

    try:
        data = json.loads(content)
        version = data.get("version", "")
        return "jsonfeed.org" in version
    except (json.JSONDecodeError, TypeError):
        return False
```

来源：[trendradar/crawler/rss/parser.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/parser.py:61)

### JSON Feed 条目解析

```python
def _parse_json_feed_item(self, item_data: Dict[str, Any]) -> Optional[ParsedRSSItem]:
    url = item_data.get("url", "") or item_data.get("external_url", "")
    title = item_data.get("title", "")
    guid = item_data.get("id", "") or url
    return ParsedRSSItem(
        title=title,
        url=url,
        published_at=published_at,
        summary=summary or None,
        author=author,
        guid=guid,
    )
```

来源：[trendradar/crawler/rss/parser.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/parser.py:126)

## 结论

`custom-feed` 支持的是订阅流，不是任意网页抓取；因此不抓 HTML，不使用无头浏览器。
