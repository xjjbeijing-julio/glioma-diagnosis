# 研究生待处理文献清单 & 操作手册

> 编制：徐老师 · 小柯同学 | 日期：2026-06-25 | 全部完成：2026-06-30
> 用途：此文件交给研究生，按清单获取文献 → 按模板提炼 → 交付审核
> **状态：5/5 篇全部完成 + Phase 4 淋巴瘤 2 篇已完成 ✅**

---

## 一、待获取文献清单（5 篇，按优先级排列）

### 🔴 P0：RANO 2.0 疗效评估标准

| 项目 | 信息 |
|------|------|
| **完整标题** | RANO 2.0: Update to the Response Assessment in Neuro-Oncology Criteria for High- and Low-Grade Gliomas in Adults |
| **作者** | Wen PY, van den Bent M, Youssef G, Cloughesy TF, Ellingson BM, et al. |
| **期刊** | *Neuro-Oncology* 2023;25(11):1926-1943 |
| **DOI** | 10.1093/neuonc/noad163 |
| **获取方式** | academic.oup.com/neuro-oncology（机构订阅或 sci-hub） |
| **中文补充** | 如有中国学者解读 RANO 2.0 的中文综述一并获取 |
| **目标文件** | `rano-2.0-response-assessment.md` |

### 🔴 P0：NCCN CNS 肿瘤指南（胶质瘤部分）

| 项目 | 信息 |
|------|------|
| **完整标题** | NCCN Clinical Practice Guidelines in Oncology: Central Nervous System Cancers, Version 1.2025 |
| **发布机构** | National Comprehensive Cancer Network (NCCN) |
| **获取方式** | nccn.org → 免费注册 → 下载 CNS Cancers PDF（~200页，我们只需要胶质瘤部分 GLIO-1 至 GLIO-10） |
| **注意** | 只精炼胶质瘤治疗流程页（GLIO 标记的流程图和脚注），不处理全书 |
| **目标文件** | `nccn-2025-glioma-treatment.md` |

### 🟡 P1：假性进展与放射坏死鉴别

| 项目 | 信息 |
|------|------|
| **建议搜集** | ① EANO/RANO consensus on pseudoprogression in gliomas（如有更新版） ② 放射坏死与肿瘤进展的影像组学鉴别综述（近 3 年） ③ 中国专家关于胶质瘤假性进展的共识/综述 |
| **搜索策略** | PubMed: `"pseudoprogression"[ti] AND glioma AND (review OR consensus)` + 中国知网：`假性进展 AND 胶质瘤 AND (指南 OR 共识)` |
| **目标文件** | `pseudoprogression-differential.md` |

### 🟡 P1：脑转移瘤 SRS/SRT 立体定向放疗指南

| 项目 | 信息 |
|------|------|
| **建议搜集** | ① ASTRO 2022 SRS guideline for brain metastases ② 中国脑转移瘤放疗指南/共识 ③ RTOG 剂量分割方案（单发/寡转移/术后残腔） |
| **搜索策略** | PubMed: `"stereotactic radiosurgery"[ti] AND "brain metastases"[ti] AND guideline` |
| **目标文件** | `brain-metastasis-srs-guidelines.md` |

### 🟢 P2：EANO 2023 弥漫性胶质瘤完整指南

| 项目 | 信息 |
|------|------|
| **完整标题** | EANO guidelines on the diagnosis and treatment of diffuse gliomas of adulthood |
| **作者** | Weller M, van den Bent M, Preusser M, et al. |
| **期刊** | *Nature Reviews Clinical Oncology* 2021;18:170-186（2023更新版见 EANO 官网） |
| **获取方式** | eano.eu/guidelines 或 PubMed |
| **目标文件** | `eano-2023-glioma-full.md` |

---

## 二、精炼模板（每篇文献照此格式输出）

研究生拿到 PDF 后，按以下结构逐段提炼。**核心原则：表格优先于段落，决策相关的用粗体/标记，所有数据必须标注出处页码。**

