# Ingredient taxonomy / 鸡尾酒材料分类

This inventory convention separates **what an ingredient is** (one primary storage category + subtype) from **what it does in a cocktail** (one or more functional roles). It is a practical professional-inspired classification for home bartending, not an official universal IBA taxonomy. Not every drink needs every role.

Reference inspiration: [Difford's cocktail ingredients guide](https://www.diffordsguide.com/beer-wine-spirits/category/999/cocktail-ingredients), [sour cocktail ingredients](https://www.diffordsguide.com/g/1133/sour-cocktails/ingredients), and [IBA official cocktails](https://iba-world.com/iba-official-cocktails/). Examples below are illustrations, not default stock or shopping recommendations.

## 1. Stable inventory categories / 主类别

Maintain separate groups with the following stable IDs. Ask for subtypes and products when useful, not every example.

| Primary category ID | 中文 / English | Subtypes & examples (not assumed available) |
|---|---|---|
| `base_spirits` | 基酒 / Base spirits | Gin (dry, Old Tom, etc.); whisky/whiskey (Scotch, bourbon, rye); rum (white, aged, dark); tequila/mezcal; vodka; brandy/cognac; other distilled bases, including flavored spirits that are not liqueurs. |
| `liqueurs` | 利口酒、风味酒 / Liqueurs | Orange/triple sec, berry, herbal, floral, coffee, almond/nut, cream, chocolate and spice liqueurs. Examples: Cointreau, Chambord, Disaronno, blue curaçao liqueur. Record sweetness, ABV and style when known. |
| `aperitifs_amari` | 开胃苦酒与阿玛罗 / Aperitif bitters & amari | Aperol, Campari, amaro, other pourable bitter aperitifs. Distinguish them from concentrated dasher bitters. |
| `fortified_aromatized_wines` | 加强及加香葡萄酒 / Fortified & aromatized wines | Dry/sweet vermouth, quinquina, Lillet-style aromatized wine, sherry, port. Record dry/sweet style, open date and required refrigeration if confirmed. |
| `wines_beers_ciders` | 葡萄酒、气泡酒、啤酒及发酵饮品 / Wines, sparkling wines, beers & ciders | Red/white/rosé wine, Champagne/Prosecco, cider, beer, sake. Record open/sealed status and carbonation. Distinguish alcoholic and alcohol-free versions. |
| `fresh_fruit` | 新鲜水果 / Fresh fruits | Citrus (lime, lemon, orange, grapefruit, kumquat); berries; tropical; orchard and melon fruit. Record fruit form (whole/cut/frozen if relevant), count/weight, freshness, edible peel if known. |
| `produce_herbs` | 蔬菜、香草和鲜香料 / Vegetables, herbs & fresh aromatics | Cucumber, celery, mint, basil, rosemary, fresh ginger, chiles. Record fresh/frozen/dried form when relevant; fresh produce and dried pantry spices are distinct. |
| `juices_purees` | 果汁、果泥与果酱 / Juices, purées & preserves | Citrus/other juice (fresh squeezed vs packaged), fruit purée, nectar, jam, concentrates. Record sweetened vs unsweetened, freshness/open date, concentrate vs ready-to-use. |
| `syrups_sweeteners` | 糖浆与甜味剂 / Syrups & sweeteners | Simple/rich syrup, honey/agave/maple; flavored syrups (grenadine, passion fruit, vanilla, mint, coconut, blue curaçao syrup), orgeat, nonalcoholic cordials, sugar. Record flavor and concentration/ratio if known. |
| `acidifiers` | 酸味调节材料 / Acidifiers | Citric/malic acid solution, verjuice, vinegar, prepared sour mix or shrub (record sugar content if known). Fresh citrus juice remains in juices; whole citrus remains fruit; these can carry an acidity role. |
| `mixers_non_alcoholic_bases` | 兑饮及无酒精基底 / Mixers & nonalcoholic bases | Tonic, soda water, ginger ale, ginger beer, cola, lemonade, tea, coffee, water, alcohol-free spirit alternatives. Record carbonation, sweetening and ginger style; do not treat tonic as plain soda or nonalcoholic spirits as alcoholic equivalents. |
| `bitters_extracts` | 苦精与浓缩风味剂 / Dash bitters & concentrated flavorings | Angostura aromatic bitters, orange, Peychaud's and other bitters; food-grade extracts, aromatic sprays and tinctures intended for culinary use. Record dose form (dash/drop/spray), not as ordinary pourable spirit. |
| `texture_body` | 泡沫与质感材料 / Texture & body | Pasteurized egg white, eggs explicitly suitable for raw use, aquafaba, cocktail foamer, cream, milk, coconut cream/milk, yogurt. Record dietary restrictions, freshness and storage. |
| `garnish_pantry` | 装饰与常温辅料 / Garnishes & pantry seasonings | Cocktail cherries, olives, dehydrated fruit, edible flowers, dried herbs/spices, salt, pepper, chocolate, edible rim decorations. Fresh fruit/herb garnishes stay in their corresponding fresh category. |
| `ice` | 冰与冷却 / Ice & cooling | Cubes, large clear cubes, crushed ice, pebble ice, blocks; note available kinds and whether ice can actually be produced. |

**Equipment is separate from consumables**: shaker, mixing glass, jigger, muddler, strainer, citrus press, blender, bar spoon, glassware (coupe, Nick & Nora, highball/Collins, old-fashioned/rocks, flute etc.). Store in a separate `equipment` map; it is not counted as a missing ingredient. Suggest an alternative technique or available glass instead of requiring a purchase, unless essential.

## 2. Functional roles / 配方角色

Use tags, not duplicate stock entries. One ingredient can have multiple roles and can change role by recipe:

- `base` 基底: principal spirit or nonalcoholic/sparkling base.
- `modifier` 修饰/风味: adds character, complexity, aroma or structure; can be a liqueur, aperitif, wine or other ingredient.
- `sweet` 甜味平衡: syrup, sweet liqueur, sweetened juice etc.
- `sour` 酸味平衡: citrus juice, acids, shrub etc.
- `bitter` 苦味平衡: amaro, red bitter aperitif, tonic, aromatic bitters etc.
- `fruit_flavor` 果香/果肉: fruit, juice, purée or fruit syrup.
- `aroma` 香气/调味: citrus oils, fresh herbs, bitters, spices.
- `lengthen` 延展与气泡: soda, tonic, sparkling wine, tea, juice etc.
- `texture` 质感/泡沫: egg white, cream, aquafaba etc.
- `garnish` 装饰: peel, mint, cherries, edible rims.
- `dilution_chill` 稀释/降温: ice, water and other dilution as appropriate.

A Negroni-like drink may combine base + bitter modifier + aromatized wine, with no separate citrus/syrup. A sour commonly uses base + acid + sweet, optional texture/aroma. A Collins adds a lengthener. These structures guide matching, not a rigid recipe formula. A liqueur can be a base, a wine can supply acidity or carbonation, and whole lime can provide acid, aroma and garnish.

## 3. Grouped first-use interview / 初次建库引导

Use this compact checklist in the user's language. Accept photos, text, order screenshots or any combination before prompting for missing groups. Do not make users retype recognized items. Ask in batches if needed, allow unknown/skip/none, and do not confuse no answer with absence. A partial confirmed stock is valid for a recommendation, with unanswered categories marked unknown.

**中文示例**
1. 基酒：你有哪些金酒、威士忌、朗姆、伏特加、龙舌兰、白兰地或其他基酒？品牌/款式能确认就记。
2. 风味酒：橙味、果味、咖啡、奶油、草本利口酒；开胃苦酒/Amaro；干/甜味美思、雪莉、红酒、起泡酒等分别有哪些？有没有暂不想开封的？
3. 水果与鲜香料：青柠、柠檬、西柚、莓果、热带水果、黄瓜、薄荷等，按实际情况提供；是否新鲜？
4. 果汁、果泥、糖浆：有哪些原汁、浓缩汁、果泥、单糖浆与风味糖浆（如红石榴、椰子、百香果、薄荷）？有蜂蜜、酸味调节剂吗？
5. 兑饮：汤力水、苏打水、姜汁汽水、姜汁啤酒、咖啡、茶、无酒精基底等。
6. 苦精、质感和装饰：Angostura 等苦精、蛋白/起泡剂、奶/椰浆、盐、香料、装饰物、冰的种类。
7. 杯具和工具：有哪些杯型以及摇酒器、量杯、滤冰器、搅拌杯等？

**English example**
1. Base spirits (gin, whisky, rum, vodka, tequila/mezcal, brandy, other).
2. Flavor spirits (liqueurs), bitter aperitifs/amari, vermouth, fortified/aromatized wines, wine/sparkling wine/beer; anything to keep sealed?
3. Fresh fruit and aromatics: citrus, berries, tropical fruit, cucumber, herbs; freshness.
4. Juices/purées, sweeteners, simple and flavored syrups, specialty acids.
5. Mixers and nonalcoholic bases: tonic, soda, ginger ale/beer, tea/coffee.
6. Dash bitters, concentrated flavors, texture/foam, garnishes, pantry spices and ice.
7. Glasses and bar tools.

After each batch, normalize into the groups above and show the user a concise grouped preview with confirmed, uncertain, and not-provided items. Record unknown vs explicitly none; no need for exact quantities unless supplied or relevant to a recipe. Once confirmed, use the inventory without restarting onboarding. For adding a new ingredient later, classify it in the same hierarchy and update its single record.

## 4. Storage and matching invariants / 存储与匹配

- Each distinct product/form has one stable record and primary category with subtype, canonical name, aliases in both languages if known, brand/style, functional-role tags, available status and optionally known ABV, flavor, quantity/unit, freshness/open-date/expiry, storage requirements and restrictions. Unknown fields remain null; no guesswork.
- Maintain group status `unknown`, `empty` (explicitly none), or `reported` (some acknowledged items; not necessarily exhaustive). Track unclassified/uncertain items pending confirmation outside usable stock.
- Do not duplicate quantity across functional roles, aliases or repeated photos/orders. A fresh lime is a source for freshly squeezed juice and peel, not three independent stock records. Only track a separate prepared juice/purée record when it actually exists; if converting, decrement the original only if known and confirmed, and record its relationship. Check realistic yield and freshness before assuming sufficient juice. Packaged juice and fresh fruit are distinct.
- Blue curaçao liqueur and blue curaçao syrup, cream liqueur and cream, coconut cream and coconut syrup, Angostura bitters and Campari, tonic and sparkling water, ginger ale and ginger beer all remain distinct records and types. A same-name ingredient may be alcoholic or nonalcoholic; confirm label where it changes the recipe.
- For recipes, match canonical types/form, usable quantity and role compatibility, not just names; no silent replacement of distinct categories. Use other brands of compatible spirits where appropriate, but identify substantial substitutions as riffs. Prioritize existing compatible materials and fresh produce; list only genuine missing ingredients and never exceed the purchase limit.
- When upgrading an older flat inventory, map known records without losing brand/style, availability, preferences, restrictions, notes, or history. Preserve unknown categories, do not reinterview already known facts; ask only about unresolved items when needed. Never change a user's actual quantities during migration.
