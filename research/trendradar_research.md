# TrendRadar 技术调研

## 调研范围

本调研基于当前仓库代码实现，重点覆盖以下内容：

- 爬虫实现方式
- AI 总结与热点筛选方法
- 整体系统架构
- 数据库使用情况
- Redis 使用情况

说明：

- 本文尽量区分“项目当前实际实现”与“可以继续演进的方向”。
- 结论以代码为准，不以 README 的概念描述为准。


## 一、项目定位与总体判断

TrendRadar 当前并不是“通用网页爬虫平台”，而是一个“热点聚合与 AI 分析助手”。

它的真实技术形态是：

1. 从聚合热榜 API 获取多平台热点
2. 从 RSS 源抓取订阅内容
3. 将热点和 RSS 统一存储到 SQLite
4. 用关键词规则或 AI 标签分类做筛选
5. 用大模型对筛选后的内容做总结
6. 生成 HTML 报告并推送到多个通知渠道

从工程设计看，它更偏“情报聚合工作流”，而不是“从零爬网页 DOM 的全网抓取器”。


## 二、爬虫实现方式

### 2.1 热榜抓取

热榜抓取核心在 [trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:20)。

当前做法不是直接抓各平台网页，而是调用统一聚合接口：

- 默认 API 地址：`https://newsnow.busiyi.world/api/s`
- 请求方式：HTTP GET
- 参数方式：`?id={platform_id}&latest`
- 返回内容：结构化 JSON

核心特点：

- 每个平台按 `id` 抓取一次
- 支持简单重试机制
- 支持代理
- 支持请求间隔和轻微随机抖动
- 将每个平台返回的 `items` 解析成标准结果
- 对空标题、异常标题做防御性过滤

抓取结果会整理为：

- `results[source_id][title] = {ranks, url, mobileUrl}`

也就是说，热榜抓取层本身已经假设上游返回的是结构化热点列表，而不是原始 HTML 页面。

### 2.2 RSS 抓取

RSS 抓取核心在 [trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:31)。

它的实现方式是：

1. 从配置文件加载 RSS 源列表
2. 为每个源发起 HTTP 请求
3. 解析返回的 RSS / Atom / JSON Feed
4. 转为统一的 `RSSItem`
5. 写入存储层

支持项包括：

- 单源启停
- 请求超时
- RSS 专属代理
- 单源最大条目数
- 单源 `max_age_days`
- 失败记录

### 2.3 RSS 解析器

RSS 解析器在 [trendradar/crawler/rss/parser.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/parser.py:35)。

支持格式：

- RSS 2.0
- Atom
- JSON Feed 1.1

处理逻辑包括：

- 自动检测 JSON Feed
- 使用 `feedparser` 解析 XML feed
- 提取标题、链接、发布时间、摘要、作者、guid
- 清洗 HTML 标签和实体
- 对缺失标题做兜底
- 对摘要做截断

### 2.4 爬虫层结论

当前项目的“爬虫”更准确地说是两种“数据接入器”：

- 一种接入聚合热榜 API
- 一种接入 RSS 数据源

它没有使用以下典型通用爬虫方案：

- Playwright / Selenium
- BeautifulSoup / lxml 抓通用网页正文
- 异步并发抓取框架
- 分布式抓取
- 代理池 / UA 池 / 反爬对抗

因此它的优点是：

- 部署轻
- 依赖少
- 稳定性高
- 对个人和轻量部署友好

限制是：

- 强依赖上游热榜聚合 API
- 对没有 RSS / API 的站点覆盖能力有限
- 不能直接拓展到“任意网页采集”


## 三、AI 总结热点的方法

TrendRadar 的 AI 能力分成两条线：

1. AI 智能筛选
2. AI 热点总结分析

两者目标不同。

### 3.1 AI 智能筛选

核心代码在：

- [trendradar/ai/filter.py](/Users/gaorx/Works/my/TrendRadar/trendradar/ai/filter.py:36)
- [trendradar/context.py](/Users/gaorx/Works/my/TrendRadar/trendradar/context.py:519)

AI 筛选流程分两阶段。

#### 阶段 A：从兴趣描述提取标签

用户先在 `config/ai_interests.txt` 或自定义兴趣文件里写“我关注什么”。

系统会：

1. 读取兴趣描述文本
2. 计算文本 hash
3. 对比数据库里已保存的 hash
4. 如果兴趣变更，则触发标签提取或标签更新

标签提取由 LLM 完成，输出结构化标签：

- `tag`
- `description`

如果兴趣变化较小，系统会尝试增量更新标签。
如果变化较大，则会触发全量重分类。

#### 阶段 B：按标签批量分类新闻

