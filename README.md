# 开发者薅羊毛仪表盘

聚合 GitHub 高星清单与实测文档的免费资源仪表盘：免费 VPS / 云主机、免费 AI / LLM API、免费公共 API、停服 / 缩水避坑，2026.12 实测校准。

在线访问：https://zhuoyue2019.github.io/dev-freebies-dashboard/（需在仓库 Settings → Pages 开启后生效）

## 内容

- `index.html` — 单文件仪表盘（无外部依赖，数据内嵌于 `RESOURCES`）
- `data/freebies-dashboard-backup.json` — 资源数据的原始备份

30 项资源：VPS 9 项、LLM API 9 项、公共 API 5 项、停服避坑 3 项、GitHub 开源源 4 项。

## 功能

- 分类 / 搜索 / 筛选（免信用卡、永久免费、无休眠、仅看收藏、仅看已上车）
- 排序（默认 / 免卡优先 / 名称 A-Z）
- 收藏与「已上车」标记（localStorage 持久化）
- 复制 JSON、导出备份、添加自定义资源

## 更新数据

在仪表盘页面点「导出备份」，用导出的 JSON 替换 `data/freebies-dashboard-backup.json`，并同步更新 `index.html` 内的 `RESOURCES` 数组。

## 数据来源

GitHub：[ripienaar/free-for-dev](https://github.com/ripienaar/free-for-dev) · [raullenchai/free-llm-api-resources](https://github.com/raullenchai/free-llm-api-resources) · [public-apis/public-apis](https://github.com/public-apis/public-apis)，以及 2026 年实测文档。

> 免费额度可能随时调整，请务必在云厂商控制台设置费用告警。
