# bilibili 热搜 `bilibili-hot-search`

## 数据源概况

- 数据源名称：bilibili 热搜
- 数据源 ID：`bilibili-hot-search`
- 数据源类型：热榜平台
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:66)
- 实际爬取 URL：`https://newsnow.busiyi.world/api/s?id=bilibili-hot-search&latest`

## 爬取方式

- 抓取方式：调用第三方聚合 API 获取热点 JSON
- 使用框架/库：`requests`
- 解析方式：JSON 解析
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否支持代理：支持
- 是否有平台专属解析逻辑：否

## 数据源配置

```yaml
platforms:
  sources:
    - id: "bilibili-hot-search"
      name: "bilibili 热搜"
```

## 核心代码

```python
response = requests.get(
    f"{self.api_url}?id={id_value}&latest",
    proxies=proxies,
    headers=self.DEFAULT_HEADERS,
    timeout=10,
)
data_json = json.loads(response.text)
```

```python
url = item.get("url", "")
mobile_url = item.get("mobileUrl", "")
```

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:83)

## 结论

`bilibili-hot-search` 当前是 API 抓取，不是 HTML 抓取，也不是无头浏览器抓取。