拿到标签后，系统会把待分析的新闻标题分批发给 AI 分类。

分类输入主要是：

- 新闻 `id`
- 标题 `title`
- 来源 `source`
- 标签列表
- 兴趣描述

分类输出主要是：

- `news_item_id`
- `tag_id`
- `relevance_score`

然后把结果落库，用于后续报告和推送。

#### AI 筛选的本质

这套机制本质上是：

- 先让 AI 把“用户兴趣”结构化
- 再让 AI 把“新闻标题”映射到结构化兴趣标签

它比纯关键词匹配更灵活，但成本也更高。

### 3.2 AI 热点总结分析

核心代码在 [trendradar/ai/analyzer.py](/Users/gaorx/Works/my/TrendRadar/trendradar/ai/analyzer.py:43)。

它不是逐条摘要，而是“把筛选后的热点打包成一个 prompt，再让大模型产出结构化总结”。

当前输出结构包含 5 个核心板块：

- `core_trends`：核心热点与舆情态势
- `sentiment_controversy`：舆论风向与争议
- `signals`：异动与弱信号
- `rss_insights`：RSS 深度洞察
- `outlook_strategy`：研判与策略建议

此外还支持：

- `standalone_summaries`：对独立展示区的补充概括

### 3.3 AI 总结的输入组织方式

在生成总结前，系统会先把待分析新闻压缩成文本块。

热榜部分会带上：

- 来源
- 标题
- 排名范围
- 时间范围
- 出现次数

RSS 部分会带上：

- 来源
- 标题
- 发布时间

然后将这些内容代入提示词模板，构成最终 user prompt。

提示词变量包括：

- `report_mode`
- `report_type`
- `current_time`
- `news_count`
- `rss_count`
- `platforms`
- `keywords`
- `news_content`
- `rss_content`
- `standalone_content`
- `language`

### 3.4 模型接入方式

模型调用统一走 [trendradar/ai/client.py](/Users/gaorx/Works/my/TrendRadar/trendradar/ai/client.py:11)。

技术特点：

- 基于 LiteLLM
- 支持统一接入多个模型提供商
- 支持 API Key / API Base / Timeout / Max Tokens / Retry / Fallback

这意味着项目并不绑定单一模型，可切换到：

- OpenAI
- Gemini
- Anthropic
- DeepSeek
- 其他 LiteLLM 支持的模型

### 3.5 AI 方法结论

当前 AI 方案是“LLM 归类 + LLM 总结”。

它没有使用以下更复杂的热点融合技术：

- embedding 相似度去重
- 向量检索
- 聚类算法做事件归并
- RAG 召回历史事件
- 多轮 agent 协同判断同一事件

所以它现在更强的是：

- 个性化筛选
- 可读性总结
- 面向推送的内容生成

而不是严格意义上的：

- 跨平台事件识别
- 语义级去重合并
- 事件演化追踪


## 四、整体架构

### 4.1 核心模块

仓库核心目录可以概括为：

- `trendradar/crawler`：数据抓取
- `trendradar/ai`：AI 分析、AI 筛选、AI 翻译
- `trendradar/core`：配置加载、调度、规则统计
- `trendradar/storage`：本地与远程存储
- `trendradar/report`：报告生成
- `trendradar/notification`：通知分发
- `mcp_server`：MCP 服务接口

### 4.2 主流程

主程序入口在 [trendradar/__main__.py](/Users/gaorx/Works/my/TrendRadar/trendradar/__main__.py:1041)。

主流程可以概括为：

1. 加载配置
2. 创建 `AppContext`
3. 初始化存储管理器
4. 根据调度系统决定当前时段行为
5. 执行热榜抓取
6. 执行 RSS 抓取
7. 将数据写入存储
8. 根据 `filter.method` 选择关键词过滤或 AI 筛选
9. 生成统计结果
10. 执行 AI 总结
11. 生成 HTML 报告
12. 推送到通知渠道

### 4.3 调度系统

调度系统在 [trendradar/core/scheduler.py](/Users/gaorx/Works/my/TrendRadar/trendradar/core/scheduler.py:35)。

它不是简单的固定 cron 逻辑，而是时间线模型：

- `periods`
- `day_plans`
- `week_map`
- `preset`

每个时间段可单独控制：

- 是否采集
- 是否做 AI 分析
- 是否推送
- 使用什么报告模式
- 使用什么筛选方式
- 使用哪个频率词文件
- 使用哪个兴趣文件

这套设计对“早晚不同策略”“工作日/周末不同策略”很友好。

### 4.4 报告与通知层

报告生成核心在 [trendradar/report/generator.py](/Users/gaorx/Works/my/TrendRadar/trendradar/report/generator.py:142)。

它会：

