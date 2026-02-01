# 第一性原理机会分析 (First-Principles Opportunity Analysis)

本技能包旨在通过第一性原理思维模型，深度剖析行业机会。它不依赖类比思维（"别人怎么做"），而是通过解构基础事实，寻找从这一事实出发的必然推论，从而发现未被满足的市场空白。

## 快速开始 (Quick Start)

### 安装与使用

```bash
# 1. 进入技能包目录
cd first_principles_skill

# 2. 阅读核心文档
cat SKILL.md              # 系统核心规则
cat workflows/opportunity_analysis.flow.md  # 工作流定义

# 3. 查看示例输出
cat outputs/facts.md      # 事实示例
cat outputs/hypotheses.md # 假设示例
cat outputs/opportunities.md  # 机会示例
```

### 基本使用流程

1. **启动分析** - 提供目标行业给系统
2. **Fact Officer** 解构行业 → 生成 `facts.md`
3. **Hypothesis Officer** 构建逻辑链 → 生成 `hypotheses.md`
4. **Opportunity Officer** 识别机会 → 生成 `opportunities.md`
5. **Integrity Checker** 全程质量把关 → 生成 `integrity_report.md`

### 输出模板

每个输出文件都有对应的模板供参考：
- `outputs/template_facts.md` - 事实报告模板（含元数据）
- `outputs/template_hypotheses.md` - 假设报告模板
- `outputs/template_opportunities.md` - 机会报告模板
- `outputs/template_integrity_report.md` - 审查报告模板
- `outputs/gaps.md` - 缺口报告模板

所有输出文件均包含**元数据区域**：生成时间、目标行业、技能版本、分析阶段、Agent信息

---

## 核心流程

1.  **事实收集 (Fact Officer)**: 剥离噪音，收集行业不可辩驳的基础事实（物理、经济、人性）。
2.  **假设构建 (Hypothesis Officer)**: 基于事实构建推论链条，提出"如果事实为真，那么..."的假设。
3.  **机会挖掘 (Opportunity Officer)**: 对比现状与理论极限，发现差距即机会。
4.  **完整性审查 (Integrity Checker)**: 充当否决机制，剔除基于类比、传统惯性或虚假前提的分析。

## 输出产物

| 文件 | 内容说明 |
|------|----------|
| `facts.md` | 行业基石事实清单（[F]标签） |
| `hypotheses.md` | 逻辑推导链（[H]标签） |
| `opportunities.md` | 高价值机会点评估（[O]标签） |
| `gaps.md` | 被锁定的未知/缺口（[U]标签） |
| `integrity_report.md` | 审查通过与被否决的记录 |

---

## 标签系统说明

本系统使用严格的标签协议确保分析质量：

- **[F] Fact** - 不可辩驳的原子事实（物理/经济/人性）
- **[H] Hypothesis** - 基于[F]的逻辑推论（Because...Therefore...）
- **[U] Unknown** - 缺失数据或未验证假设（**分析路径必须终止**）
- **[O] Opportunity** - 基于[H]的结构性机会

---

## 目录结构

```
first_principles_skill/
├── skill.yaml              # 技能元数据
├── config.yaml             # 分析配置参数
├── README.md               # 本文件
├── SKILL.md                # 系统核心规则文档
├── agents/                 # Agent定义
│   ├── fact_officer.md
│   ├── hypothesis_officer.md
│   ├── opportunity_officer.md
│   └── integrity_checker.md
├── workflows/              # 工作流定义
│   └── opportunity_analysis.flow.md
├── orchestrator/           # 系统提示词
│   └── system_prompt.md
├── outputs/                # 输出模板与示例
│   ├── facts.md            # 在线心理咨询示例
│   ├── hypotheses.md       # 在线心理咨询示例
│   ├── opportunities.md    # 在线心理咨询示例
│   ├── integrity_report.md # 审查报告示例
│   ├── gaps.md             # 缺口报告模板
│   ├── template_facts.md       # 事实报告模板（含元数据）
│   ├── template_hypotheses.md  # 假设报告模板
│   ├── template_opportunities.md # 机会报告模板
│   └── template_integrity_report.md # 审查报告模板
└── examples/               # 完整行业示例
    ├── academic_assistant/ # 学术辅助工具示例（新增）
    │   ├── facts.md
    │   ├── hypotheses.md
    │   ├── opportunities.md
    │   └── integrity_report.md
    ├── education/          # 在线教育示例
    │   ├── facts.md
    │   ├── hypotheses.md
    │   └── opportunities.md
    └── logistics/          # 物流配送示例
        ├── facts.md
        ├── hypotheses.md
        └── opportunities.md
```

---

## 完整示例

本技能包包含4个完整的行业分析示例，供参考学习：

### 示例1: 论文导师助手（学术辅助工具）⭐ 新增
- `examples/academic_assistant/facts.md` - 认知科学、学术规范、AI能力边界
- `examples/academic_assistant/hypotheses.md` - 挑战师生配比、统一教学、AI代写等谬误
- `examples/academic_assistant/opportunities.md` - 分层指导、自适应训练、诚信嵌入式教学
- `examples/academic_assistant/integrity_report.md` - 完整审查报告示例

### 示例2: 在线教育
- `examples/education/facts.md` - 认知科学、注意力机制相关事实
- `examples/education/hypotheses.md` - 挑战传统授课模式
- `examples/education/opportunities.md` - 自适应学习、教师分层等机会

### 示例3: 物流配送
- `examples/logistics/facts.md` - 物理约束、交通、能源相关事实
- `examples/logistics/hypotheses.md` - 挑战中心仓、即时配送等假设
- `examples/logistics/opportunities.md` - 前置仓、聚合配送等机会

### 示例4: 在线心理咨询（已有）
- `outputs/facts.md` - 事实示例
- `outputs/hypotheses.md` - 假设示例
- `outputs/opportunities.md` - 机会示例

---

## 贡献与扩展

欢迎贡献！请阅读以下文档：

- **[CONTRIBUTING.md](CONTRIBUTING.md)** - 详细的贡献指南，包含PR流程、代码风格、审查标准
- **[AGENTS.md](../AGENTS.md)** - 开发者规范，包含文件结构、标签协议、Review Checklist
- **SKILL.md** - 系统核心规则

### 快速贡献检查

提交 PR 前，请确认：
- [ ] 遵循 [F]/[H]/[U]/[O] 标签协议
- [ ] 使用 Because...Therefore... 逻辑结构
- [ ] 已通过 YAML 语法验证
- [ ] 文档已同步更新

---

*Version: 1.0.0 | Language: zh-CN | Author: Antigravity*
