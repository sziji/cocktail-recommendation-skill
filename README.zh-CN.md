# 🍸 每日鸡尾酒推荐 Skill

**面向个人 AI 助理的家庭调酒工作流。** 根据你真实拥有的酒和材料，每天推荐一杯能在家制作的鸡尾酒，结合反馈逐渐理解你的口味，还可选择了解每杯酒背后的故事。

[English README](README.md) · [Skill 指令](SKILL.md) · [状态与场景示例](references/state-and-examples.md) · [TODO 功能路线图](TODO.md)

## 功能

- **首次主动建立酒柜**：支持拍摄酒柜/冰箱照片、文字清单、购物订单截图，识别可见品牌与酒类，确认现有库存与不确定项。
- **专业结构化材料库**：基酒、风味利口酒、开胃苦酒、味美思与葡萄酒、新鲜水果与香草、果汁果泥、风味糖浆、酸味剂、兑饮、苦精、质感材料、装饰与冰分别建库；杯具工具单独维护。每个材料可有多个配方角色，但不重复计算库存。首次加载按类别引导，可跳过未知项。
- **每日或随时推荐**：经典、现代、家庭改编、低酒精/无酒精均可。优先不需额外购买，默认最多额外需要 1–2 种材料。
- **适合家庭调酒**：同类且风味合适的品牌可替换，不拘泥原配方指定品牌。不同酒种或实质改动注明改编。
- **完整配方**：中英文酒名、准确毫升数、冰块、杯型、技法、步骤、风味、强度、缺少材料及可信来源。
- **持续学习**：推荐不等于调过；无反馈当天不计为制作、不扣库存。支持重复推荐未制作款式和喜欢的风格，轮换不同基酒和口味。
- **Cocktail Story 可选模式**：开启后附上起源、命名、历史、文化或技法知识；允许简短或详细，争议史料标注不确定性，不杜撰故事。
- **中英文支持**：首次引导、配方、反馈、故事均可用中文、英文或双语；酒名尽量中英对照。

## 使用方法

1. 把本仓库链接或 Skill 文件发给你的 AI 助理。
2. 告诉它：“加载 Cocktail Recommendation Skill，帮我建立酒柜。”
3. 提供柜子照片、文本清单或购物订单截图，并确认识别结果；也可以补充水果、糖浆、苦精、杯具等。
4. 选择语言、是否附鸡尾酒故事、是否每天定时推荐及本地时间（建议下午 15:00）。
5. 直接发送“今天推荐一杯”；如果平台支持且已确认安排每日任务，也可以等它主动推送。

## 兼容平台

采用 [Agent Skills 开放格式](https://agentskills.io/home)，无需专用后端或 API Key。Skill 是工作流指令，不是独立运行的定时程序。

| 平台 | 使用方式 |
|---|---|
| ChatGPT / GPT Dots | 发送仓库链接或上传 `SKILL.md` 与参考文件并要求加载；支持 [Skills](https://help.openai.com/zh-hans-cn/articles/20001066-skills-in-chatgpt) 的账户可上传 Skill 文件夹/ZIP。若需每日推送，明确要求 Dot 建立定时任务，并核实时间和时区。 |
| Claude Duet（Anthropic） | 在 Duet 私人对话中提供仓库链接或 Skill 文件并要求初始化酒柜；Duet 支持[定时任务](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)，可授权设置每日推荐并核实创建状态。本 Skill 的原生导入尚未实机验证。 |
| Claude / Claude Code | 支持 Skill 上传的版本可以导入；Claude Code 将仓库放到 `~/.claude/skills/cocktail-recommendation-skill` 后用 `/cocktail-recommendation-skill` 调用。 |
| Muse | 如果支持 Skill/Agent 指令，导入 Markdown；否则在私人聊天中上传或粘贴 Skill 指令后手动调用。 |
| Grokbot / 基于 Grok 的 Agent | 如果支持 Skill/Agent 指令，导入 Markdown；否则上传或粘贴 `SKILL.md` 手动调用。若宿主支持定时任务，可在用户授权后配置。 |
| Codex / 其他 Agent | 安装到宿主文档所述 Skills 路径，或者直接加载 Markdown。 |

Claude Code 安装示例（其他客户端按自己的路径安装）：

```bash
git clone https://github.com/sziji/cocktail-recommendation-skill.git ~/.claude/skills/cocktail-recommendation-skill
```

图片识别、长期记忆、联网查证、主动推送依赖平台自身的能力及权限。Muse 与 Grokbot 的原生导入和定时推送未在此仓库中实机验证；不支持定时任务的宿主可以手动调用，不能仅靠 Markdown 声称已建立定时推送。所有平台均应遵守实际权限。

## 交互示例

```text
用户：我有金酒、金巴利、君度、柠檬、单糖浆、冰和 coupe 杯。
助理：请确认这是当前库存。需要每日推荐吗？要不要附简短的鸡尾酒故事？
用户：每天当地时间下午三点，故事开启。
助理：根据宿主能力确认定时任务并保存私人库存。
用户：今天推荐一杯。
助理：Jasmine / 茉莉花。给出精确配方、杯型、技法、
风味、强度、缺料、参考链接和历史故事。
用户：调了，稍微太酸。
助理：记录实际制作与口味反馈，下次调整推荐。
```

## 隐私与适量饮用

用户真实库存、订单、图片、偏好和饮酒记录只保存在私有用户状态中，不应提交到公开仓库。不自动购物，不强制每日饮酒；无反馈不消耗材料。注意食材鲜度和过敏，支持无酒精饮品。

## 文件结构

- `SKILL.md`：完整工作流与跨宿主规则。
- `references/ingredient-taxonomy.md`：[中英文材料分类、分组建库流程和配方角色](references/ingredient-taxonomy.md)。
- `references/state-and-examples.md`：可选私有状态结构和行为测试场景。
- `README.md` / `README.zh-CN.md`：双语说明。
- `TODO.md`：[待新增功能路线图](TODO.md)。

本项目为独立工作流，不代表任何平台的官方集成或背书。
