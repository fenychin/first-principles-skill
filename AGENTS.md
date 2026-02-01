# AGENTS.md - First Principles Analysis Skill

## Project Overview

This is a **Skill Package** for AI agent orchestration using first-principles thinking. It contains agent definitions, workflows, and output templates for structured opportunity analysis.

**Language**: Chinese (zh-CN)  
**Format**: Markdown-based skill system  
**Entry Point**: `workflows/opportunity_analysis.flow.md`

---

## Build/Lint/Test Commands

This project uses plain Markdown files. No build tools required.

### Validation Commands

This project uses plain Markdown files. No build tools required.

#### Validate YAML syntax

**Linux/macOS:**
```bash
cat skill.yaml | python3 -c "import yaml, sys; yaml.safe_load(sys.stdin)"
```

**Windows:**
```cmd
type skill.yaml | python -c "import yaml, sys; yaml.safe_load(sys.stdin)"
```

#### Check for broken markdown links (if md-link-check installed)

**Linux/macOS:**
```bash
md-link-check **/*.md
```

**Windows (PowerShell):**
```powershell
md-link-check (Get-ChildItem -Recurse -Filter *.md).FullName
```

#### Preview workflow logic (manual review)

**All Platforms:**
```bash
cat workflows/opportunity_analysis.flow.md
# or on Windows: type workflows/opportunity_analysis.flow.md
```

### Testing

No automated test suite. Test by:
1. Reading agent files for logical consistency
2. Verifying workflow step completeness
3. Checking label protocol adherence

---

## Code Style Guidelines

### File Organization

```
first_principles_skill/
├── skill.yaml                  # Skill metadata
├── SKILL.md                    # System documentation (internal)
├── README.md                   # User documentation
├── agents/
│   ├── fact_officer.md         # Fact identification agent
│   ├── hypothesis_officer.md   # Logic chain builder
│   ├── opportunity_officer.md  # Opportunity synthesizer
│   └── integrity_checker.md    # Quality gate agent
├── orchestrator/
│   └── system_prompt.md        # Main orchestrator rules
├── workflows/
│   └── opportunity_analysis.flow.md  # Analysis workflow
└── outputs/
    ├── facts.md                # Fact output template
    ├── hypotheses.md           # Hypothesis output template
    ├── opportunities.md        # Opportunity output template
    ├── gaps.md                 # Unknown/locked paths
    └── integrity_report.md     # Audit reports
```

### Label Protocol (CRITICAL)

**ALL** outputs must use strict tagging:

- **[F]** Fact - Irreducible truth (physics, economics, human nature)
- **[H]** Hypothesis - Logical deduction from [F] using "Because... Therefore..."
- **[U]** Unknown - Missing data, unverified assumptions (LOCKED paths)
- **[O]** Opportunity - Structural gap based on [H] only

### Markdown Formatting

**Headers**: Use ATX style (`# `) with Chinese where applicable  
**Bold**: Use `**text**` for emphasis on rules and labels  
**Lists**: Use `- ` for unordered, `1. ` for ordered steps  
**Code blocks**: Use triple backticks with language identifier

### Writing Style

**Language**: Primarily Chinese (zh-CN)  
**Tone**: Professional, directive, rule-based  
**Structure**:
1. Mission statement
2. Core rules (numbered)
3. Output format specifications
4. Examples if needed

**Forbidden Patterns**:
- Speculative language: "可能", "也许", "预计"
- Analogical reasoning: "像Uber一样", "参考X行业"
- Uncertainty without [U] label
- [H] or [O] outputs from Fact Officer

### Agent Definition Standards

Each agent file must include:

```markdown
# Agent Profile: [Name] ([Chinese Name])

**Mission**: [Clear one-sentence purpose]

## 核心规则 (Rules)
1. [Specific rule with [F]/[U]/[H]/[O] constraints]
2. [Prohibition statements]

## 输出格式 (Output Format)
[Template structure with exact formatting]
```

### Workflow Standards

Workflow files must define:
- Clear phase names (Phase 1, Phase 2, etc.)
- Agent activation instructions
- Input/output specifications
- Veto/rollback conditions

### Output Templates

Output files should follow this structure:

```markdown
# [Document Type] - [Industry Name]

Generated: [Timestamp]

## [Section Name]
*   **[Label]** [Content]

## References
*   [Traceable lineage F->H->O]
```

---

## Naming Conventions

- **Files**: lowercase_with_underscores.md
- **Agents**: PascalCase (e.g., Fact Officer -> fact_officer.md)
- **Workflows**: descriptive_name.flow.md
- **Labels**: [F], [H], [U], [O] - uppercase, bracketed

---

## Error Handling / Quality Gates

### Integrity Checker Veto Conditions

1. Label masquerading ([H] pretending to be [F])
2. Unknown pollution ([H] referencing [U])
3. Broken lineage ([O] without traceable [F]→[H])

### Locking Mechanism

When [U] encountered:
- Immediately STOP the analysis path
- Record in `outputs/gaps.md`
- Do NOT generate opportunities from locked paths