```markdown
# [文献中文简称] — 精要

> 来源：[期刊全称] [年份];[卷]([期]):[页码]
> DOI: [如有]
> 作者/机构：[第一/通信作者，核心机构]
> 精炼：[研究生姓名] &ensp;|&ensp; 审核：[徐老师/小柯同学]
> 原文：[N]页，[N]篇参考文献

---

## 一、文献概览

| 属性 | 内容 |
|------|------|
| 文献类型 | [指南 / 共识 / 综述 / 原始研究] |
| 制定机构 | |
| 适用范围 | [疾病/人群/临床场景] |
| 证据分级体系 | [GRADE / NCCN Category / EANO Class / 无] |
| 核心目的 | 一句话 |

---

## 二、主要内容（按文献自身结构分节）

### 2.1 [主题]
[用表格整理关键数据]

### 2.2 [主题]
[决策树/流程用代码块：


### 2.N ...

---

## 三、与本 Skill 的关联

| 关联点 | 说明 |
|--------|------|
| Skill 六步推理中的位置 | [Step N: xxx] |
| 关联的已有文件 | [文件名] |
| 新增临床价值 | [一句话] |

---

## 四、关键临床要点

✅ [推荐/优势]
⚠️ [注意事项]
❌ [禁忌/不推荐]
💡 [临床技巧]

---

*精炼自 [完整标题]，[N]页。
交叉引用: [已有文件名1], [已有文件名2]*
```

---

## 三、格式规范清单（提交前自查）

研究生提交每个文件前必须确认：

- [ ] 文件命名：`英文小写-连字符.md`（如 `rano-2.0-response-assessment.md`）
- [ ] 存放位置：`C:\Users\lenovo\.claude\skills\glioma-diagnosis\references\`
- [ ] 正文中**中文术语旁标注英文**（如 "假性进展（pseudoprogression, PsP）"）
- [ ] 所有数字数据标注**证据等级和来源页数**
- [ ] 表格使用 markdown 管道符格式（不要截图、不要 Excel 粘贴）
- [ ] 代码块用于流程图/决策树（``` 包围，等宽字体呈现）
- [ ] 药物名称使用国际非专利名 + 括号内商品名（如 "vorasidenib（Voranigo®）"）
- [ ] 文件末尾有交叉引用行
- [ ] 使用 ✅⚠️❌💡 标记临床要点
- [ ] 文件控制在 15-30KB（太长 = 不够精炼，太短 = 信息丢失）

---

## 四、交付流程

```
研究生获取 PDF
    │
    ├── 1. 通读全文，标出关键表格和流程图
    ├── 2. 按模板逐节填充（先表格后段落）
    ├── 3. 自查格式规范清单
    ├── 4. 将 .md 文件放入 references/ 目录
    │
    ▼
徐老师/小柯同学审核
    │
    ├── 通过 → 更新 INDEX.md，完成
    └── 退回 → 标注修改点 → 研究生修订 → 重新提交
```

---

## 五、完成后更新 INDEX.md

每篇新文件入库后，在 `INDEX.md` 中追加：

1. **文件清单表**：新增一行，标注级别（🥇核心 / 🥈辅助鉴别）
2. **指南版本溯源表**：如有新指南版本，更新对应行

---

## 附录：已有文件速查（避免重复劳动）

研究生在处理前应快速浏览以下已有文件，确认不重复：

| 已有文件 | 已覆盖内容 |
|----------|----------|
| glioma-guidelines.md | 胶质瘤三指南**对比摘要**（非完整精炼） |
| caca-glioma-2024.md | CACA 2024 **完整精炼**（可作为模板参考） |
| brain-metastasis-guidelines.md | 脑转移瘤三指南**对比摘要** |
| eano-esmo-leptomeningeal-metastasis.md | 软脑膜转移**完整精炼** |
| eans-eano-extent-of-resection.md | 胶质瘤手术切除**完整精炼** |
| who-2021-molecular-diagnosis.md | 分子诊断指标**完整解读** |
| pcnsl-china-consensus-2024.md | PCNSL 2024 共识**完整精炼** |
| differential-diagnosis.md | 三病鉴别 17 维矩阵 |

> **重要**：NCCN 2025 胶质瘤治疗（P0#2）和 EANO 2023 胶质瘤（P2#5）在 `glioma-guidelines.md` 中**仅有对比摘要**，缺少完整的治疗算法精炼。这是本次的核心任务。
