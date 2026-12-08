---
title: "Crossref REST API"
resource_id: "09-002"
source_url: "https://www.crossref.org/documentation/retrieve-metadata/rest-api/"
publisher_or_author: "Crossref"
version: "REST API 在线文档；当前接口参数以官方 Swagger 为准"
published_date: "文档页面标注最后更新 2020-04-08；API 持续维护"
verified_date: "2026-12-08"
license_or_access: "公开 REST API，无需注册；大部分书目元数据可自由使用，但部分摘要可能受出版方或作者版权保护"
primary_module: "09-文献与数据"
resource_type: "DOI 注册元数据/API"
status: "REVIEWED"
---

# Crossref REST API

## 1. 资源简介
Crossref REST API 提供成员及可信来源提交的 DOI 注册书目元数据，可检索 works、期刊、成员、基金、许可和内容类型等记录。

## 2. 解决的问题
适合 DOI 元数据核验、参考文献补全、按题名/作者/期刊检索书目，以及检查出版记录中的许可和更新信息。

## 3. 核心价值
- 以 DOI 获取单条作品元数据。
- 支持 works 搜索、过滤、排序、分页和字段选择。
- 元数据由出版内容的成员提交，适合追溯注册记录。
- 官方指出大部分书目元数据不受版权限制，但某些摘要可能受版权保护。

## 4. 使用方法
1. 优先用 DOI 查询：`https://api.crossref.org/works/{doi}`。
2. DOI 放入 URL 前按要求进行 URL 编码。
3. 没有 DOI 时，组合题名、作者、期刊和年份进行书目查询。
4. 核对返回的 DOI、作者、标题、出版日期和刊物名称。
5. 将元数据与出版方页面、论文 PDF 首页或其他注册机构记录交叉验证。

## 5. 适用边界与局限
- Crossref 只覆盖其注册体系中的 DOI 记录，并非所有学术成果都注册在 Crossref。
- 元数据由成员提交，可能缺失、延迟或存在错误。
- Crossref DOI 不代表全文开放获取，也不代表全文可自由复制。
- 对其他注册机构的 DOI，应先核实 DOI 注册机构。

## 6. 核验记录
已打开 Crossref 官方 REST API 文档，核对 API 端点、无需注册的访问方式、元数据来源及摘要版权提醒。文档页标注最后更新日期为 2020-04-08；接口实际参数应以当前 Swagger 为准。未进行本地调用测试，因此状态为 REVIEWED。

## 7. 关联资源
- OpenAlex API Reference：主题发现和元数据补充。
- 05 学术论文：参考文献著录规则。

## 8. 更新历史
| 日期 | 变更 | 核验人/执行方 |
|---|---|---|
| 2026-12-08 | 初次收录；依据 Crossref 官方文档整理 | GPT 协助整理，待团队复核 |
