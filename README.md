# 多智能体 MDT 联合诊断系统 v3.0

> 🏥 颅内占位性病变 AI 辅助诊断 | Hub + 4 Avatar 架构
> 开发者：徐老师 & 小柯同学 | 北京大学深圳医院

---

## 简介

模拟真实医院多学科会诊（MDT）的 AI 诊断系统。采用 **1 个 Hub 主持人 + 4 个 AI 专家 Avatar** 并行会诊架构：

```
         ┌─────────────────────────┐
         │   🧠 Hub Agent          │
         │   神经外科主持人          │
         │   假设生成 · 任务分派 · 加权裁决  │
         └──────┬──────┬──────┬──────┘
                │      │      │
    ┌───────────┼──────┼──────┼───────────┐
    │           │      │      │           │
    ▼           ▼      ▼      ▼           ▼
Avatar 1   Avatar 2  Avatar 3  Avatar 4
影像判读    分子病理   文献检索   临床药学
Qwen-VL    DeepSeek  PubMed   DeepSeek
```

**核心能力**：
- 胶质母细胞瘤（GBM）、脑转移瘤、原发性 CNS 淋巴瘤（PCNSL）三病鉴别诊断
- MRI 多序列判读（T1/T2/FLAIR/DWI/ADC/SWI/T1+C/PWI/MRS）
- WHO CNS5 分子分类对照
- NCCN 2025 / EANO 2023 / CACA 2024 治疗推荐
- 最多 3 轮自反思追问循环
- 量化权重打分 + 可追溯决策链条

**验证数据**：
- 一线临床大夫在三病疑难病例上的准确率：**55%**
- 本系统（DeepSeek v4 Pro + 知识库 + 结构化提示词）：**75%**
- 提升：**+20 个百分点**

---

## 快速开始

### 前置条件

| 依赖 | 说明 | 获取方式 |
|------|------|---------|
| **Claude Code** | CLI 工具 | `npm install -g @anthropic-ai/claude-code` |
| **DeepSeek v4 API Key** | Hub + Avatars 2/3/4 的推理引擎 | [platform.deepseek.com](https://platform.deepseek.com) |
| **Qwen-VL (DashScope) API Key** | Avatar 1 多模态影像判读 | [dashscope.aliyun.com](https://dashscope.aliyun.com) |
| **PubMed MCP 插件** | Avatar 3 文献检索 | 安装 `medical-mcps` 插件 |

### 安装步骤

#### 1. 克隆仓库

```bash
# 克隆到 Claude Code skills 目录
git clone https://github.com/<你的用户名>/glioma-diagnosis.git \
  ~/.claude/skills/glioma-diagnosis
```

或者直接下载解压到 `C:\Users\<用户名>\.claude\skills\glioma-diagnosis\`。

#### 2. 配置 MCP 服务

在 `~/.claude/mcp.json` 中添加千问VL 影像服务：

```json
{
  "mcpServers": {
    "qwen-vl": {
      "type": "stdio",
      "command": "python",
      "args": ["C:\\Users\\<用户名>\\qwen-vl-mcp\\server.py"],
      "env": {
        "DASHSCOPE_API_KEY": "<你的千问API Key>"
      }
    }
  }
}
```

#### 3. 配置模型

Claude Code 默认使用配置的模型。确保已配置 DeepSeek v4 Pro 或同等推理模型。

#### 4. 验证安装

在 Claude Code 中输入：

```
调用 glioma-diagnosis skill，对一个颅内占位病例进行 MDT 会诊
```

---

## 使用方式

### 交互模式

```
用户：这是一个57岁男性，有黑色素瘤病史，MRI显示左侧额叶环形强化病灶...

Hub Agent 自动：
  1. 生成 3 个鉴别假设（GBM / 转移瘤 / PCNSL）
  2. 同时调用 4 个 Avatar 会诊
  3. 加权打分
  4. 如果分数不够 → 追问循环
  5. 输出完整的 MDT 诊断报告
```

### 实测模式

将测试病例放在 Excel 中，每行一个病例，包含：
- 病例编号
- 年龄/性别
- 病史摘要
- MRI 关键发现
- 分子/实验室检查
- 金标准诊断

然后让系统逐行会诊，记录每个病例的：
- MDT 诊断结论
- 与金标准是否一致
- 各 Avatar 评分
- 追问轮次

---

## 文件结构

```
glioma-diagnosis/
├── README.md                          ← 本文件
├── SKILL.md                           ← Hub Agent 主调度器（v3.0）
├── agents/
│   ├── avatar-1-imaging.md            ← 🧠 神经放射（Qwen-VL 多模态）
│   ├── avatar-2-molecular.md          ← 🧬 分子病理（标志物/通路）
│   ├── avatar-3-literature.md         ← 📚 循证医学（PubMed 检索）
│   └── avatar-4-pharma.md             ← 💊 临床药学（方案/DDI）
├── references/                        ← 23 篇指南/共识精炼
│   ├── INDEX.md                       ← 文件索引 + 版本溯源
│   ├── mdt-workflow.md                ← MDT 决策树流程图（Mermaid）
│   ├── differential-diagnosis.md      ← 三病 17 维鉴别矩阵
│   ├── glioma-guidelines.md           ← 胶质瘤三指南对照
│   ├── pcnsl-guidelines.md            ← PCNSL 三指南对照
│   ├── brain-metastasis-guidelines.md ← 脑转移瘤指南
│   ├── nccn-2025-glioma-treatment.md  ← NCCN 2025 治疗流程
│   ├── eano-2023-glioma-full.md       ← EANO 2023 完整指南
│   ├── who-2021-molecular-diagnosis.md← WHO CNS5 分子诊断
│   └── ...（共 23 篇）
└── data/images/                       ← 313 张 CNS 肿瘤 MRI
    ├── glioma/    (58 张)
    ├── lymphoma/  (57 张)
    ├── metastasis/(108 张)
    └── unknown/   (70 张)
```

---

## 实测记录模板

每次测试运行，填写以下表格：

| 病例ID | 金标准 | MDT诊断 | 正确? | H1分 | H2分 | H3分 | 追问轮次 | 备注 |
|--------|--------|---------|:---:|:---:|:---:|:---:|:------:|------|
| CASE001 | GBM | GBM | ✅ | 8.5 | 4.2 | 3.1 | 1 | 典型病例 |
| CASE002 | PCNSL | 转移瘤 | ❌ | 5.5 | 7.8 | 6.2 | 3 | DWI特征被忽略 |

---

## 版本历史

| 版本 | 日期 | 更新 |
|------|------|------|
| v2.1 | 2026-06-30 | 双 AI 线性对话 + 22篇指南 |
| **v3.0** | **2026-08-11** | **多智能体 MDT：Hub + 4 Avatar 并行会诊** |

---

## 致谢

- 北京大学深圳医院神经外科
- 知识库来源：WHO CNS5 / NCCN / EANO / CACA 等国际指南

---

## 许可证

本项目的代码和提示词文件采用 MIT 许可证。

⚠️ **医疗免责声明**：本系统为研究阶段的 AI 辅助决策工具，**不构成临床诊断**。所有诊断结论必须由执业医师审核确认后方可用于临床决策。