- 生成时间戳快照 HTML
- 复制到 `output/html/latest/{mode}.html`
- 同步到 `output/index.html`
- 同步到仓库根目录 `index.html`

通知分发核心在 [trendradar/notification/dispatcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/notification/dispatcher.py:217)。

通知层负责：

- 根据渠道格式渲染内容
- 多账号分发
- 按字节大小分批
- 可选 AI 翻译

### 4.5 架构结论

从系统架构角度，TrendRadar 是一个典型的：

- 单进程
- 轻量任务流
- 本地状态持久化
- 面向报告和推送的热点聚合系统

不是典型的：

- 分布式爬虫架构
- 消息队列驱动架构
- 流式实时处理架构
- 向量数据库驱动的情报分析系统


## 五、数据库使用情况

### 5.1 主数据库类型

项目当前主数据库是 SQLite。

本地存储后端在 [trendradar/storage/local.py](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/local.py:18)。

存储管理器在 [trendradar/storage/manager.py](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/manager.py:19)。

### 5.2 数据组织方式

数据库按日期分库，并且热榜和 RSS 分开存。

路径结构为：

- `output/news/YYYY-MM-DD.db`
- `output/rss/YYYY-MM-DD.db`

这样做的优点：

- 单日数据天然隔离
- 数据文件容易备份
- 调试和导出很方便
- 不需要复杂分表

代价是：

- 跨天查询不如统一大库方便
- 需要在应用层做多日聚合

### 5.3 热榜数据库表

热榜库 schema 在 [trendradar/storage/schema.sql](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/schema.sql:1)。

主要表包括：

- `platforms`
  - 平台基础信息
- `news_items`
  - 热榜新闻主表
- `title_changes`
  - 标题变更历史
- `rank_history`
  - 排名变化历史
- `crawl_records`
  - 每次抓取记录
- `crawl_source_status`
  - 每次抓取的平台成功/失败状态
- `period_executions`
  - 调度系统的 once 执行记录

其中最关键的是 `news_items`：

- 用 `url + platform_id` 做唯一去重
- 记录首次抓取时间和最后抓取时间
- 记录抓取次数

这使得系统不仅能看“现在榜单上有什么”，还可以看：

- 某条新闻出现过几次
- 首次出现和最后出现时间
- 标题是否变化
- 排名如何变化

### 5.4 RSS 数据库表

RSS schema 在 [trendradar/storage/rss_schema.sql](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/rss_schema.sql:1)。

主要表包括：

- `rss_feeds`
  - RSS 源元信息
- `rss_items`
  - RSS 条目主表
- `rss_crawl_records`
  - 每次 RSS 抓取记录
- `rss_crawl_status`
  - 每次抓取的源状态
- `rss_push_records`
  - 历史兼容的推送/分析记录

RSS 去重策略值得注意：

- 优先使用 `guid + feed_id`
- 如果 guid 为空，则退回 `url + feed_id`

这比仅靠 URL 去重更稳，因为一些 RSS 源会改 URL 参数，但 guid 不变。

### 5.5 AI 筛选相关表

AI 筛选 schema 在 [trendradar/storage/ai_filter_schema.sql](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/ai_filter_schema.sql:1)。

主要表包括：

- `ai_filter_tags`
  - AI 提取出的兴趣标签
- `ai_filter_results`
  - 新闻与标签的分类结果
- `ai_filter_analyzed_news`
  - 已分析新闻记录

这些表承担的功能包括：

- 标签版本化管理
- 提示词 hash 管理
- 避免重复分类，节省 token
- 兴趣变化后的增量更新或全量重分类

### 5.6 数据库在业务中的作用总结

SQLite 在这个项目里不只是“存一下结果”，而是承担了完整的状态中心角色：

- 去重
- 历史累积
- 排名轨迹记录
- 增量检测
- 调度 once 状态
- AI 分类状态
- 推送决策基础

这也是为什么当前项目即使没有 Redis，也能完整运行。


## 六、远程存储使用情况

### 6.1 远程存储不是远程数据库

项目支持远程存储，但不是 PostgreSQL / MySQL 这类远程关系库。

远程后端在 [trendradar/storage/remote.py](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/remote.py:28)。

它的设计是：

1. 远程存储中保存 SQLite 文件
2. 运行时先下载到本地临时目录
3. 在本地 SQLite 上做 merge / update
4. 再把文件上传回对象存储

支持的远程对象存储类型：

- AWS S3
- Cloudflare R2
- 阿里云 OSS
- 腾讯云 COS
- MinIO
- 其他 S3 兼容服务

### 6.2 使用场景

这种设计很适合：

- GitHub Actions
- 无状态容器
- 轻量云部署

优点：

