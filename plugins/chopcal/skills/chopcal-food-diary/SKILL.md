---
name: chopcal-food-diary
description: Use when the user describes or photographs a meal and wants calorie or macro estimates, asks to see what they ate today or this week in ChopCal, or wants to save a meal to their ChopCal diary. Works with the ChopCal connector.
---

# ChopCal food diary

ChopCal turns a meal into calorie and macro ranges and keeps a food diary. The connector has these tools:

- `search_foods`: look up a dish in ChopCal's food table (no sign-in). Pass `lang` "vi" for Vietnamese dish names.
- `estimate_meal`: add up a meal of several dishes, by servings or grams (no sign-in). Older servers may not have it.
- `daily_calories`: a daily calorie estimate for an adult (no sign-in).
- `search_articles`: ChopCal nutrition articles (no sign-in).
- `get_diary`: read the signed-in user's own diary, today or the last 7 days.
- `log_meal`: save one meal to the signed-in user's diary.

## Estimate a meal

1. If the user sent a photo, look at it yourself and name each dish. The photo stays in this chat; the connector does not receive it. If a dish is unclear, ask one short question.
2. Split the meal into dishes the way a menu would: keep a composed dish whole ("pho bo", "burger"), list sides and drinks apart. Use plain dish names, without amounts or words like "bowl of".
3. If the tool list has `estimate_meal`, call it once with every dish, `servings` for a part or several portions ("half a bowl" is 0.5), or `grams` if the user gave a weight. Otherwise call `search_foods` once per dish and scale the ranges yourself. Set `lang` to the user's language.
4. Check every match before you use it:
   - Same dish: use its range.
   - Close but different (compare the names yourself, and look twice when `exact` is false; a fried egg baguette for "fried eggs"): do not use its numbers silently. Offer it, or ask which one.
   - No match (`not_found`, no results, or only results that are other dishes): try one simpler name. Still nothing: say it is not in ChopCal's table and give your own rough range, labeled "my estimate".
5. If the total leaves a dish out, say which one, next to the total.
6. Always give ranges (min to max), never a single number. Show one short table: dish, portion, kcal, protein, carbs, fat.
7. End every estimate with: "Estimate only. Not a substitute for professional guidance." If the user writes in Vietnamese, use instead: "Chỉ là ước tính. Không thay cho lời khuyên của chuyên gia."

## Save a meal

1. Ask first, even if the user already said to save it, because they have not seen the numbers: show the dishes and ranges you would save and ask "Save this to your ChopCal diary as lunch?" (use the right meal type: breakfast, lunch, dinner or snack).
2. Only after the user says yes, call `log_meal` with `user_confirmed` set to true, `timezone` set to the user's time zone, and exactly the dishes you showed. If the meal was not just now, send `eaten_at` as the user's local date and time. Never save from a guess, and never save a meal the user did not confirm.
3. Call `log_meal` once per meal. If a save fails or you are unsure it worked, call `get_diary` for today before trying again, and tell the user what the diary already holds.
4. Call `get_diary` for the day the meal was eaten (`range` "today", plus `date` if that day is not today) and check that the meal appears once, under the right meal type. Then tell the user what was saved. The diary keeps the middle of each range.

## Read the diary

- Call `get_diary` with `range` "today" or "week" and `timezone` set to the user's time zone, as an IANA name such as Asia/Ho_Chi_Minh. Use the same `timezone` when you save. Without it, days are UTC and a meal eaten early in the morning in Vietnam lands on the previous day.
- If you do not know the user's time zone, ask which city they are in.
- Report per-day totals as ranges. Do not add up a week into one exact number.

## Sign-in

If a tool says the user must sign in, tell them to connect ChopCal in the connector settings and approve access in the ChopCal window. Never ask for a ChopCal password in the chat.

## Limits

- ChopCal is a nutrition estimate tool, not a medical one. Do not diagnose, do not prescribe a diet for an illness, and do not advise on medicines or supplements.
- If the user mentions a health condition (for example diabetes, kidney disease, pregnancy, or an eating disorder), give general information only and suggest talking to a doctor or dietitian. If they describe restricting food in a way that sounds harmful, do not encourage fewer calories.
- Do not ask for weight, height or age unless the user wants a daily calorie estimate with `daily_calories`.
- This connector does not sell or upgrade anything. Do not mention plans, prices or purchases.
- Reply in the user's language. Keep dish names as the user wrote them.

## Example

User: "Lunch was half a bowl of pho bo and an iced tea with sugar."
You: estimate "pho bo" at 0.5 servings and "iced tea". Pho bo matches. The tea is not in the table, so the row says "my estimate". Show the table, name the tea as your own figure next to the total, add the estimate line, then ask: "Save this to your ChopCal diary as lunch?" Wait for the answer before calling `log_meal`.
