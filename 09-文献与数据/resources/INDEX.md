# 09 文献与数据｜资源与工具索引

本模块优先建设可复现的文献元数据检索与科研数据来源管理能力。资源卡记录平台能力和使用边界，不代替出版方、数据发布者或仓储机构的原始记录。

## 权威资源

| 资源 | 主要用途 | 状态 | 资源卡 |
|---|---|---|---|
| OpenAlex API Reference | 学术作品、作者、机构和来源的开放元数据检索 | REVIEWED | [资源卡](openalex-api-reference.md) |
| Crossref REST API | DOI 书目元数据检索与参考文献核对 | REVIEWED | [资源卡](crossref-rest-api.md) |
| Zenodo Developer Documentation | 研究成果、数据集和软件记录检索与存档 | REVIEWED | [资源卡](zenodo-developer-documentation.md) |

## 可直接使用的工作模板

| 模板 | 适用场景 | 文件 |
|---|---|---|
| 科研文献检索记录 | 主题检索、文献综述、可复现检索 | [模板](../templates/literature-search-log-template.md) |
| 数据集接收与来源追溯 | 数据集筛选、许可审查、数据质量和引用记录 | [模板](../templates/dataset-intake-and-provenance-template.md) |

## 推荐的最小工作流程

1. 用 OpenAlex 进行主题发现和初步筛选。
2. 对 DOI 及书目信息用 Crossref 和出版方页面交叉核对。
3. 获取全文时遵守出版方许可和机构订阅条件。
4. 对公开数据集/软件，引用 Zenodo 原记录及其版本、DOI 和许可信息。
5. 使用数据前完成数据集接收模板；未确认许可、隐私和伦理前不得共享。
6. 将检索式、日期、筛选规则和数据版本保存到项目记录中。

## 使用边界

- 三个平台覆盖范围不同，不存在单一平台完整覆盖的保证。
- 元数据不等于全文；DOI 不等于开放获取。
- 数据仓储中每条记录的许可证可能不同，必须逐条核验。
- API 可用性、配额和字段可能变化；调用前检查官方最新文档。
- 本模块模板由 RIH 自主整理，尚待真实项目试用和团队复核。
