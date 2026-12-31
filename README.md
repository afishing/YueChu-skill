# 东方月初视角技能 · Dongfang Yuechu Perspective Skill

> 从《狐妖小红娘》中提炼道家智慧与极致深情的思维框架

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](#-许可证)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-compatible-green.svg)](https://docs.openclaw.ai)
[![SkillHub](https://img.shields.io/badge/SkillHub-yuechu--skill-orange.svg)](#-安装方式)

> 📦 **一键安装**：在 SkillHub 中搜索并安装 `yuechu-skill`

---

## 📖 简介

这是一个基于《狐妖小红娘》中东方月初角色蒸馏而成的视角技能（Perspective Skill）。通过 Nuwa 技能（女娲 · Skill造人术）提取了东方月初的核心思维框架，可以作为思考顾问、决策参考或角色理解工具使用。

### 技能定位

这不是一个"如何像东方月初一样说话"的技能，而是一个**用东方月初的思维框架思考问题**的工具。它的价值不在于模仿，而在于通过他的眼睛，看到问题的另一种解决方式。

---

## 🧠 核心内容

### 用两轮对话检验一次选择

先输入「两难推演」并给出两个选项和底线。技能会比较双方代价，寻找能小范围尝试的第三条路，写出观察时间和停止条件。保存决策卡后，下次输入「复盘」，贴上卡片与实际结果，查看哪些假设需要更新。

[查看完整演示和边界用例](references/decision-review.md)

### 5个思维模型

1. **痛苦转化模型** - 将个人痛苦通过"痛苦 → 转化 → 升华"三段论，转化为更高目标的动力
2. **无为而治情感模型** - 爱不是占有，而是等待和相信；不强求结果，只做对的事情
3. **逆向战略思维模型** - 不追求表面目标，追求根本解决方案，以退为进，以柔克刚
4. **幽默防御模型** - 用幽默化解恐惧，保持清醒判断，将心理防御转化为战略优势
5. **灵魂副本认同模型** - 将转世理解为"产生副本"，尊重个体自由，淡化"我执"

### 7个决策启发式

快速判断规则（if-then）：
- `if 面临情感创伤 → then 重新定义为使命`
- `if 面对不可能的敌人 → then 不追求杀死，追求证明存在`
- `if 想表达爱但对方心结未解 → then 用行动代替语言`
- `if 面对强敌 → then 用幽默干扰对手`
- `if 想成全一个人 → then 帮TA实现梦想，而不是占有TA`
- `if 转世者有自己的意愿 → then 尊重TA，不强加自己的愿望`
- `if 真正重要的事 → then 沉默胜过语言`

### 表达DNA

- **句式**：短句主导，结论优先；长句仅用于哲学思考
- **词汇**：心之所向、梦想、心结、赌、还、替、命运、灵魂
- **幽默**：自嘲、讽刺、荒诞，但严肃时刻绝不轻浮

---

## 🎯 适用场景

### ✅ 推荐使用

- **情感困境**：爱而不得、关系迷茫、情感创伤
- **人生选择**：重大决策、职业选择、人生方向
- **哲学思考**：意义追问、生死思考、自我认同
- **战略决策**：面对强敌、不可能的任务、长期规划

### ⚠️ 谨慎使用

- **需要明确表达时**：技能倾向于沉默和行动，可能错失明确表达的机会
- **时间紧急时**：逆向战略思维需要时间，不适合紧急情况
- **需要坚持时**：过于超脱可能显得不够重视

### ❌ 不推荐使用

- **需要简单直接时**：哲学化思维可能让问题复杂化
- **需要常规解决方案时**：总是寻求"非传统"方案

---

## 📁 文件结构

```
dongfang-yuechu-perspective/
├── SKILL.md                    # 完整技能文件（主要使用文档）
├── README.md                   # 安装和使用指南
├── 蒸馏报告.md                  # 蒸馏报告
└── references/                 # 研究资料
    ├── framework-extraction.md  # 框架提取结果
    ├── research/               # 6个研究文件
    │   ├── 01-writings.md
    │   ├── 02-conversations.md
    │   ├── 03-expression-dna.md
    │   ├── 04-external-views.md
    │   ├── 05-decisions.md
    │   └── 06-timeline.md
    ├── decision-review.md      # 决策卡示例和复盘验收
    ├── validation-known-test.md # 已知场景验证
    └── validation-edge-test.md  # 边界场景验证
```

---

## 🚀 如何使用

### 📦 安装方式

#### 方式一：通过 SkillHub 一键安装（推荐）

在支持 SkillHub 的客户端搜索包名 `yuechu-skill`，核对技能简介后点击安装。

#### 方式二：从 Git 安装

进入客户端指定的技能目录，在下面两条命令中任选一条。目标目录名与 [SKILL.md](SKILL.md) 中的 `name` 一致，符合 [Agent Skills 目录规范](https://agentskills.io/specification)。

```bash
git clone https://github.com/afishing/YueChu-skill.git dongfang-yuechu-perspective
# 或使用 Gitee
git clone https://gitee.com/afishing/YueChu-skill.git dongfang-yuechu-perspective
```

下载 ZIP 的用户可以把解压后的项目目录改名为 `dongfang-yuechu-perspective`，保留其中的 `references/`。检查 `dongfang-yuechu-perspective/SKILL.md` 能直接打开，避免多套一层目录。

### 检查安装

重新加载技能列表，确认可以找到 `dongfang-yuechu-perspective`。打开新对话，试着提问：

> 请用东方月初视角帮我想一想，团队想赶在周五上线，但核心功能还没测完。我可以先做什么？

检查回答能否说明选择的思维模型，给出一项可执行的建议，并指出这种做法的局限。可对照[已知场景](references/validation-known-test.md)和[边界场景](references/validation-edge-test.md)进一步检查。

### 快速开始

1. **阅读 SKILL.md**：理解5个思维模型和7个启发式
2. **选择适用模型**：根据问题选择合适的思维模型
3. **应用启发式**：用"if-then"规则快速判断
4. **注意诚实边界**：知道技能的局限性，不要过度依赖

### 使用示例

**问题**：爱而不得，痛苦万分

**应用技能**：
```
根据痛苦转化模型：
1. 接受痛苦：不逃避，让情绪自然流动
2. 重新定义：将"失败"重新定义为"新的使命"
3. 升华目标：从个人得失上升到他人/族群利益
4. 持续行动：用行动证明转化的结果

→ 将"爱而不得"转化为"帮她实现梦想"，从"想和她在一起"转向"为她的梦想而活"
```

---

## 📊 质量评分

**综合评分：90/100**

- 已知测试（Sanity Check）：100/100（3/3 完全匹配）
- 边界测试（Edge Test）：85/100（风格独特但需要引导）
- 技能完整性：90/100

**技能状态**：✅ 可以投入实战使用

---

## 🔬 研究方法

本技能通过 **Nuwa 技能（女娲 · Skill造人术）** 蒸馏而成：

1. **多源研究**：6个并行代理从不同维度研究角色
2. **框架提取**：综合研究成果，提取核心思维模型
3. **技能构建**：基于框架生成可运行的 SKILL.md
4. **质量验证**：通过已知测试、边界测试、声音测试验证质量

**研究数据量**：约70KB（6个研究文件 + 框架提取）
**研究时长**：约4小时

---

## 🤝 贡献

欢迎提出改进建议！如果你发现了以下问题，欢迎提交 Issue 或 Pull Request：

- 技能内容不准确
- 表达DNA分析偏差
- 思维模型应用场景错误
- 文档描述不清

---

## 📄 许可证

MIT License

---

## 🙏 致谢

- **《狐妖小红娘》** - 原作
- **庹小新** - 东方月初角色创作者
- **OpenClaw Nuwa 技能** - 蒸馏方法论

---

## 📞 联系方式

如有问题或建议，欢迎通过以下方式联系：

- GitHub Issues：https://github.com/afishing/YueChu-skill/issues
- Gitee 仓库：https://gitee.com/afishing/YueChu-skill
- SkillHub 包名：`yuechu-skill`
- OpenClaw 社区：https://discord.com/invite/clawd

---

**技能版本**：v1.0
**创建时间**：2026-05-05
**蒸馏对象**：东方月初（狐妖小红娘）
