---
description: Run a First-Principles Opportunity Analysis on a specific industry or domain.
---

# Opportunity Analysis Workflow

This workflow orchestrates the First-Principles Analysis to discover high-value opportunities.

## Workflow Visualization

```mermaid
flowchart TD
    Start([开始分析]) --> Input[输入收集<br/>目标行业]
    
    Input --> P1[Phase 1: 解构<br/>Fact Officer]
    P1 --> F[outputs/facts.md<br/>[F] + [U]]
    
    F --> Audit1{审查官}<br/>检查标签纯度
    Audit1 -->|VETO| P1
    Audit1 -->|PASS| P2[Phase 3: 重构<br/>Hypothesis Officer]
    
    P2 --> H[outputs/hypotheses.md<br/>[H] 逻辑链]
    
    H --> Audit2{审查官}<br/>检查无[U]污染
    Audit2 -->|VETO| P2
    Audit2 -->|PASS| P3[Phase 5: 合成<br/>Opportunity Officer]
    
    P3 --> O[outputs/opportunities.md<br/>[O] 机会]
    P3 --> G[outputs/gaps.md<br/>被锁定路径]
    
    O --> Audit3{审查官}<br/>验证证据链
    Audit3 -->|VETO| P3
    Audit3 -->|PASS| Report[生成最终报告]
    
    Report --> End([分析完成])
```

## Steps

1.  **Input Collection**
    *   Ask User for the target industry or domain.
    *   Ask User for any specific constraints or "status quo" they want to challenge.

2.  **Phase 1: Deconstruction (Fact Officer)**
    *   **Action**: Activate `Fact Officer`.
    *   **Prompt**: "List the atomic facts for [Industry]. Ignore current practices. Use strict [F] and [U] labeling."
    *   **Output**: Update `outputs/facts.md`.

3.  **Phase 2: Fact Integrity Audit (Integrity Checker)**
    *   **Action**: Activate `Integrity Checker`.
    *   **Prompt**: "Review `outputs/facts.md`. Check for correct labeling. VETO if [U] is missing for uncertain items."
    *   **Output**: Apppend to `outputs/integrity_report.md`. If VETO, go back to Step 2.

4.  **Phase 3: Reconstruction (Hypothesis Officer)**
    *   **Action**: Activate `Hypothesis Officer`.
    *   **Prompt**: "Using `outputs/facts.md`, build logic chains. SKIP any [U] items. Label all outputs as [H]."
    *   **Output**: Update `outputs/hypotheses.md`.

5.  **Phase 4: Logic Integrity Audit (Integrity Checker)**
    *   **Action**: Activate `Integrity Checker`.
    *   **Prompt**: "Review `outputs/hypotheses.md`. VETO if any [H] relies on a [U] node. VETO logical leaps."
    *   **Output**: Apppend to `outputs/integrity_report.md`. If VETO, go back to Step 4.

6.  **Phase 5: Opportunity Synthesis (Opportunity Officer)**
    *   **Action**: Activate `Opportunity Officer`.
    *   **Prompt**: "Compare `outputs/hypotheses.md` (Theory) with [Current Reality]. Identify gaps and define opportunities [O]. Report Gaps for locked paths."
    *   **Output**: Update `outputs/opportunities.md`.

7.  **Phase 6: Final Audit (Integrity Checker)**
    *   **Action**: Activate `Integrity Checker`.
    *   **Prompt**: "Review `outputs/opportunities.md`. Verify lineage [F]->[H]->[O]. VETO if lineage is broken."
    *   **Output**: Final Report.
