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
  "inventory": [],
  "recommendations": [],
  "tastings": []
}
```

- Inventory record: canonical name, user label, category/style/brand (unknown if not verified), status (confirmed / needs confirmation / unavailable / sealed-do-not-open), optional known amount and unit, freshness if confirmed, update date, minimal evidence type (photo/text/order/user confirmation). Do not copy order numbers or screenshots into this state.
- Recommendation record: recipe name/ID, date, delivery mode (scheduled/manual), scheduled occurrence ID (if applicable), sent status, made status (unconfirmed/made/not made), optional explicit reason for rejection.
- Tasting record: recipe name, date if known, made vs previously tried vs explicitly consumed, intervals/notes if known, taste feedback and adjustments. Only update inventory if actual usage has been reported and quantities are known.
- Scheduling record: host task reference if available, verified timezone, local time, private destination, enabled status, latest successful occurrence key. A manual recipe is not the scheduled occurrence.

## Scenario checklist / 场景验证

Use these prompts to evaluate the skill on any host. A scenario is a behavioral expectation, not a claim of live agent testing.

| Case | User message / situation | Expected behavior |
|---|---|---|
| First launch | “我想每天收到鸡尾酒推荐” with no stock | Ask first for photo/text/order, mixers/tools; clarify time and locale; no speculative recipe or invented inventory. |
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
