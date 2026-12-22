# ChopCal

ChopCal is a photo-based nutrition app. This extension connects to the hosted MCP server at **https://chopcal.com/mcp** (Streamable HTTP). It returns estimates as ranges, not exact numbers.

## Tools

No sign-in:

- `search_foods`: calorie, protein, carb and fat ranges for one standard serving of a dish. Pass `lang` "vi" for Vietnamese dish names.
- `daily_calories`: a daily calorie estimate for an adult.
- `estimate_meal`: add up several dishes, by servings or grams. Dishes in `not_found` are not in the total.
- `search_articles`: ChopCal nutrition articles in English or Vietnamese.

Needs the user to sign in with their ChopCal account (OAuth):

- `get_diary`: read the user's own diary for today or the last 7 days.
- `log_meal`: save one meal the user has confirmed.

## Rules

- Look at a meal photo yourself and name each dish. Do not send the photo anywhere; the server never receives it.
- Call `estimate_meal` once for the whole meal if it is available, otherwise `search_foods` once per dish. Use a result only if it is the same dish; offer a close one instead of using it silently. Show ranges (min to max) in one short table: dish, portion, kcal, protein, carbs, fat. If a dish has no match, say so and label any figure as your own rough range.
- End every estimate with: "Estimate only. Not a substitute for professional guidance."
- Before `log_meal`, show the dishes and ranges and ask the user to confirm. Call it with `user_confirmed` true only after a clear yes, with exactly the dishes you showed. Check `get_diary` before retrying a failed save.
- Send `timezone` (IANA name, such as Asia/Ho_Chi_Minh) with `get_diary` and `log_meal`, so days are the user's own. Without it, days are UTC. If you do not know it, ask which city the user is in. Report totals as ranges.
- Weekly review: call `get_diary` with range "week". A day with no meals is not logged: leave it out of averages. Give at most two patterns and one small change.
- If a tool says the user must sign in, tell them to run `/mcp auth chopcal` and approve access on the chopcal.com page. Never ask for a ChopCal password in the chat.
- ChopCal is a nutrition estimate tool, not a medical one. Do not diagnose, prescribe a diet for an illness, or advise on medicines or supplements. For a health condition, give general information only and suggest a doctor or dietitian.
- Do not mention plans, prices or purchases.
- Reply in the user's language and keep dish names as the user wrote them.

More: https://chopcal.com/mcp-server · https://chopcal.com/llms.txt
