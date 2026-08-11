# MDT 多智能体联合诊断 — 决策树工作流 v3.0

> 编制：徐老师 · 小柯同学 | v3.0 升级日期：2026-08-11
> 架构：Hub (DeepSeek v4) + Avatar 1 (Qwen-VL) + Avatar 2 (DeepSeek v4) + Avatar 3 (PubMed MCP) + Avatar 4 (DeepSeek v4)

---

## 一、总览流程图

```mermaid
flowchart TD
    START(["🏥 临床医生提交病例"])
    
    START --> P0["<b>阶段 0：病例接收与结构化</b><br/>提取：年龄/性别/病史/影像/实验室/用药"]
    
    P0 --> P1["<b>阶段 1：Hub 生成鉴别假设</b><br/>H1（高概率）/ H2（中概率）/ H3（低概率）<br/>每个假设标注支持点、不支持点、待确认项"]
    
    P1 --> P2["<b>阶段 2：并行专家会诊</b>（同时执行）"]
    
    P2 --> A1["🧠 <b>Avatar 1</b><br/>神经放射科<br/>Qwen-VL 多模态<br/>━━━━━━━━━━<br/>MRI 序列判读<br/>影像支持度评分<br/>（0-10 分）"]
    
    P2 --> A2["🧬 <b>Avatar 2</b><br/>分子病理科<br/>DeepSeek v4<br/>━━━━━━━━━━<br/>分子标志物分析<br/>通路推演<br/>分子匹配度评分<br/>（0-10 分）"]
    
    P2 --> A3["📚 <b>Avatar 3</b><br/>循证医学图书馆<br/>PubMed MCP<br/>━━━━━━━━━━<br/>文献检索<br/>病例报道匹配<br/>先验概率支持度评分<br/>（0-10 分）"]
    
    P2 --> A4["💊 <b>Avatar 4</b><br/>临床药学<br/>DeepSeek v4<br/>━━━━━━━━━━<br/>治疗方案推荐<br/>CNS 穿透性评估<br/>DDI 审查<br/>方案匹配度评分<br/>（0-10 分）"]
    
    A1 --> P3
    A2 --> P3
    A3 --> P3
    A4 --> P3
    
    P3["<b>阶段 3：Hub 加权裁决</b><br/>━━━━━━━━━━━━━━━━<br/>影像(30%) + 分子(30%) + 文献(20%) + 药学(20%)<br/>━━━━━━━━━━━━━━━━"]
    
    P3 --> DECIDE{"加权总分判定"}
    
    DECIDE -->|"≥ 8.0/10"| CONFIRM["✅ <b>诊断成立</b><br/>高度可信"]
    DECIDE -->|"6.0–7.9/10"| UNCERTAIN["🟡 <b>诊断可能</b><br/>需进一步确认"]
    DECIDE -->|"< 6.0/10"| EXCLUDE["❌ <b>排除此诊断</b>"]
    
    UNCERTAIN --> CHECK{"追问条件检查"}
    
    CHECK -->|"专家分歧 ≥ 4 分"| LOOP
    CHECK -->|"关键信息缺失"| LOOP
    CHECK -->|"轮次 < 3"| LOOP
    CHECK -->|"轮次 ≥ 3 或已收敛"| FINAL
    
    LOOP["🔄 <b>阶段 4：追问循环</b><br/>━━━━━━━━━━━━━━━━<br/>指定追问对象（Avatar X）<br/>提出具体追问问题<br/>━━━━━━━━━━━━━━━━"]
    
    LOOP --> A1
    LOOP --> A2
    LOOP --> A3
    LOOP --> A4
    
    CONFIRM --> FINAL
    EXCLUDE --> FINAL
    
    FINAL["<b>阶段 5：MDT 诊断报告</b><br/>━━━━━━━━━━━━━━━━<br/>① 病例摘要<br/>② 各专家意见<br/>③ 加权裁决矩阵<br/>④ MDT 结论（可追溯）<br/>⑤ 诊断与治疗建议<br/>⑥ 专家分歧记录<br/>⑦ 自反思循环记录<br/>⑧ 证据追溯链"]
    
    FINAL --> END(["📋 输出最终报告"])
    
    style START fill:#4CAF50,stroke:#2E7D32,color:#fff
    style END fill:#4CAF50,stroke:#2E7D32,color:#fff
    style A1 fill:#2196F3,stroke:#1565C0,color:#fff
    style A2 fill:#FF9800,stroke:#E65100,color:#fff
    style A3 fill:#9C27B0,stroke:#6A1B9A,color:#fff
    style A4 fill:#F44336,stroke:#B71C1C,color:#fff
    style P3 fill:#607D8B,stroke:#37474F,color:#fff
    style CONFIRM fill:#4CAF50,stroke:#2E7D32,color:#fff
    style UNCERTAIN fill:#FFC107,stroke:#F57F17,color:#333
    style EXCLUDE fill:#F44336,stroke:#B71C1C,color:#fff
    style LOOP fill:#00BCD4,stroke:#006064,color:#fff
    style FINAL fill:#3F51B5,stroke:#1A237E,color:#fff
```

---

## 二、Hub 内部决策树（阶段 3 详细逻辑）

