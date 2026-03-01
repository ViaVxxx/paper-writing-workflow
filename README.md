# ML/AI 论文写作工作流

从研究构思到投稿润色的全生命周期工作流，基于 6 个 Claude Code Agent Skills 构建。

---

## 工作流总览

```
阶段1         阶段2          阶段3        阶段4         阶段5        阶段6
研究构思  -->  方向收敛  -->  结构设计  -->  全文撰写  -->  润色优化  -->  投稿适配

/creative-    /brainstorm-  /doc-co-     /20-ml-      /humanizer   /20-ml-
thinking-     ing-research  authoring    paper-                    paper-
for-research  -ideas                     writing                   writing
```

---

## 快速入口

| 你的状态          | 起始阶段 | 调用命令                              |
| ------------- | ---- | --------------------------------- |
| 完全没方向，想找研究课题  | 阶段 1 | `/creative-thinking-for-research` |
| 有模糊想法，需要聚焦    | 阶段 2 | `/brainstorming-research-ideas`   |
| 方向明确，需要写大纲    | 阶段 3 | `/doc-coauthoring`                |
| 大纲/实验都有，需要写论文 | 阶段 4 | `/20-ml-paper-writing`            |
| 初稿完成，需要润色     | 阶段 5 | `/humanizer`                      |
| 论文写好，换目标会议    | 阶段 6 | `/20-ml-paper-writing`            |

---

## 阶段详解

### 阶段 1：研究构思

**Skill：** `/creative-thinking-for-research`

**目标：** 用认知科学框架突破思维定势，产生结构性新颖的研究想法。

**操作步骤：**

1. 向 Claude 描述你当前的研究领域或遇到的问题
2. Skill 按 4 个阶段依次应用 8 个认知科学框架：

| 阶段              | 框架                                                               | 作用                 |
| --------------- | ---------------------------------------------------------------- | ------------------ |
| Phase 1 (15min) | Constraint Manipulation + Adjacent Possible                      | 列出范式约束，探索近期使能条件    |
| Phase 2 (30min) | Negation + Bisociation + Problem Reformulation                   | 否定软约束、跨域组合矩阵、重述问题  |
| Phase 3 (30min) | Analogical Reasoning + Abstraction Laddering + Janusian Thinking | 结构化类比迁移、泛化/特化、矛盾综合 |
| Phase 4 (15min) | Two-Sentence Test                                                | 过滤和验证              |

3. 每个创意需通过两句话测试：
   
   > "[Domain] struggles with [problem] because [reason]. We [approach] by [mechanism], which works because [insight]."

**产出：** 10-20 个原始创意点（未过滤的创意池）

**使用示例：**

```
/creative-thinking-for-research

我在研究大语言模型的推理能力，当前主流方法（Chain-of-Thought）
在多步数学推理上仍然不稳定，想找到新的突破方向。
```

---

### 阶段 2：方向收敛

**Skill：** `/brainstorming-research-ideas`

**目标：** 从创意池中筛选、评估、精炼出 Top 1-3 个可执行的研究方向。

**操作步骤：**

**Phase 1 — 发散：** 用 10 种框架补充和扩展阶段 1 的创意，生成 10-20 个候选想法

- Tension Hunting → What Changed → Boundary Probing → Cross-Domain Transfer → Composition/Decomposition → Abstraction Ladder 等

**Phase 2 — 收敛：** 按 5 维过滤器缩减至 3-5 个强想法

| 过滤器     | 判定标准      |
| ------- | --------- |
| 两句话测试   | 能否两句话说清楚？ |
| 问题优先验证  | 是否解决真问题？  |
| 简洁性测试   | 方案是否足够简单？ |
| 利益相关者检查 | 对谁有价值？    |
| 可行性     | 2 周内能验证？  |

**Phase 3 — 精炼：** Top 1-3 方向各给出：

- 两句话 Pitch
- 核心张力/矛盾
- 3 个具体验证实验方案
- 最强反驳预案
- 2 周 Pilot 定义

**快速决策入口：**

| 你的情况       | 推荐框架                                  |
| ---------- | ------------------------------------- |
| 不知道做什么领域   | Tension Hunting → What Changed        |
| 有模糊方向无具体想法 | Abstraction Ladder → Failure Analysis |
| 有想法不确定好坏   | Explain-It Test → Simplicity Test     |

**产出：** 1-3 个带验证方案的研究方向

