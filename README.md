# 个人 Codex Skills 地图

这是我持续封装和公开发布的一组个人 Codex skills。

它们不是随机堆在一起的 prompt，而是从我自己高频重复的工作流里长出来的能力组件。主题主要集中在三类：

- AI 产品工作：需求评审、PRD 相关判断
- 个人工作流：skill 入口、skill 运维、知识整理
- 求职场景：简历版本化改写与风险控制

如果你第一次来到这里，最推荐的入口是：

- [`skill-home`](https://github.com/fengzoey01-oss/skill-home)：技能首页，先帮你选 skill
- [`skill-concierge`](https://github.com/fengzoey01-oss/skill-concierge)：技能顾问，先推荐再确认

## 技能地图

### 1. 技能入口层

#### [`skill-home`](https://github.com/fengzoey01-oss/skill-home)

给 Codex Skills 做一个真正能用的首页。

适合：

- 我不知道现在该用哪个 skill
- 我想要一个更傻瓜的统一入口
- 我希望系统先推荐，再决定是否继续

最短用法：

```text
用 $skill-home 帮我选
```

#### [`skill-concierge`](https://github.com/fengzoey01-oss/skill-concierge)

一个更轻量的技能顾问。

适合：

- 先根据任务目标推荐 skill
- 调用前先解释原因
- 保留人工确认，而不是黑盒自动路由

最短用法：

```text
用 $skill-concierge 帮我选 skill
```

### 2. AI 产品工作层

#### [`ai-product-requirement-review`](https://github.com/fengzoey01-oss/ai-product-requirement-review)

用于评审 AI 产品需求、Agent 方案、模型可行性、数据策略、评测指标和兜底设计。

适合：

- 审 AI PRD
- 判断一个 AI Agent 需求是否真的能落地
- 补模型、数据、评测、降级、安全、合规视角

最短用法：

```text
用 $ai-product-requirement-review 评审这个 AI 产品 PRD
```

### 3. 求职与个人资产层

#### [`ai-pm-resume-safe-iteration`](https://github.com/fengzoey01-oss/ai-pm-resume-safe-iteration)

面向 AI 产品经理求职场景的简历改写 skill，默认另存版本，并对背调风险做控制。

适合：

- 根据老师建议继续改简历
- 合并多个历史版本
- 不覆盖原稿
- 降低高风险表述

最短用法：

```text
用 $ai-pm-resume-safe-iteration 根据老师建议改这一版，另存一版
```

#### [`obsidian-ai-pm-knowledge-ops`](https://github.com/fengzoey01-oss/obsidian-ai-pm-knowledge-ops)

围绕 AI 产品经理求职、研究和写作输出的 Obsidian 知识工作流。

适合：

- 整理 NotebookLM 内容
- 处理 Web Clipper 收件箱
- 把飞书访谈和会议资料沉淀成原子笔记
- 让 Obsidian 里的知识真正流动起来

最短用法：

```text
用 $obsidian-ai-pm-knowledge-ops 把这批材料沉淀进我的 Obsidian
```

### 4. Skill 运维层

#### [`codex-skill-ops`](https://github.com/fengzoey01-oss/codex-skill-ops)

把 skill 的安装、验证、打包和发布串起来。

适合：

- 从 GitHub 安装一个 skill
- 检查 skill 到底有没有装好
- 区分目录名和 trigger name
- 把 skill 整理成可公开仓库并推到 GitHub

最短用法：

```text
用 $codex-skill-ops 安装这个 skill
```

## 怎么选

如果你不想记这些名字，可以直接从入口层开始：

1. 先用 `skill-home`
2. 如果你想保留“推荐后再确认”的手感，就用 `skill-concierge`
3. 真正进入具体任务后，再切到对应 skill

## 仓库列表

- [`skill-home`](https://github.com/fengzoey01-oss/skill-home)
- [`skill-concierge`](https://github.com/fengzoey01-oss/skill-concierge)
- [`ai-product-requirement-review`](https://github.com/fengzoey01-oss/ai-product-requirement-review)
- [`ai-pm-resume-safe-iteration`](https://github.com/fengzoey01-oss/ai-pm-resume-safe-iteration)
- [`obsidian-ai-pm-knowledge-ops`](https://github.com/fengzoey01-oss/obsidian-ai-pm-knowledge-ops)
- [`codex-skill-ops`](https://github.com/fengzoey01-oss/codex-skill-ops)

## 后续方向

这套个人 skills 还会继续长，后面大概率会沿着这些方向扩展：

- 更完整的 AI 产品经理求职工作流
- 更多知识输入到沉淀的自动化桥接
- 更稳定的 skill 封装与发布标准

如果你也在做自己的 Codex skill 体系，这个仓库可以当一张技能地图来看。