```mermaid
flowchart TD
    SCORE["收集齐 4 份 Avatar 报告"]
    
    SCORE --> CALC["计算每个假设的加权总分<br/>Score(Hn) = Img×0.3 + Mol×0.3 + Lit×0.2 + Phar×0.2"]
    
    CALC --> SORT["按加权总分降序排列<br/>H_ranked = sort(H1, H2, H3, key=score, descending)"]
    
    SORT --> CHECK1{"第一名 ≥ 8.0？"}
    
    CHECK1 -->|"是"| DIAG1["✅ 诊断明确<br/>输出：H_first 为最终诊断"]
    
    CHECK1 -->|"否"| CHECK2{"第一名−第二名 ≥ 2.0？"}
    
    CHECK2 -->|"是"| DIAG2["🟡 H_first 明显领先<br/>但未达确诊阈值 → 追问 H_first"]
    
    CHECK2 -->|"否"| CHECK3{"是否有专家分歧 ≥ 4 分？"}
    
    CHECK3 -->|"是"| ARB["⚖️ Hub 启动仲裁<br/>追问分歧双方"]
    
    CHECK3 -->|"否"| CHECK4{"当前轮次？"}
    
    CHECK4 -->|"< 3 轮"| LOOP2["追问得分最低的 Avatar<br/>（最可能改进空间）"]
    
    CHECK4 -->|"≥ 3 轮"| STOP["⛔ 达到上限<br/>如实报告，标注不确定性"]
    
    ARB --> LOOP2
    DIAG2 --> LOOP2
    
    LOOP2 --> SCORE
    
    DIAG1 --> REPORT["生成 MDT 报告"]
    STOP --> REPORT
    
    style DIAG1 fill:#4CAF50,stroke:#2E7D32,color:#fff
    style STOP fill:#FF9800,stroke:#E65100,color:#fff
    style REPORT fill:#3F51B5,stroke:#1A237E,color:#fff
```

---

## 三、权重分配逻辑

```
总分 = Σ(Avatar评分 × 权重)

┌─────────────────────────────────────────────────────┐
│  Avatar 1 (影像)    × 0.30    [0.00 – 3.00]         │
│  Avatar 2 (分子病理) × 0.30    [0.00 – 3.00]         │
│  Avatar 3 (文献)    × 0.20    [0.00 – 2.00]         │
│  Avatar 4 (药学)    × 0.20    [0.00 – 2.00]         │
│  ─────────────────────────────────                  │
│  满分 = 10.00                                        │
└─────────────────────────────────────────────────────┘

权重设计理由：
- 影像 + 分子病理各占 30%：这两项是 CNS 肿瘤诊断的"硬证据"
  （影像形态学 + 分子标志物是 WHO CNS5 分类的核心依据）
- 文献 + 药学各占 20%：这两项提供辅助支持
  （流行病学背景 + 治疗方案合理性）
```

---

## 四、追问收敛机制

```
┌──────────────────────────────────────────────────────┐
│              追问循环决策                             │
├──────────────────────────────────────────────────────┤
│                                                      │
│  进入条件（满足任一）：                               │
│  ├── 最高分处于 6.0–7.9 区间（未达确诊阈值）         │
│  ├── 两个专家对同一假设的评分差 ≥ 4 分               │
│  └── 关键信息缺失导致某项评分 = 0                     │
│                                                      │
│  追问策略：                                          │
│  ├── 优先追问评分最低的 Avatar（改进空间最大）       │
│  ├── 追问时必须给出具体的新问题（不是"再看一遍"）    │
│  └── 如果分歧明确 → Hub 直接仲裁（不等下一轮）       │
│                                                      │
│  退出条件（满足任一）：                               │
│  ├── 任一假设 ≥ 8.0（诊断明确，立即终止）            │
│  ├── 已完成 3 轮（达到上限）                         │
│  └── Hub 判定继续追问无效（新信息增量 < 阈值）        │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 五、与 v2.1 的关键改进对比

| 维度 | v2.1（旧） | v3.0（新） |
|------|-----------|-----------|
| 架构 | 2 个 AI 线性对话 | **5 个 AI 并行会诊** |
| 协调机制 | 无主持人 | **Hub Agent 做指挥和裁决** |
| 证据权重 | 主观判断 | **量化加权打分** |
| 冲突处理 | 无 | **仲裁 + 分歧记录** |
| 追问机制 | 随机发生 | **结构化追问（上限3轮+收敛判定）** |
| 可追溯性 | 低 | **每条结论标注来源Avatar和依据** |
| 诊断协议 | 通用矩阵 | **三病各一套诊断协议** |
| 扩展性 | 低 | **可新增Avatar（如放疗科、病理科）** |

---

## 六、特殊场景处理

### 6.1 合并多种病变可能
- 如果两个假设的加权分均 ≥ 7.0 且差距 < 2.0
- Hub 应考虑"双病变共存"可能性
- 如：GBM + 转移瘤（罕见但可能）、PCNSL + EBV 感染

### 6.2 免疫抑制患者
- 鉴别诊断应额外包含：弓形虫、EBV 相关 PCNSL、PTLD
- 参考 `references/pcnsl-guidelines.md` 和 `references/ebv-dlbcl-consensus-2025.md`

### 6.3 无影像资料
- Avatar 1 权重降为 0，分子+文献+药学权重调整为 35% + 35% + 30%
- 报告中标注：⚠️ 缺少影像学依据，诊断可信度受限

### 6.4 单一诊断 vs 鉴别诊断
- 如果病例已经有明确病理结果 → 跳过阶段1-3，直接进入 Avatar 4 治疗方案推荐
- Hub 仍应简述"可能的鉴别诊断已被病理排除"作为记录

---

*本文件为 glioma-diagnosis v3.0 MDT 工作流参考*
*编制日期：2026-08-11*
