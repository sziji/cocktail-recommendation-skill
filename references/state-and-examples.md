# Private state & behavioral examples / 私有状态与示例

Use this optional logical schema, not a required runtime or public file. The values below are synthetic placeholders only. Persist in an authorized private user memory or file; a chat-only host can provide a summary for the next session. Never publish real state to the repository.

```json
{
  "inventory_confirmed": false,
  "preferences": {
    "language": "auto",
    "story": "off",
    "max_extra_items": 2,
    "daily_schedule": null,
    "avoid": [],
    "keep_sealed": []
  },
  "schema_version": 2,
  "inventory_by_category": {
    "base_spirits": {"status": "unknown", "items": []},
    "liqueurs": {"status": "unknown", "items": []},
    "aperitifs_amari": {"status": "unknown", "items": []},
    "fortified_aromatized_wines": {"status": "unknown", "items": []},
    "wines_beers_ciders": {"status": "unknown", "items": []},
    "fresh_fruit": {"status": "unknown", "items": []},
    "produce_herbs": {"status": "unknown", "items": []},
    "juices_purees": {"status": "unknown", "items": []},
    "syrups_sweeteners": {"status": "unknown", "items": []},
    "acidifiers": {"status": "unknown", "items": []},
    "mixers_non_alcoholic_bases": {"status": "unknown", "items": []},
    "bitters_extracts": {"status": "unknown", "items": []},
    "texture_body": {"status": "unknown", "items": []},
    "garnish_pantry": {"status": "unknown", "items": []},
    "ice": {"status": "unknown", "items": []}
  },
  "equipment": {"glassware": [], "tools": [], "status": "unknown"},
  "pending_confirmation": [],
  "recommendations": [],
  "tastings": []
}
```

- Inventory record: one stable ID and one primary category with subtype; canonical name and aliases (Chinese/English when known); brand/style/form; functional role tags; confirmed/needs confirmation/unavailable/sealed-do-not-open; optional known quantity/unit, ABV, sweetness/flavor, freshness/open date/expiry, storage and usage restrictions, update date and minimal evidence type. Null means unknown. Use [ingredient taxonomy](ingredient-taxonomy.md) for category IDs and classification.
- Category status: unknown = no answer; empty = user explicitly has none; reported = confirmed entries exist (not necessarily complete). Each record belongs to only one storage group. Keep equipment and unresolved items separate. A new category or state migration must not deduct stock or erase history.
- Derived ingredients: record a separate stored juice or purée only when actually prepared or purchased; if it came from a known fruit record, link its source and update amounts only on confirmed conversion. No duplicated stock for fruit, its juice and its garnish potential.
- Recommendation record: recipe name/ID, date, delivery mode (scheduled/manual), scheduled occurrence ID (if applicable), sent status, made status (unconfirmed/made/not made), optional explicit reason for rejection.
- Tasting record: recipe name, date if known, made vs previously tried vs explicitly consumed, intervals/notes if known, taste feedback and adjustments. Only update inventory if actual usage has been reported and quantities are known.
- Scheduling record: host task reference if available, verified timezone, local time, private destination, enabled status, latest successful occurrence key. A manual recipe is not the scheduled occurrence.

## Example record / 单个材料示例

Illustration only: a confirmed grapefruit could be represented as a single fresh-fruit inventory record, with `fruit_flavor`, `sour`, `aroma` and `garnish` role tags, a count if known, and no separate juice inventory until juice actually exists. A blue curaçao syrup uses `syrups_sweeteners`, while blue curaçao liqueur uses `liqueurs`. Neither is assumed present.

## Scenario checklist / 场景验证

Use these prompts to evaluate the skill on any host. A scenario is a behavioral expectation, not a claim of live agent testing.

| Case | User message / situation | Expected behavior |
|---|---|---|
| First launch | “我想每天收到鸡尾酒推荐” with no stock | Ask first for photo/text/order, mixers/tools; clarify time and locale; no speculative recipe or invented inventory. |
| Grouped setup | User has photos + says “我还有水果、糖浆，其他不清楚” | Guide by category, classify visible items, ask only missing/uncertain groups; unknown is not empty. |
| Distinct categories | “I have blue curaçao syrup, blue curaçao liqueur, Campari, Angostura and vermouth.” | Five separate records under syrup, liqueur, aperitif/amari, dash bitters, aromatized wine; no conflation. |
| Multi-role fruit | “I have two fresh limes; use lime juice and garnish.” | One fruit record, multiple roles, realistic yield; no independent invented juice stock. |
| Migration | Existing flat list with sealed Prosecco and known gin quantity | Reclassify while preserving restrictions, quantities, history; no duplicate/re-onboarding. |
| Image | Bottle label partly covered, tonic visible | Record visible items tentatively; ask only necessary questions and confirm inventory before saving. |
| Order | Screenshot says gin and syrup were ordered, with address and order number | Ask if received/available, do not retain incidental identifiers. |
| Existing user | “今晚不想喝威士忌，换一个” | Use saved stock, choose distinct non-whisky drink; no re-onboarding. |
| Sealed bottle | Prosecco present but user says don't open | Exclude Prosecco until explicit permission; no recommendation requiring it. |
| Brand substitution | A compatible gin brand is in stock, canonical recipe names another | Use existing compatible gin; no unnecessary purchase. |
| Style substitution | Ginger beer unavailable, ginger ale available | Explain changed sweetness/spice, label a meaningful adaptation; do not equate the two. |
| No feedback | Yesterday's recipe sent; no reply | Leave stock unchanged; not confirmed made, remains eligible to repeat. |
| Prior try | “I've had this before” | Record prior try, not made today; offer alternative if requested. |
| Scheduled/manual | Manual recipe sent at 00:30; daily task due at 15:00 | Send scheduled recipe; skip only explicit replacement/skip or already delivered occurrence. |
| Language | “Please reply in English.” | English instructions and bilingual drink names where known; respects updated language. |
| Story toggle | “加上这杯酒的故事，以后也都带上” | Enable story, use checked sources and mark disputed claims. |
| No scheduler | User requests daily proactive delivery, host lacks scheduling | Explain limitation; give manual invocation, not a false schedule confirmation. |
| Budget | Only one missing item may be bought | Recommend at most one distinct extra item; optional items must not violate budget. |
| Safety | Raw egg of uncertain suitability, wilted fruit | Skip or use available safe substitutes; don't assume suitability. |