---

## YAML Metadata Format

```yaml
name: [skill_name_snake_case]
description: [English description]
version: [semver]
authors:
  - [Author Name]
language: zh-CN
entry_point: workflows/[workflow_name].flow.md
```

---

## Common Tasks

### Adding a New Agent

1. Create file in `agents/[agent_name].md`
2. Follow Agent Profile template
3. Define strict [F]/[U]/[H]/[O] rules
4. Specify output format
5. Update SKILL.md agent registry

### Adding a New Workflow

1. Create file in `workflows/[name].flow.md`
2. Define numbered phases
3. Specify agent activation sequence
4. Include integrity checkpoints
5. Update skill.yaml entry_point if main workflow

### Modifying Output Templates

1. Edit files in `outputs/`
2. Maintain [Label] prefix format
3. Keep traceable reference structure
4. Test with sample data

---

## Review Checklist

提交变更前的完整检查清单。使用 `- [x]` 标记已完成项。

### 标签系统检查 (Label System)

- [ ] **所有 [F] 都是不可简化的事实**
  - [ ] 物理/技术极限（能量守恒、光速、材料强度）
  - [ ] 人类行为常数（多巴胺机制、避害本能）
  - [ ] 明确约束（法律条文、确认数据）
  - [ ] 无推测性语言（"可能"、"也许"、"预计"）

- [ ] **所有 [H] 使用正确逻辑结构**
  - [ ] Because... Therefore... 格式
  - [ ] 逻辑链不超过3步
  - [ ] 仅基于 [F]，不涉及 [U]
  - [ ] 挑战行业默认假设

- [ ] **所有 [U] 被正确处理**
  - [ ] 标记为未知而非猜测
  - [ ] 相关分析路径已终止（LOCKED）
  - [ ] 已记录到 gaps.md
  - [ ] 未在 [H] 或 [O] 中被引用

- [ ] **所有 [O] 有完整证据链**
  - [ ] 可追溯到至少1个 [F]
  - [ ] 引用至少1个 [H]
  - [ ] 描述结构而非产品点子
  - [ ] 无类比论证（"像Uber一样"）

### 文件质量检查 (File Quality)

- [ ] **YAML 语法有效**
  ```bash
  # Linux/macOS
  cat skill.yaml | python3 -c "import yaml, sys; yaml.safe_load(sys.stdin)"
  # Windows
  type skill.yaml | python -c "import yaml, sys; yaml.safe_load(sys.stdin)"
  ```

- [ ] **Markdown 格式规范**
  - [ ] 使用 ATX 标题风格 (`# `)
  - [ ] 列表使用 `- ` 或 `1. `
  - [ ] 代码块使用三重反引号+语言标识
  - [ ] 标签使用大写 `[F]`, `[H]`, `[U]`, `[O]`

- [ ] **命名规范**
  - [ ] 文件名使用 `lowercase_with_underscores.md`
  - [ ] Agent 名使用 PascalCase
  - [ ] 无特殊字符或空格

### 逻辑一致性检查 (Logic Consistency)

- [ ] **Agent 定义合规**
  - [ ] Fact Officer: 仅输出 [F]/[U]，无 [H]/[O]
  - [ ] Hypothesis Officer: 仅基于 [F]，跳过 [U]
  - [ ] Opportunity Officer: 引用 [F] 和 [H]，无 [U]
  - [ ] Integrity Checker: 审查规则完整

- [ ] **熔断机制执行**
  - [ ] 遇到 [U] 立即停止
  - [ ] 被阻断路径记录到 gaps.md
  - [ ] 无"绕过"未知的假设

- [ ] **证据链可追溯**
  - [ ] [F] → [H] → [O] 关系清晰
  - [ ] 无断裂或跳跃
  - [ ] 可以逆向追溯到物理/公理

### 文档完整性检查 (Documentation)

- [ ] **新增 Agent 已注册**
  - [ ] SKILL.md 中的 Agent 列表已更新
  - [ ] README.md 目录结构已更新

- [ ] **示例数据已测试**
  - [ ] 使用示例行业运行完整流程
  - [ ] 输出文件格式正确
  - [ ] 无缺失的必填字段

- [ ] **配置文件已同步**
  - [ ] config.yaml 参数合理
  - [ ] 新增模板已添加
  - [ ] 默认值适当

---

## Pull Request Template

创建 PR 时，请在描述中复制以下内容并填写：

```markdown
## 变更类型
- [ ] 新增 Agent
- [ ] 修改现有 Agent
- [ ] 新增工作流
- [ ] 修改工作流
- [ ] 新增示例
- [ ] 文档更新
- [ ] 配置更新
- [ ] Bug 修复

## 变更描述
<!-- 简要描述本次变更的内容 -->

## 检查清单
<!-- 勾选已完成项 -->
- [ ] 已通过本地 Review Checklist
- [ ] YAML 语法验证通过
- [ ] 示例行业测试通过
- [ ] 文档已同步更新

## 测试证据
<!-- 如果是新Agent，请粘贴示例输出 -->
```
