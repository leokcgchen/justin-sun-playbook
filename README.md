# justin-sun-playbook

> **孙宇晨（Justin Sun）当代实用方法论与 100% 实证溯源语录库 Agent Skill**  
> A practical, source-verified AI Agent Skill distilling Justin Sun's 2011–2026 public methodology and 53 verified quotes into actionable modern playbooks across five pillars—with strict anti-hallucination provenance and clear safety guardrails.

---

## 为什么做这个 Skill？（差异化定位）

GitHub 上已有不少围绕孙宇晨的 Skill，但大多偏向**“孙哥/孙割人设扮演”**、**“币圈博弈玩梗”**或**“白描文学写作”**。`justin-sun-playbook` 走的是完全不同的路线：

- **实用方法论顾问，不做玩梗嘴替**：去芜存菁，提炼面向 2026 当下（普通职场人、超级个体、出海与 AI 创业者）可直接落地的决策框架。
- **跨越 15 年的立体演进（2011–2026）**：不仅覆盖早期《这世界既残酷也温柔》《财富自由革命之路》与巴菲特午餐，更系统收录 2024–2026 年他在 Bankless、Forbes、Bloomberg、《晚点在场》、花总《开腔》、金明《黄金时代》、邵艾伦 4 小时对谈、Blue Origin 太空飞行及 2026 香港 Web3 嘉年华上的成熟期思考与 AI 实战（先开图再出兵、本地 Markdown 数据主权、肉身/肌肉银行、AI Agent 基建）。
- **53 条 100% 实证溯源语录库**：每条原话绑定 `references/sources.md` 中的公开来源编号（`S01`–`S28`）与年份，英文原话附中译；零编造、零拼接、彻底剔除网传伪名言。
- **明确的理性边界与安全护栏**：每条方法论同步标注适用前提、时代局限与风险代价；严禁荐币/金融投资建议，严禁虚假背书、违规或擦边营销。
- **精准双触发，不与常用 Skill 打架**：仅在涉及孙宇晨 / Justin Sun / 孙学，或注意力杠杆、事件营销、借势破局、争议公关等高辨识度场景触发，不会误伤日常习惯养成或生活决策类 Skill。

---

## 五大方法论支柱

1. **趋势与借势**：战略选择大于勤奋、增量压倒存量、**“先开图，再出兵”AI 信息差决策法**、基础设施与 AI Agent 视角（`Q01`–`Q11`）。
2. **注意力与个人 IP**：稀缺标签冷启动与去标签、低成本概念符号事件传播（附预算底价纪律）、理性转化反对者、**过度营销刹车红线**（`Q12`–`Q20`）。
3. **极速执行与资源配置**：唯结果交付（反廉价自我感动）、高流动性与“投资×主业”绑定、48 小时最小试错与退出纪律、**本地 Markdown 数据主权 + 肉身/肌肉银行**（`Q21`–`Q36`）。
4. **逆境抗压与公关**：情绪与执行解耦、**危机稳盘三步法（先保客户、慢承诺、抓透明）**、及时认错与周期谦逊、AI 冷静幕僚与人类决策权边界（`Q37`–`Q45`）。
5. **全球化与人脉杠杆**：全球性发现商机、成为顶级圈层的“独特窗口”、“马斯克 + 特朗普 + 巴菲特”多高手模块拼装法、逆周期整合与合规前置（`Q46`–`Q53`）。

---

## 目录结构（渐进式披露）

```text
justin-sun-playbook/
├── SKILL.md                      # 核心指令、精准双触发规则、护栏与标准输出模板（<200 行）
├── references/
│   ├── methodology.md            # 五大支柱 20 条当代可落地原则（含前提、局限与边界）
│   ├── quotes.md                 # 53 条 100% 实证溯源经典语录库（Q01-Q53，中英对照）
│   ├── sources.md                # 2011-2026 演进时间线与 28 组公开来源索引（S01-S28）
│   └── worked-examples.md        # 4 个真实场景标准答复示范（含护栏触发示例）
├── evals/
│   └── cases.json                # 8 组触发边界、防幻觉溯源与安全护栏回归测试用例
├── README.md
└── LICENSE                       # MIT License
```

---

## 安装与使用（Installation）

兼容 **Claude Code**、**Codex**、**Cursor**、**Antigravity**、**OpenClaw** 等支持 Agent Skills（`SKILL.md`）协议的工具。

### 方式一：使用 `skills` CLI 一键安装（推荐）

```bash
npx skills add leokcgchen/justin-sun-playbook
```

### 方式二：手动克隆到个人 Skills 目录

- **Codex / Antigravity / 通用 `.agents` 生态**：
  ```bash
  git clone https://github.com/leokcgchen/justin-sun-playbook.git ~/.agents/skills/justin-sun-playbook
  ```
- **Claude Code**：
  ```bash
  git clone https://github.com/leokcgchen/justin-sun-playbook.git ~/.claude/skills/justin-sun-playbook
  ```
- **Cursor**：
  ```bash
  git clone https://github.com/leokcgchen/justin-sun-playbook.git ~/.cursor/skills/justin-sun-playbook
  ```

### 示例提问

- 「我 28 岁在传统行业做运营，想用孙宇晨的方法论借 AI 做个人 IP 破局，但不敢裸辞，给我一套 14 天落地计划。」
- 「我们做了一个出海 AI 工具，没预算买流量，怎么用注意力杠杆和事件营销低成本出圈？」
- 「产品出故障遭到社区大面积质疑，用争议公关与危机稳盘框架帮我写 24 小时应对方案。」
- 「帮我查一下孙宇晨 2025–2026 年关于 AI 决策、信息差和健康管理有哪些带出处的真实原话。」

---

## English Overview

**`justin-sun-playbook`** is an open-source Agent Skill built for Claude Code, Codex, Cursor, and Antigravity. Unlike persona-parody prompts, it distills 15 years (2011–2026) of Justin Sun's public interviews, podcasts (Bloomberg, Forbes, Bankless, LatePost, etc.), speeches, and 2026 AI workflows into a disciplined five-pillar advisor:

1. **Trends & AI-Era Leverage** (including "explore the map with AI before deploying")
2. **Attention & Personal IP** (with hard budget caps and anti-overhype brakes)
3. **Rapid Execution & Resource Allocation** (local Markdown data sovereignty + physical health as strategic reserves)
4. **Adversity Resilience & Crisis PR** (customer-first stabilization, restrained first-step commitments, transparency)
5. **Globalization & Network Leverage** (global opportunity discovery, "unique window" upward networking)

All **53 quotes (`Q01`–`Q53`)** are strictly verified against **28 public sources (`S01`–`S28`)**, with zero fabricated attributions and built-in guardrails prohibiting financial/crypto investment advice or unethical marketing schemes.

---

## 版权与免责声明

1. **版权合规**：本仓库仅收录原创提炼的方法论框架、公开出处索引以及符合合理引用原则（Fair Use）的短句原话，**不包含**任何受版权保护的图书全文或付费音频课程逐字稿。
2. **免责声明**：本仓库仅供个人成长、商业思维研究与 AI Agent Skill 工程实践交流，不构成任何金融投资、法律、税务或医疗建议；本项目为社区开源研究项目，与孙宇晨本人、波场（TRON）或任何关联机构无官方隶属关系。

## License

MIT License. See [LICENSE](LICENSE).