**使用示例：**

```
/brainstorming-research-ideas

我从 creative-thinking 阶段得到了以下创意：
1. 用程序验证思路约束 LLM 的推理路径
2. 将博弈论中的策略搜索迁移到数学推理
3. ...
请帮我收敛到最有潜力的 1-2 个方向。
```

---

### 阶段 3：结构设计

**Skill：** `/doc-coauthoring`

**目标：** 将确定的研究方向转化为完整的论文大纲和各节核心论点。

**操作步骤：**

**Stage 1 — 信息收集（缩小信息差）：**

- 回答 5 个元问题：文档类型（论文）、目标受众（审稿人/研究社区）、期望影响、格式要求、约束条件
- Info Dumping：倾倒所有背景素材 — 实验结果、代码仓库、相关工作、团队讨论
- Claude 生成 5-10 个澄清问题，逐步补全信息

**Stage 2 — 逐节精炼：**

- 商定论文结构，创建带占位符的骨架
- 针对每个章节（Abstract → Intro → Methods → Experiments → Related Work → Conclusion），执行 6 步循环：
  1. 澄清该节应包含什么
  2. 头脑风暴 5-20 种表达方案
  3. 用户挑选保留/删除/合并
  4. 缺口检查（Gap Check）
  5. 草拟
  6. 迭代精炼（连续 3 次无实质变化则提议简化）

**Stage 3 — 读者测试：**

- 模拟「无上下文读者」，生成 5-10 个读者可能的疑问
- 用新 Agent 或新会话测试文档是否能回答这些问题
- 根据测试结果修补论文大纲

**产出：** 完整论文大纲 + 各节核心论点 + 关键 Figure 描述

**使用示例：**

```
/doc-coauthoring

我要写一篇投稿 NeurIPS 2026 的论文，研究方向是"用程序验证约束 LLM 推理路径"。
我有以下素材：
- 实验代码仓库：/path/to/repo
- 初步实验结果：GSM8K 准确率从 78% 提升到 89%
- 相关工作：已读 20+ 篇论文
请帮我构建完整的论文大纲。
```

---

### 阶段 4：全文撰写

**Skill：** `/20-ml-paper-writing`

**目标：** 基于大纲产出完整的会议格式论文（LaTeX + PDF）。

**操作步骤：**

1. **项目理解（Workflow 0）：** 探索代码仓库，读取 README 和实验结果，确认核心贡献
2. **文献搜索（Workflow 2）：**
   - 通过 Semantic Scholar API 和 arXiv 查找相关论文
   - **绝不臆造引用** — 每条引用都通过 API 程序化验证
   - 无法验证的引用标注 `[CITATION NEEDED]`
   - 生成 BibTeX 文件
3. **论文撰写（Workflow 1）：** 按以下顺序逐步完成：
   - 一句话贡献 → Figure 1 → Abstract → Introduction → Methods → Experiments → Related Work → Limitations → Conference Checklist → 最终审校
4. **LaTeX 编译（Workflow 4）：** 使用目标会议模板编译
5. **反复编译检查**

**支持的会议模板：** NeurIPS / ICML / ICLR / ACL / AAAI / COLM

**关键约束：** AI 引用错误率约 40%，Skill 强制通过 API 验证所有引用，禁止从记忆生成 BibTeX。

**产出：** 7-9 页完整论文（LaTeX 源文件 + PDF）+ 已验证的 .bib 文件 + Conference Checklist

**使用示例：**

```
/20-ml-paper-writing

请基于以下大纲和代码仓库 /path/to/repo 撰写一篇 NeurIPS 2026 格式的完整论文。
大纲见 outline.md，实验结果在 results/ 目录下。
```

---

### 阶段 5：润色优化

**Skill：** `/humanizer`

**目标：** 去除 AI 写作痕迹，注入个人学术风格，使论文读起来自然流畅。

**操作步骤：**

1. **扫描 24 类 AI 写作模式：**

| 类别  | 检测项                                                                             |
| --- | ------------------------------------------------------------------------------- |
| 内容层 | 意义膨胀、过度强调重要性、促销语言、模糊归因、模板化挑战章节                                                  |
| 语法层 | AI 高频词（delve, pivotal, tapestry, landscape, additionally）、系动词规避、负并行结构、三规则、同义词轮换 |
| 风格层 | 破折号过多、加粗泛滥、inline-header 列表、标题大小写、emoji                                         |
| 沟通层 | 聊天机器人痕迹、过度对冲、谄媚语气、填充短语                                                          |

