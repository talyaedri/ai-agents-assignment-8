# What’s for Dinner? | Memory design

The family comes from trusted runtime context. Conversation checkpoints use a composite family and thread ID. A new conversation starts with no chat history but can read the same family’s Store. Dates are relative to the supplied day.

## Household restrictions
- Example: Adam is allergic to nuts. Tom dislikes mushrooms.
- Namespace `(family_id, "rules")`. Key `person|kind|ingredient` in normalized lowercase. Value holds `person`, `kind` (allergy, dislike or diet) and `ingredient`. A diet can exclude several ingredients, one record each.
- The model extracts explicit ongoing restrictions. A write tool applies them before any lookup, so Adam’s allergy matters even on the first turn. Repeating a rule overwrites the same key.
- The recipe tool reads all current rules every time. The allergy and review tools also read them. Both dislikes and allergies exclude matching recipes, but the answer identifies which restrictions are allergies.
- Delete only the exact rule explicitly withdrawn. For this exercise a definite report of medical clearance is sufficient for an allergy. “May outgrow it” is insufficient. In a deployed product I would require a separate confirmation before removing an allergy.

## Dinner history
- Example: Tomato Pasta eaten on March 1. Namespace `(family_id, "dinners")`, key `YYYY-MM-DD`, value `{date, dishes}` with a list of canonical recipe names or reported outside dishes such as pizza.
- The model identifies a confirmed dinner and its day offset. The write tool calculates the date, then upserts the complete dinner for that day. A correction replaces that evening only. The same dish on different dates creates separate records. This assumes one dinner per household per day.
- The recipe tool fetches seven exact keys for ages 0–6. A dish becomes eligible at age 7. History reads the previous seven complete dates, excluding today. This stays bounded even after 300 dinners. Full review paginates through the Store.
- No end-of-chat reflection. Immediate writes work even if the user closes the session. Repeated meals alone do not prove a preference.

## What stays out of long-term memory
“I’m exhausted” is a passing mood. “Ten minutes today” is a time budget. “My vegan sister is visiting tonight” applies to that meal only. “Maybe we’ll make an omelette” is a plan. Ages and household size do not affect filtering in this catalog. These statements can remain in conversation checkpoints.

## Rejected alternative
A single rolling summary could conflate suggestions with dinners and leave stale allergy statements after a correction. Random IDs for rules would also make duplicate removal unreliable. Exact keys let the code update one fact and check the week without semantic search.

## Revision after T4
The first live run wrote the visiting sister's diet to four household keys. I kept the schema and added a check between interpretation and saving. When the message describes a visit, the code moves diet constraints into the current request and expands vegan restrictions into the catalog's four animal-product tags. This heuristic can misclassify a permanent diet change mentioned alongside a visit. A production version should ask which person each change applies to when the scope is ambiguous.

A second issue was visible only in the conversation checkpoint. The model included “sister” among excluded ingredients, so the recipe tool declined to suggest anything despite a correct Store. I specified ingredient-only output and filtered visitor labels before applying the recipe rules.

## Revision after T7
A history question produced invented dinner entries in an early run, including an overwrite of March 1. I separated retrieval from extraction. Common standalone questions bypass the model, and every history, allergy or review plan has its writes removed before the save node. For mixed requests, a lookup takes precedence over recording new facts. A user can report a correction in a separate message.
