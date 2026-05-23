# 阮一峰的网络日志 `ruanyifeng`

## 数据源概况

- 数据源名称：阮一峰的网络日志
- 数据源 ID：`ruanyifeng`
- 数据源类型：Atom / RSS 源
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:112)
- 订阅地址：`http://www.ruanyifeng.com/blog/atom.xml`
- 当前状态：默认禁用
- 实际爬取 URL：`http://www.ruanyifeng.com/blog/atom.xml`

## 爬取方式

- 抓取方式：直接请求 Atom 订阅地址
- 使用框架/库：`requests`
- 解析库：`feedparser`
- 解析格式：Atom / XML
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否使用浏览器内核工具：否
- 是否支持代理：支持
- 是否有数据源专属解析逻辑：否

## 数据源配置

```yaml
rss:
  feeds:
    - id: "ruanyifeng"
      name: "阮一峰的网络日志"
      url: "http://www.ruanyifeng.com/blog/atom.xml"
      enabled: false
```

## 核心代码

```python
response = self.session.get(feed.url, timeout=self.timeout)
response.raise_for_status()
parsed_items = self.parser.parse(response.text, feed.url)
```

来源：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:139)

```python
feed = feedparser.parse(content)
for entry in feed.entries:
    item = self._parse_entry(entry)
    if item:
        items.append(item)
```

来源：[trendradar/crawler/rss/parser.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/parser.py:65)

## 结论

`ruanyifeng` 抓的是 Atom 订阅，不是博客网页 HTML，不使用无头浏览器。