2. **重写问题段落**，保留核心意义和目标语气
3. **注入个性/灵魂：**
   - 有观点，不中立
   - 变化节奏（短句穿插长句）
   - 承认复杂性
   - 具体细节代替泛泛而谈
   - 第一人称视角
4. **自审循环：**
   - 输出初稿 → 自问 "What makes this obviously AI generated?" → 列出剩余 AI 痕迹 → 二次修正 → 输出终稿

**产出：** 自然流畅、有个人风格的论文终稿

**使用示例：**

```
/humanizer

请润色以下论文的 Introduction 和 Related Work 部分，
去除 AI 写作痕迹，保持学术严谨性的同时让文风更自然。
[粘贴论文文本]
```

---

### 阶段 6：投稿适配

**Skill：** `/20-ml-paper-writing`（Workflow 3 — 格式转换）

**目标：** 适配目标会议的格式要求，或在被拒后转投其他会议。

**操作步骤：**

1. 创建目标会议的 LaTeX 模板
2. 仅迁移内容段落（禁止复制 preamble）
3. 调整：
   - 页数限制（如 NeurIPS 9 页 → ICML 8 页）
   - 引用格式（如 numbered → author-year）
   - 附录要求
   - 会议特定的 Checklist
4. 重新编译 LaTeX，检查 camera-ready 要求

**产出：** 投稿就绪的最终版本

**使用示例：**

```
/20-ml-paper-writing

我的论文之前投稿 NeurIPS 被拒，现在要转投 ICML 2026。
请帮我：
1. 转换为 ICML 格式
2. 压缩到 8 页
3. 更新引用格式
LaTeX 源文件在 paper/ 目录下。
```

---

## 辅助 Skill

### /enhance-prompt

**用途：** 在任意阶段优化你给 Claude 的指令，使其更清晰、更具体、更无歧义。

**使用示例：**

```
/enhance-prompt 帮我写一篇关于 LLM 推理的论文
```

Claude 会返回优化后的 prompt，你可以用优化版本获得更好的结果。

---

## 环境依赖

### 引用验证（阶段 4 必需）

```bash
pip install semanticscholar habanero requests
```

### 文献搜索增强（可选，推荐）

```bash
# 添加 Exa MCP Server 以增强文献搜索能力
claude mcp add exa -- npx -y mcp-remote "https://mcp.exa.ai/mcp"
```

### Skills 安装

确保以下 6 个 Skills 已安装到 Claude Code：

```bash
# 查看已安装的 Skills
# 在 Claude Code 中输入: list all available SKILLs please

# 如果缺少 Skill，从 skills 仓库安装
git clone --recurse-submodules https://github.com/GuDaStudio/skills
cd skills

# Linux / macOS
./install.sh --user --all

# Windows (PowerShell)
.\install.ps1 -User -All
```

---

## 完整工作流示例

以下是一个从零开始的完整论文写作流程示例：

```
# 第 1 天：研究构思
/creative-thinking-for-research
→ 输入研究领域描述，获得 10-20 个创意点

# 第 2 天：方向收敛
/brainstorming-research-ideas
→ 输入创意池，收敛到 1-3 个研究方向，获得验证方案

# 第 3-5 天：实验验证（用户自行完成）

# 第 6 天：结构设计
/doc-coauthoring
→ 输入实验结果和素材，构建完整论文大纲

# 第 7-8 天：全文撰写
/20-ml-paper-writing
→ 输入大纲和代码仓库，产出完整 LaTeX 论文

# 第 9 天：润色优化
/humanizer
→ 逐节润色，去除 AI 痕迹

# 第 10 天：投稿适配
/20-ml-paper-writing
→ 适配目标会议格式，编译最终版本
```

---

## 注意事项

- **引用安全：** 阶段 4 中的所有引用都通过 Semantic Scholar / arXiv API 验证，但仍建议人工复核。
- **阶段可跳过：** 根据你的实际进度，可从任意阶段开始（参见快速入口表）。
- **迭代使用：** 各阶段可反复调用。例如审稿意见返回后，可重新进入阶段 3 调整结构，再进入阶段 4 重写。
- **LaTeX 环境：** 阶段 4 和 6 需要本地安装 LaTeX 发行版（如 TeX Live 或 MiKTeX）以编译 PDF。

