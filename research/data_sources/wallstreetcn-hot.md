# 华尔街见闻 `wallstreetcn-hot`

## 数据源概况

- 数据源名称：华尔街见闻
- 数据源 ID：`wallstreetcn-hot`
- 数据源类型：热榜平台
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:62)
- 实际爬取 URL：`https://newsnow.busiyi.world/api/s?id=wallstreetcn-hot&latest`

## 爬取方式

- 抓取方式：调用第三方聚合 API 获取热点 JSON
- 使用框架/库：`requests`
- 解析方式：JSON 解析
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否使用浏览器内核工具：否
- 是否支持代理：支持
- 是否有平台专属解析逻辑：否

## 数据源配置

```yaml
platforms:
  sources:
    - id: "wallstreetcn-hot"
      name: "华尔街见闻"
```

## 核心代码

```python
url = f"{self.api_url}?id={id_value}&latest"
response = requests.get(
    url,
    proxies=proxies,
    headers=self.DEFAULT_HEADERS,
    timeout=10,
)
response.raise_for_status()
data_json = json.loads(response.text)
```

```python
for index, item in enumerate(data.get("items", []), 1):
    title = item.get("title")
    if title is None or isinstance(title, float) or not str(title).strip():
        continue
    results[id_value][str(title).strip()] = {
        "ranks": [index],
        "url": item.get("url", ""),
        "mobileUrl": item.get("mobileUrl", ""),
    }
```

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:75)

## 结论

`wallstreetcn-hot` 不是网页 HTML 抓取，而是统一的 API 热榜拉取。
