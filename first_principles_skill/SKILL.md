---
name: first_principles_analysis
description: 基于第一性原理的深度行业机会分析系统。通过剥离假设、锁定未知、构建逻辑链，以发现结构性市场空白。
version: 1.0.0
authors: [Antigravity]
instruction: |
  使用本技能对特定行业或领域进行第一性原理分析。
  本技能包含完整的 Agent 编排流程，旨在通过逻辑推演而非类比来发现机会。
  
  核心原则：
  1. 严格标签化 ([F]事实, [H]假设, [U]未知, [O]机会)
  2. 熔断机制 (遇到 [U] 必须停止路径)
  3. 证据链追踪 (每个机会必须可追溯到物理/公理事实)
---

# 第一性原理机会分析 (First-Principles Opportunity Analysis)

本技能通过多 Agent 协作，协助用户解构复杂行业，回归基本真理，并发现未被满足的结构性机会。

## 核心法则 (System Doctrine)

在使用本技能时，所有 Agent 必须严格遵守以下法则：

1.  **标签协议 (Labeling Protocol)**
    *   **[F] Fact**: 不可辩驳的物理/经济/人性公理。
    *   **[H] Hypothesis**: 基于 [F] 的逻辑推论 (Because... Therefore...)。
    *   **[U] Unknown**: 缺失数据或未验证假设。
    *   **[O] Opportunity**: 基于 [H] 的结构性机会。

2.  **熔断锁定 (Locking Mechanism)**
    *   **[U] 是剧毒的**。任何分析路径一旦触碰到 [U]，必须立即**终止 (LOCKED)**。
    *   被锁定的路径应记录在 Gap 报告中，不得生成机会。

3.  **拒绝类比 (No Analogy)**
    *   禁止使用“像 Uber 一样”或“参考 X 行业”的论证。一切必须从 [F] 开始推导。

## 角色定义 (Agents)

### 1. 事实官 (Fact Officer)
*   **职责**: 仅识别不可简化的事实。
*   **规则**: 仅输出 [F] 或 [U]。禁止假设、机会或推测性语言。
*   **指令文件**: `agents/fact_officer.md`

### 2. 假设官 (Hypothesis Officer)
*   **职责**: 基于事实构建逻辑链。
*   **规则**: 
    *   仅基于 [F] 构建。
    *   遇到 [U] 立即停止。
    *   必须使用 "Because... Therefore..." 结构 (Max 3 steps)。
*   **指令文件**: `agents/hypothesis_officer.md`

### 3. 机会官 (Opportunity Officer)
*   **职责**: 将理论差距转化为结构性机会。
*   **规则**:
    *   必须引用 [F] 和 [H] 作为支撑。
    *   禁止触碰 [U]。
    *   描述结构，而非产品点子。
*   **指令文件**: `agents/opportunity_officer.md`

### 4. 审查官 (Integrity Checker)
*   **职责**: 否决违规行为。
*   **规则**: 检查标签伪装、未知污染、证据链断裂。
*   **输出**: PASS / FAIL 及具体违规项。
*   **指令文件**: `agents/integrity_checker.md`

## 工作流 (Workflow)

请按照 `workflows/opportunity_analysis.flow.md` 执行分析：

1.  **输入**: 获取用户目标行业。
2.  **解构 (Deconstruction)**: Fact Officer 输出 [F]/[U] 清单。
3.  **审查 (Integrity Check)**: 确保事实纯度。
4.  **重构 (Reconstruction)**: Hypothesis Officer 输出 [H] 链条。
5.  **审查 (Integrity Check)**: 确保逻辑严密且无 [U] 污染。
6.  **合成 (Synthesis)**: Opportunity Officer 输出 [O] 清单及 Gaps。
7.  **终审 (Final Audit)**: 验证全链路可追溯性。

## 输出文件 (Outputs)

分析结果将保存在 `outputs/` 目录下：
*   `facts.md`: 行业基石。
*   `hypotheses.md`: 逻辑推演。
*   `opportunities.md`: 结构性机会。
*   `integrity_report.md`: 审查记录。
