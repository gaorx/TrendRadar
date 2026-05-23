# 百度热搜 `baidu`

## 数据源概况

- 数据源名称：百度热搜
- 数据源 ID：`baidu`
- 数据源类型：热榜平台
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:60)
- 实际爬取 URL：`https://newsnow.busiyi.world/api/s?id=baidu&latest`

## 爬取方式

- 抓取方式：调用第三方聚合 API 获取热点 JSON
- 请求方式：普通 HTTP GET
- 使用框架/库：`requests`
- 解析方式：`json.loads()` 解析 JSON
- 是否直接抓取 HTML：否
- 是否使用无头浏览器：否
- 是否使用浏览器内核工具：否
- 是否支持代理：支持
- 是否有平台专属解析逻辑：否

## 数据源配置

```yaml
platforms:
  sources:
    - id: "baidu"
      name: "百度热搜"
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

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:75)

```python
for index, item in enumerate(data.get("items", []), 1):
    title = item.get("title")
    if title is None or isinstance(title, float) or not str(title).strip():
        continue
    title = str(title).strip()
    results[id_value][title] = {
        "ranks": [index],
        "url": item.get("url", ""),
        "mobileUrl": item.get("mobileUrl", ""),
    }
```

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:151)

## 结论

`baidu` 的实现不是抓百度页面 HTML，而是通过聚合 API 拉取结构化热搜 JSON。
