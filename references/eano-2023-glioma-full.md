# EANO 弥漫性胶质瘤完整指南 — 精要

> 来源：① EANO Guideline: Diagnosis and Treatment of Diffuse Gliomas of Adulthood (Weller M, van den Bent M, et al.)
> *Nature Reviews Clinical Oncology* 2021;18(3):170-186 (PMID: 33293629, Free PMC)
> ② EANO Guideline: Rational Molecular Testing of Gliomas for Targeted Therapy Selection (Capper D, et al.)
> *Neuro-Oncology* 2023;25(5):813-826 (PMID: 36632791)
> ③ 配套：van den Bent MJ, et al. Primary Brain Tumours in Adults. *Lancet* 2023;402:1564-1579
> 精炼：小柯同学 | 审核：徐老师

---

## 一、文献概览

| 属性 | 内容 |
|------|------|
| 文献类型 | 临床实践指南 |
| 制定机构 | European Association of Neuro-Oncology (EANO) |
| 适用范围 | 成人弥漫性胶质瘤（WHO 2-4 级）的诊断、治疗与随访 |
| 证据分级 | EANO Class I-IV（Class I = 最高） |
| 核心更新 | 2021 治疗指南 + 2023 分子靶向检测指南 + 2023 Lancet 综述 |

> ⚠️ **命名澄清**：TASK-HANDOFF 中查询的 "EANO 2023" 实际对应 2021 年 *Nat Rev Clin Oncol* 治疗指南（该指南尚无 2023 全面更新），但 2023 年有分子检测指南和 Lancet 综述作为补充。

---

## 二、WHO 分型与诊断路径

### 2.1 整合诊断流程

```
成人弥漫性胶质瘤疑似
  │
  ├── 组织获取（手术切除或立体定向活检）
  │
  ├── 组织学评估 + 分子检测
  │   ├── IDH1 R132H IHC（第一步）
  │   │   ├── 阳性 → IDH 突变
  │   │   └── 阴性（< 55 岁必测序）→ IDH1/2 测序
  │   ├── 1p/19q FISH（IDH 突变者）
  │   ├── ATRX 核表达 IHC
  │   ├── p53 IHC
  │   ├── TERT 启动子测序
  │   ├── EGFR 扩增（FISH/NGS）
  │   ├── CDKN2A/B 纯合缺失（FISH/NGS）
  │   └── MGMT 启动子甲基化检测（所有 IDHwt GBM）
  │
  └── 整合诊断（WHO 2021 CNS5 分层报告）
```

### 2.2 分子分类决策树

```
IDH1/2 突变？
  ├── 是 → 1p/19q？
  │   ├── 联合缺失 → 少突胶质细胞瘤 (WHO 2-3 级)
  │   └── 非联合缺失 → ATRX + p53
  │       ├── CDKN2A/B 纯合缺失 → 星形细胞瘤, IDH 突变型, WHO 4 级
  │       └── 无 → 星形细胞瘤, IDH 突变型, WHO 2-3 级
  └── 否 → TERT 启动子 + EGFR + 染色体 +7/-10
      ├── 1 项以上阳性 → 胶质母细胞瘤, IDH 野生型, WHO 4 级
      └── 均阴性 → 需重新审视诊断（考虑其他肿瘤类型）
```

---

## 三、手术治疗原则

| 维度 | EANO 推荐 | 证据级别 |
|------|---------|:---:|
| 金标准 | 最大安全切除（Safe Maximal Resection） | Class II |
| **超最大切除** | 对于 IDHwt GBM 推荐**超最大切除**（Supramaximal Resection） | Class III |
| 术中辅助 | 5-ALA 荧光引导（提高 GTR 率） | Class II |
| 唤醒手术 | 功能区病变（语言/运动） | Class III |
| 活检指征 | 深部/弥散/功能区无法切除 | Class III |
| 活检前 | **避免糖皮质激素**（可能影响病理判读，尤其是 PCNSL 鉴别时） | Class IV |

---

## 四、放射治疗推荐

