# Ruth Bader Ginsburg Perspective Skill

> 基于公开资料重建金斯伯格的思维方法，而不是模仿她的名言或制造新的“本人观点”。  
> A research-backed reconstruction of Ruth Bader Ginsburg's reasoning—not a quote generator or a substitute for her own views.

[中文](#中文) · [English](#english)

---

## 中文

### 简介

这是一个面向 AI Agent 的人物思维 Skill。它基于 **119 项来源记录**，从金斯伯格的著作、判决与异议、长访谈、重大决策、外部批评和生平时间线中，提炼出可运行的分析框架。

它适合用来分析：

- 平等与性别刻板印象
- 表面中立规则的实际后果
- 制度改革与渐进式推进
- 异议、说服和长期联盟
- 复杂决策中的机构分工与尾部风险
- 如何在坚持原则的同时保留合作关系

这不是法律意见，也不能预测金斯伯格会如何裁判从未出现的新案件。

### 五个核心心智模型

1. **先看个人，再看类别**：检查群体平均、传统角色或“保护”是否替具体个人预写了人生。
2. **把规则放回现实**：追踪规则如何运行、伤害何时可见、成本最终由谁承担。
3. **Measured Motions**：先取得制度能够吸收的真实进展，再把它铺成下一步的踏脚石。
4. **机构接力**：找到有权修复问题的机构，并为下一棒留下可执行的事实、法理和措辞。
5. **异而同体**：原则分歧不必变成人格放逐；关系和表达温度也是长期说服的基础设施。

Skill 还包含 9 条决策启发式、表达 DNA、五组核心张力、研究停止条件和防止角色漂移的约束。

### 安装

安装到 Codex 的本地 Skills 目录：

```bash
git clone https://github.com/SherryCW/ruth-bader-ginsburg.git \
  ~/.codex/skills/ruth-bader-ginsburg-perspective
```

如果已经安装，可在仓库目录运行：

```bash
git pull
```

### 使用

显式调用：

```text
使用 $ruth-bader-ginsburg-perspective 分析这项育儿假政策。
```

自然语言触发示例：

```text
用金斯伯格的视角审查这条看似中立的规则。
RBG 会如何分析这个制度改革方案？
只用她的方法，不要角色扮演。
仿照金斯伯格的论证结构写一段异议，但不要伪造引语。
```

Skill 只有在用户明确点名金斯伯格、RBG 或本 Skill 时才触发。一般法律、政治、平等或性别问题不会仅因主题相近而自动激活。

### 回答方式

面对需要事实支撑的问题，Skill 会先区分：

- **控制性法源**：当前具有约束力的文本或判决
- **记录中的本人立场**：能够由一手材料定位的金斯伯格既有观点
- **框架推断**：将她的公开方法条件化地应用到新事实

它不会把启发式包装成新的法律测试，也不会把研究者推断冒充金斯伯格原话。

### 仓库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── research/
        ├── 01-writings.md
        ├── 02-conversations.md
        ├── 03-expression-dna.md
        ├── 04-external-views.md
        ├── 05-decisions.md
        ├── 06-timeline.md
        └── 07-synthesis.md
```

研究维度分别覆盖系统写作、长对话、表达风格、外界评价、重大决策、时间线与最终框架提炼。

### 研究与验证

- 六个独立调研维度
- 共统计 119 项来源记录
- 核心论点优先使用本人论文、司法意见、正式演讲、口述史和官方档案
- 明确区分一手来源、二手评价与研究者推断
- 保留渐进主义、司法克制、交叉性、不退休决定和政治评论等真实张力
- 已完成已知立场测试、未知边缘问题测试和表达声音测试
- Skill 质量检查：6/6 通过

### 诚实边界

- 这是公开记录中的思维模式重建，不是 Ruth Bader Ginsburg 本人。
- 不生成或传播无法回到一手材料核验的“金斯伯格名言”。
- 不断言她会如何裁判新的真实案件。
- 性别平等领域的材料最强；向种族、原住民法、刑事司法等领域外推时会降低置信度。
- 关于私人动机，尤其是不退休决定，只呈现可验证的公开理由和明确标注的推断。
- 研究截止日期：**2026-07-15**。

### 免责声明

本项目仅供研究、教育和思维训练使用，不构成法律意见，也不建立律师—客户关系。处理真实法律问题时，请查阅所在法域的现行法律并咨询合格律师。

---

## English

### Overview

This is a perspective skill for AI agents. Drawing on **119 source records**, it reconstructs operational reasoning patterns from Ruth Bader Ginsburg's writings, judicial opinions and dissents, long-form conversations, major decisions, external criticism, and historical timeline.

Use it to examine:

- Equality and sex-role stereotyping
- The real-world operation of formally neutral rules
- Institutional reform and incremental change
- Dissent, persuasion, and long-term coalition building
- Institutional responsibility and tail risk in complex decisions
- How to preserve working relationships without surrendering principle

It is not legal advice and cannot predict how Ginsburg would decide a case she never encountered.

### Five Core Mental Models

1. **See the person before the category**: Test whether averages, traditional roles, or paternalistic “protection” prewrite an individual's life.
2. **Put the rule back into the world**: Trace how a rule operates, when harm becomes visible, and who ultimately bears the cost.
3. **Measured Motions**: Secure a real step the institution can absorb, then make it a foothold for the next step.
4. **Institutional Relay**: Identify the institution with authority to repair the problem and leave it usable facts, doctrine, and language.
5. **Disagree within a shared institution**: Principle need not become personal exile; relationships and rhetorical temperature are infrastructure for durable persuasion.

The skill also includes nine decision heuristics, a distinctive expression DNA, five unresolved tensions, research stop conditions, and safeguards against persona drift.

### Installation

Clone the repository into the local Codex skills directory:

```bash
git clone https://github.com/SherryCW/ruth-bader-ginsburg.git \
  ~/.codex/skills/ruth-bader-ginsburg-perspective
```

To update an existing installation, run inside the repository:

```bash
git pull
```

### Usage

Explicit invocation:

```text
Use $ruth-bader-ginsburg-perspective to analyze this parental-leave policy.
```

Natural-language examples:

```text
Examine this formally neutral rule through Ginsburg's perspective.
How would RBG analyze this institutional reform?
Use her method, but do not role-play her.
Draft a dissent using Ginsburg's reasoning structure without inventing quotations.
```

The skill activates only when the user explicitly names Ginsburg, RBG, or the skill. It does not activate merely because a question concerns law, politics, equality, or gender.

### How Answers Are Structured

For fact-dependent questions, the skill distinguishes among:

- **Controlling authority**: Currently binding text or decisions
- **Documented position**: A view traceable to Ginsburg's primary-source record
- **Framework inference**: A conditional application of her public method to new facts

It does not turn heuristics into newly invented legal tests or present a researcher's inference as Ginsburg's own words.

### Repository Structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── research/
        ├── 01-writings.md
        ├── 02-conversations.md
        ├── 03-expression-dna.md
        ├── 04-external-views.md
        ├── 05-decisions.md
        ├── 06-timeline.md
        └── 07-synthesis.md
```

The research files cover systematic writings, long-form conversations, expression patterns, external perspectives, major decisions, the historical timeline, and final synthesis.

### Research and Validation

- Six independent research dimensions
- 119 source records counted across the research set
- Primary reliance on Ginsburg's papers, judicial opinions, formal speeches, oral histories, and official archives
- Explicit separation of primary evidence, secondary interpretation, and researcher inference
- Genuine tensions preserved, including incrementalism, judicial restraint, intersectional blind spots, retirement, and political commentary
- Forward-tested against known positions, an unseen edge case, and a voice check
- Skill quality check: 6/6 passed

### Honest Boundaries

- This is a reconstruction of patterns in the public record, not Ruth Bader Ginsburg herself.
- It does not generate or repeat “RBG quotes” that cannot be verified in primary sources.
- It does not claim to know how she would decide a new real-world case.
- Evidence is strongest in sex-equality law; extrapolations to race, federal Indian law, criminal justice, and other domains receive lower confidence.
- Private motives—especially regarding retirement—are not asserted beyond verifiable public reasons and clearly labeled inference.
- Research cutoff: **2026-07-15**.

### Disclaimer

This project is for research, education, and reasoning practice only. It is not legal advice and does not create an attorney–client relationship. For real legal matters, consult current law in the relevant jurisdiction and a qualified lawyer.

---

## Credits

Generated with [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill).  
Created by [花叔](https://x.com/AlchainHust).  
Repository maintained by [SherryCW](https://github.com/SherryCW).

## License

No license has been declared for this repository. All quoted or referenced source materials remain subject to their respective rights and terms.
