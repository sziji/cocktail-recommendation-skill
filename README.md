# 🍸 Cocktail Recommendation Skill

**A personal home bartender workflow for AI agents.** Get a daily cocktail you can actually make from what you already own, learn from your tastes, and optionally discover the story behind the drink.

[简体中文文档](README.zh-CN.md) · [Skill instructions](SKILL.md) · [State & scenarios](references/state-and-examples.md) · [TODO roadmap](TODO.md)

## What it does

- **Build your bar from real inputs:** cabinet/fridge photos, a written list, or shopping-order screenshots; recognize visible products, resolve uncertainty, and confirm availability.
- **One recipe per day or on demand:** classic, modern, house riffs, low-ABV or alcohol-free; use your actual inventory, preferably with zero extra ingredients and at most two by default.
- **Home-friendly substitutions:** use compatible brands you own, not a shopping list of branded spirits. Label substantial recipe changes as riffs.
- **Practical recipes:** Chinese/English names, precise mL, glassware, ice, method, steps, flavor, strength, missing ingredients and source.
- **Private feedback loop:** a recommendation is not a drink made; no reply means no confirmed preparation and no stock deduction. Learn from actual feedback, rotate styles, and allow repeats.
- **Optional Cocktail Story:** discover documented origin, name, culture or technique, with source links and uncertainty when history is disputed.
- **中文 / English / bilingual:** onboarding, preferences, recipes, feedback and stories follow your language.

## Quick start

1. Give your AI assistant this repository URL or upload the skill files.
2. Say: “Use this cocktail skill. Set up my home bar.”
3. Send photos, a list of ingredients, or order screenshots. Confirm what the assistant recognized.
4. Choose your language, optional stories, and whether you want a daily reminder (suggested 15:00 local time).
5. Ask “What cocktail can I make today?” or let your authorized scheduled task run. Give feedback only if you want to.

The skill's core workflow is self-contained in [SKILL.md](SKILL.md). The [ingredient taxonomy](references/ingredient-taxonomy.md) guides grouped onboarding and recipe matching. The [reference](references/state-and-examples.md) supplies a portable private-state model and scenario checklist. No backend or API key is required by the skill itself.

## Installation & compatibility

The project follows the [Agent Skills open format](https://agentskills.io/home). It describes a portable behavior, not a standalone app or scheduler.

| Host | How to use |
|---|---|
| ChatGPT / GPT Dots | Send the repository link or upload `SKILL.md` and its reference; ask the Dot to load it and initialize a private inventory. Where [ChatGPT Skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) are available, upload the skill folder/ZIP. For proactive delivery ask the Dot to set up a daily task in your timezone, and verify it is scheduled. |
| Claude Duet (Anthropic) | Share this repository or the Skill files in a private Duet conversation and ask it to initialize the home bar. Duet supports [scheduled tasks](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet); ask it to schedule the recommendation in your timezone and verify the task. Native import for this specific skill has not been tested. |
| Claude / Claude Code | With Claude Code, clone the folder under `~/.claude/skills/cocktail-recommendation-skill`, and invoke `/cocktail-recommendation-skill`; see [Claude Code skills](https://code.claude.com/docs/en/skills). On Claude products with skill upload, upload the skill package. |
| Muse | Supply the Markdown files as skill instructions or agent knowledge if supported; otherwise attach/paste `SKILL.md` in a personal conversation and invoke manually. |
| Grokbot / Grok-based agents | Supply the same Markdown files in the host's skill/instruction feature if available, or attach/paste `SKILL.md` in chat. For proactive recommendations use that host's supported scheduling feature, if any. |
| Other agents (including Codex) | Install the folder using the host's Agent Skills mechanism, or load the Markdown directly as instructions. |

For Claude Code:
```bash
git clone https://github.com/sziji/cocktail-recommendation-skill.git ~/.claude/skills/cocktail-recommendation-skill
```

For Codex or other Agent Skills clients, place this folder in the client's documented skills directory and select the skill. Do not treat a Git clone as installing a scheduler. Chat-only hosts can use the full instructions on demand. Vision, durable memory, scheduled messages and web research depend on the host's actual capabilities and permissions; Muse/Grokbot native skill import and scheduled execution are not asserted or tested here. The assistant should state any unavailable capability and offer a manual equivalent, not promise it has scheduled or stored something when it hasn't.

## Example interaction

```text
You: I have gin, Campari, Cointreau, lemon, simple syrup, ice and a coupe.
Assistant: I'll confirm your bar. Is this the current stock? Would you like
daily suggestions, and should I include a short cocktail story?
You: Yes, daily at 3 pm local time, stories on.
Assistant: [Confirms schedule if supported, saves inventory privately.]
You: Recommend one for today.
Assistant: Jasmine / 茉莉花 — verified recipe, quantities, glass,
ice, method, taste, strength, any missing ingredients, source and history.
You: I made it; too tart.
Assistant: [Records made + feedback, adapts future recommendations.]
```

## Privacy and responsible use

Your bar, receipts, preferences and tasting log belong in private user-scoped state, never in this public repository. No automatic purchases or forced consumption. Skip a day without consequence. Use only ingredients suitable for you and check perishables. Drink responsibly; nonalcoholic recipes are equally supported.

## Repository layout

```text
cocktail-recommendation-skill/
├── SKILL.md                     # Agent Skills entry point
├── references/
│   ├── ingredient-taxonomy.md   # Bilingual ingredient groups and recipe roles
│   └── state-and-examples.md     # Portable state and test scenarios
├── TODO.md                       # Planned features
├── README.md                     # English quick start
└── README.zh-CN.md               # 中文说明
```

This repository is an independent workflow, not an official integration or endorsement by any platform.