| 临床场景 | 推荐方案 | 证据级别 |
|---------|---------|:---:|
| GBM, KPS ≥ 70 | **60 Gy/30 次** + 同步 TMZ | Class I |
| 老年 GBM, KPS ≥ 60 | 大分割 **40 Gy/15 次** ± TMZ | Class II |
| 老年 GBM, KPS < 60 | 短程 **34 Gy/10 次** 或 TMZ 单药 | Class II |
| IDHmt 星形细胞瘤 (2 级) | 45-54 Gy（按风险分层） | Class II |
| IDHmt 星形细胞瘤 (3-4 级) | 60 Gy/30 次 | Class II |
| 少突胶质细胞瘤 (2-3 级) | 50.4-54 Gy（低风险可延迟放疗） | Class II |

---

## 五、全身治疗推荐

### 5.1 一线化疗

| 场景 | 方案 | 证据 |
|------|------|:---:|
| GBM（新诊断） | RT + 同步+辅助 TMZ（Stupp 方案） | Class I |
| GBM（老年/低 PS, MGMT 甲基化） | TMZ 单药（免放疗） | Class II |
| IDHmt 少突胶质细胞瘤 (1p/19q+) | RT → PCV（甲基苄肼+CCNU+长春新碱） | Class I |
| IDHmt 星形细胞瘤 | RT → 辅助 TMZ | Class II |

### 5.2 靶向治疗（2023 EANO 分子检测指南）

| 靶点 | 药物 | 证据级别 | 适用场景 |
|------|------|:---:|------|
| **IDH1/2** | Vorasidenib | **ESCAT I-A** | 术后残余 IDHmt WHO 2 级 |
| **BRAF V600E** | Dabrafenib + Trametinib | **SoC (Standard of Care)** | 复发胶质瘤 |
| **NTRK 融合** | Larotrectinib / Entrectinib | 有限 CNS 证据 | 临床试验/注册 |
| **FGFR 变异** | Erdafitinib | 有限证据（篮子试验） | 临床试验优先 |
| **高 TMB** | 免疫检查点抑制剂 | CNS 证据极有限 | 临床试验 |

> ⚠️ EANO 2023 分子检测指南强调：EGFR、ALK、CDK4/6、MDM2/4、TSC1/2 等靶点在 CNS 肿瘤中**缺乏获益证据**。

---

## 六、随访方案

| 肿瘤类型 | MRI 频率 |
|---------|---------|
| GBM | 放疗后 2-6 周基线 → 每 2-4 月 × 2 年 → 每 6 月 |
| WHO 3 级胶质瘤 | 放疗后 → 每 3-6 月 × 2 年 → 每 6-12 月 |
| WHO 2 级胶质瘤 | 每 6-12 月（持续） |

---

## 七、与已有 Skill 的关联

| 关联点 | 说明 |
|--------|------|
| Skill 六步推理中的位置 | Step 1-6 全程（诊断→分类→手术→放疗→化疗→随访） |
| 关联的已有文件 | glioma-guidelines.md（三指南对比）, who-2021-molecular-diagnosis.md |
| 新增临床价值 | 补充 glioma-guidelines.md 中缺失的完整治疗精炼，含剂量/证据级别 |

---

## 八、关键临床要点

- ✅ Stupp 方案（60 Gy RT + 同步+辅助 TMZ）— GBM Class I 标准
- ✅ Vorasidenib ESCAT I-A — IDHmt WHO 2 级的靶向新标准
- ✅ 5-ALA 荧光引导提高 GTR
- ✅ IDHwt GBM 推荐超最大切除（Supramaximal Resection）
- ✅ MGMT 甲基化是 TMZ 的最重要预测标志
- ⚠️ 分子驱动的靶向治疗应限于有 CNS 证据的靶点（BRAF、IDH、NTRK）
- ⚠️ EGFR、ALK 等靶点在胶质瘤中缺乏 CNS 靶向获益证据
- 💡 活检前避免激素 → 保护病理判读可靠性（PCNSL 鉴别时尤其关键）

---

*精炼自 Weller M, van den Bent M, et al. Nat Rev Clin Oncol 2021;18:170-186 + Capper D, et al. Neuro-Oncol 2023;25:813-826。
交叉引用: glioma-guidelines.md, who-2021-molecular-diagnosis.md, nccn-2025-glioma-treatment.md*
