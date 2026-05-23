# 今日头条 `toutiao`

## 数据源概况

- 数据源名称：今日头条
- 数据源 ID：`toutiao`
- 数据源类型：热榜平台
- 配置位置：[config/config.yaml](/Users/gaorx/Works/my/TrendRadar/config/config.yaml:58)
- 实际爬取 URL：`https://newsnow.busiyi.world/api/s?id=toutiao&latest`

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
    - id: "toutiao"
      name: "今日头条"
```

## 核心代码

### 构造 API 请求

```python
url = f"{self.api_url}?id={id_value}&latest"

proxies = None
if self.proxy_url:
    proxies = {"http": self.proxy_url, "https": self.proxy_url}

response = requests.get(
    url,
    proxies=proxies,
    headers=self.DEFAULT_HEADERS,
    timeout=10,
)
response.raise_for_status()

data_text = response.text
data_json = json.loads(data_text)
```

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:75)

### 解析返回的热点条目

```python
for index, item in enumerate(data.get("items", []), 1):
    title = item.get("title")
    if title is None or isinstance(title, float) or not str(title).strip():
        continue
    title = str(title).strip()
    url = item.get("url", "")
    mobile_url = item.get("mobileUrl", "")

    if title in results[id_value]:
        results[id_value][title]["ranks"].append(index)
    else:
        results[id_value][title] = {
            "ranks": [index],
            "url": url,
            "mobileUrl": mobile_url,
        }
```

来源：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:151)

## 结论

`toutiao` 的实现不是网页 HTML 抓取，也不是浏览器渲染抓取，而是 `requests + JSON` 的 API 拉取方式。