- 不需要单独部署数据库
- 成本低
- 迁移简单

限制：

- 并发写场景弱
- 不是强实时共享数据库
- 不适合高频多实例并发运行


## 七、Redis 使用情况

### 7.1 代码现状

当前代码中没有 Redis 实现。

经过代码检索，项目中不存在：

- Redis 客户端依赖
- Redis 连接初始化
- Redis 缓存逻辑
- Redis 队列逻辑
- Redis 分布式锁逻辑

也就是说，当前项目“完全不依赖 Redis”。

### 7.2 当前由 SQLite 承担的 Redis 常见职责

在很多系统里，Redis 常承担以下职责：

- 去重缓存
- 临时状态缓存
- 队列
- 计数器
- 分布式锁

但在 TrendRadar 里，这些职责大多由 SQLite 或单进程逻辑承担：

- 抓取去重：SQLite
- 已分析记录：SQLite
- 调度 once 记录：SQLite
- 历史状态：SQLite
- 任务顺序：单进程执行流

### 7.3 如果未来要引入 Redis，适合放在哪

如果未来系统要做更大规模演进，Redis 可以考虑加在以下场景：

- 热点去重短期缓存
- RSS / API 请求结果短期缓存
- AI 分类结果短期缓存
- 任务队列
- 分布式锁
- 限流计数器

但就当前项目规模来看，Redis 不是必须组件。


## 八、当前实现的优势与限制

### 8.1 优势

- 架构轻量，部署简单
- 数据链路完整，从抓取到推送闭环清晰
- SQLite 持久化设计实用
- AI 接入灵活，模型切换成本低
- 调度系统比较成熟
- RSS 与热榜双数据源组合对个人信息流很实用

### 8.2 限制

- 热榜抓取依赖第三方聚合 API
- 不是通用网页采集器
- 缺少正文抓取和内容抽取
- 事件级语义去重能力弱
- 未使用异步并发 / 任务队列
- 不适合多实例高并发写入


## 九、整体结论

TrendRadar 当前最准确的描述是：

一个面向个人或轻量团队使用的“热点信息聚合、筛选、总结与推送工具”。

它的核心能力不是传统“爬虫框架”，而是：

- 热点源接入
- RSS 聚合
- 关键词与 AI 筛选
- LLM 总结分析
- 报告生成
- 多渠道推送

从技术选型看，它走的是“轻量工程闭环”路线，而不是“重型分布式情报平台”路线。

如果后续希望把它升级成更强的“全网热点情报系统”，优先级最高的演进方向通常是：

1. 新增网页正文抽取能力
2. 增加事件级语义去重与跨源合并
3. 引入任务队列与异步并发处理
4. 视部署规模决定是否引入 Redis
5. 在需要多人协同或复杂查询时再考虑升级到 PostgreSQL


## 十、关键代码参考

以下文件是本次调研中最关键的代码入口：

- 热榜抓取：[trendradar/crawler/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/fetcher.py:20)
- RSS 抓取：[trendradar/crawler/rss/fetcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/fetcher.py:31)
- RSS 解析：[trendradar/crawler/rss/parser.py](/Users/gaorx/Works/my/TrendRadar/trendradar/crawler/rss/parser.py:35)
- AI 总结：[trendradar/ai/analyzer.py](/Users/gaorx/Works/my/TrendRadar/trendradar/ai/analyzer.py:43)
- AI 筛选：[trendradar/ai/filter.py](/Users/gaorx/Works/my/TrendRadar/trendradar/ai/filter.py:36)
- 主流程入口：[trendradar/__main__.py](/Users/gaorx/Works/my/TrendRadar/trendradar/__main__.py:1041)
- 调度系统：[trendradar/core/scheduler.py](/Users/gaorx/Works/my/TrendRadar/trendradar/core/scheduler.py:35)
- 应用上下文：[trendradar/context.py](/Users/gaorx/Works/my/TrendRadar/trendradar/context.py:519)
- 报告生成：[trendradar/report/generator.py](/Users/gaorx/Works/my/TrendRadar/trendradar/report/generator.py:142)
- 通知分发：[trendradar/notification/dispatcher.py](/Users/gaorx/Works/my/TrendRadar/trendradar/notification/dispatcher.py:217)
- 存储管理器：[trendradar/storage/manager.py](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/manager.py:19)
- 热榜表结构：[trendradar/storage/schema.sql](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/schema.sql:1)
- RSS 表结构：[trendradar/storage/rss_schema.sql](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/rss_schema.sql:1)
- AI 筛选表结构：[trendradar/storage/ai_filter_schema.sql](/Users/gaorx/Works/my/TrendRadar/trendradar/storage/ai_filter_schema.sql:1)

