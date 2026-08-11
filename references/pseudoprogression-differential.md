# 假性进展与放射坏死鉴别 — 精要

> 编制：小柯同学 | 审核：徐老师
> 来源：综合 2023-2024 年发表的多篇系统综述、原始研究和 Meta 分析
> 核心文献：① Dagher et al. Umbrella review & NMA (*J Neurooncol*, Jan 2024, PMID: 38212574)
> ② Lee et al. MR Perfusion for Gliomas (*Magn Reson Imaging Clin N Am*, Feb 2024, PMID: 38007284)
> ③ Alizadeh et al. Radiomics Review (*Cancers*, Sep 2023, PMID: 37760399)
> ④ Chen et al. iPsP vs ChR-PsP (*J Neurooncol*, Dec 2024)

---

## 一、文献概览

| 属性 | 内容 |
|------|------|
| 文献类型 | 系统综述 + Meta 分析 + 原始研究（综合精炼） |
| 适用范围 | 胶质瘤治疗后假性进展/放射坏死 vs 真性肿瘤进展的影像学鉴别 |
| 核心目的 | 提供基于多模态影像的鉴别诊断框架，指导临床决策 |

---

## 二、核心概念定义

| 术语 | 英文 | 定义 |
|------|------|------|
| **假性进展** | Pseudoprogression (PsP) | 治疗后 MRI 增强病灶增多/增大，自发消退或稳定，非真性肿瘤进展 |
| **放射坏死** | Radiation Necrosis (RN) | 放疗后（通常 6-24 月）的不可逆脑组织坏死，伴炎症反应 |
| **真性进展** | True Progression (TP) | 肿瘤细胞继续增殖导致的影像和临床进展 |

> ⚠️ 关键区别：PsP 通常发生在放疗后 **3-6 月**（12 周窗口期），RN 发生在 **6-24 月**。
> 两者均可表现为增强病灶 + 水肿，与真性进展难以区分。

---

## 三、多模态影像鉴别矩阵

### 3.1 核心技术诊断性能对比（基于 Umbrella Review NMA, 2024）

| 技术 | 敏感性 | 特异性 | 证据强度 | 可及性 |
|------|:---:|:---:|:---:|:---:|
| **¹⁸F-FET PET** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 🥇 最高（NMA 排名第一） | 低（需回旋加速器） |
| **¹⁸F-DOPA PET** | ⭐⭐⭐⭐ | ⭐⭐⭐ | 🥇 最高 | 低 |
| **MRS (Cho/NAA)** | ⭐⭐⭐⭐ | ⭐⭐⭐ | 🥇 高 | 中 |
| **DSC-MRI (rCBV)** | ⭐⭐⭐ | ⭐⭐⭐ | 🥇 最强临床证据 | 高 |
| **APT/CEST MRI** | ⭐⭐⭐ | ⭐⭐⭐ | 🥈 新兴（NMA 排名高于 DSC） | 低（研究阶段） |
| **DCE-MRI (Ktrans)** | ⭐⭐⭐ | ⭐⭐ | 🥈 中等 | 中 |
| **ASL (CBF)** | ⭐⭐⭐ | ⭐⭐ | 🥈 中等 | 高 |
| **Radiomics** | ⭐⭐⭐ | ⭐⭐ | 🥈 中等（验证不足） | 低（研究阶段） |

### 3.2 多参数 MRI 鉴别要点

| 参数 | 假性进展/放射坏死 | 真性进展 | 机制 |
|------|:---:|:---:|------|
| **rCBV (DSC)** | ↓ 低 | ↑ 高 | 进展 → 血管增生 → 高灌注 |
| **ADC** | ↑ 高（水肿/坏死） | ↓ 低（高细胞密度） | 细胞密度差异 |
| **Cho/NAA (MRS)** | Cho 轻度↑ 或正常 | Cho 显著↑ + NAA↓ | 肿瘤细胞膜更新增加 |
| **Lipid 峰 (MRS)** | ↑（坏死） | 正常或轻度↑ | 细胞坏死 → Lip 释放 |
| **Ktrans (DCE)** | ↓（血管不成熟） | ↑（血管通透性高） | BBB 破坏程度 |

---

## 四、免疫治疗时代的新挑战

### 4.1 免疫相关假性进展（iPsP）vs 放化疗假性进展

**2024 年 Chen et al. 首次对比研究**（*J Neurooncol* Dec 2024）：

| 特征 | iPsP（免疫治疗） | ChR-PsP & RN（放化疗） |
|------|:---:|:---:|
| rCBV mean | **0.94**（较高） | 0.67（较低） |
| rCBV max | **1.39** | 1.11 |
| 最佳 cutoff | rCBVmean 0.69（AUC 0.71, Se 72%, Sp 56%） | — |

> ⚠️ 关键提示：免疫治疗诱发的 PsP **灌注高于** 传统放化疗 PsP，单纯依靠 rCBV 可能误判。

---

## 五、临床鉴别诊断路径

```
治疗后 MRI 出现增强病灶增多/增大
  │
  ├── 放疗后 ≤ 12 周？
  │   ├── 是 → 复查短间隔 MRI（4-8 周）或 PET
  │   │   ├── 病灶稳定/缩小 → PsP（继续观察）
  │   │   └── 继续增大 + 灌注↑ → 可能真性进展
  │   └── 否 → 进入标准鉴别流程
  │
  ├── DSC-MRI（rCBV）
  │   ├── rCBV > 1.8 → 倾向进展
  │   └── rCBV < 1.0 → 倾向假性进展/放射坏死
  │
  ├── 如不确定 → 补充：
  │   ├── MRS（Cho/NAA > 2.0 → 倾向进展）
  │   ├── 氨基酸 PET（FET/DOPA）如有条件
  │   └── 短间隔复查（6-8 周）
  │
  └── 仍不确定 + 临床恶化 → 立体定向活检
```

---

## 六、与已有 Skill 的关联

| 关联点 | 说明 |
|--------|------|
| Skill 六步推理中的位置 | Step 6: 治疗后评估 — 假性进展 vs 真性进展鉴别 |
| 关联的已有文件 | rano-2.0-response-assessment.md, glioma-guidelines.md |
| 新增临床价值 | 填补 Skill 中治疗后鉴别诊断的薄弱环节，提供多模态评估框架 |

---

## 七、关键临床要点

- ✅ 放疗后 12 周窗口 → 必须复查确认（RANO 2.0）
- ✅ DSC-MRI rCBV 是临床最可及的鉴别工具（cutoff ≈ 1.0-1.8）
- ✅ MGMT 启动子甲基化者 PsP 发生率更高（与 TMZ 敏感相关）
- ✅ 多参数评估优于单一指标（灌注 + 弥散 + 波谱 ± PET）
- ⚠️ 免疫治疗 PsP 的 rCBV 高于放化疗 PsP → 传统 cutoff 可能不适用
- ⚠️ Radiomics 和 AI 算法有前景但仍需前瞻性验证
- 💡 不确定时：短间隔复查（6-8 周）+ 密切临床随访
- ❌ 不要仅凭单一 rCBV 值决定治疗方案
- 💡 活检仍然是金标准；但对 PsP/RN 病灶活检也常有非结论性结果

---

*综合精炼自：Dagher et al. JNO 2024 (NMA); Lee et al. MRI Clin N Am 2024 (Review); Librizzi et al. Crit Rev Oncol Hematol 2024 (Systematic Review); Chen et al. JNO 2024 (iPsP original); Alizadeh et al. Cancers 2023 (Radiomics Review)。交叉引用: rano-2.0-response-assessment.md*
