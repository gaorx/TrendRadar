# 抖音 `douyin`

## 数据源概况

- 数据源名称：抖音
- 数据源 ID：`douyin`
- 数据源类型：热榜平台
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:76)
- 实际爬取 URL：`https://newsnow.busiyi.world/api/s?id=douyin&latest`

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
    - id: "douyin"
      name: "抖音"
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

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:83)

## 结论

`douyin` 当前不是网页 HTML 抓取，而是统一的 API 拉取方式。
