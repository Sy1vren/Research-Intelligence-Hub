---
title: "OpenAlex API Reference"
resource_id: "09-001"
source_url: "https://help.openalex.org/api/"
publisher_or_author: "OurResearch / OpenAlex"
version: "在线 API 文档；版本号未标注"
published_date: "未标注；在线文档持续更新"
verified_date: "2026-12-08"
license_or_access: "OpenAlex 数据字段声明为 CC0；基础 API 免费访问；更高额度及付费政策以官方说明为准"
primary_module: "09-文献与数据"
resource_type: "学术元数据平台/API"
status: "REVIEWED"
---

# OpenAlex API Reference

## 1. 资源简介
OpenAlex 提供学术作品、作者、来源、机构、主题等实体的开放学术元数据及 REST API。

## 2. 解决的问题
适合批量发现研究主题相关论文、按年份/开放获取状态/作者或机构筛选记录，以及构建可重复的文献元数据检索流程。

## 3. 核心价值
- 提供 works、authors、sources、institutions 等实体接口。
- 支持 search、filter、sort、group、分页和字段选择。
- 可通过 DOI、ORCID、ROR 等标识符定位实体。
- 官方声明 OpenAlex API 数据为 CC0；这不代表链接到的论文全文也属于 CC0。

## 4. 使用方法
1. 将研究问题拆成主题词、同义词和限定条件。
2. 先查找作者/机构 ID，避免仅按名称匹配。
3. 通过 /works 搜索，再用 filter 限定年份、文献类型或开放获取状态。
4. 保存查询日期、完整请求参数、结果数量和记录标识符。
5. 对重要记录回到出版方或 DOI 页面核对书目信息和全文版本。

示例：`https://api.openalex.org/works?search=bridge%20cable%20wind%20vibration&per_page=10`

## 5. 适用边界与局限
- 聚合型元数据覆盖范围并非所有学科、语言和年份都均匀。
- 标题、摘要和机构字段来自外部来源，须按不可信输入处理。
- 检索结果不等于论文质量评价；引用数、主题标签和开放获取标记需结合原始来源判断。
- API 配额、身份验证和付费政策可能变化。

## 6. 核验记录
已打开官方 API Reference，核对实体接口、基本访问方式、分页上限及数据许可说明。未进行本地程序调用测试，因此状态为 REVIEWED。

## 7. 关联资源
- Crossref REST API：DOI 元数据交叉核对。
- 05 学术论文：论文引用和投稿规范。

## 8. 更新历史
| 日期 | 变更 | 核验人/执行方 |
|---|---|---|
| 2026-12-08 | 初次收录；依据官方在线文档整理 | GPT 协助整理，待团队复核 |
