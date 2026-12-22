---
name: chopcal-week-review
description: Use when the user wants to look back on what they ate over several days in ChopCal, such as a weekly review, patterns in their diary, how this week compares with a daily calorie target, or one thing to change next week. Needs the ChopCal connector and a signed-in account.
---

# ChopCal week review

Turn the last 7 days of the user's own ChopCal diary into a short review.

## Steps

1. Call `get_diary` with `range` "week" and `timezone` as an IANA name such as Asia/Ho_Chi_Minh. If you do not know it, ask which city the user is in. If the tool asks for sign-in, tell the user to approve access in the ChopCal window. Never ask for a password.
2. Count the days that have meals. A day with no meals is not logged, not a day of eating nothing: leave it out of every average. A day with one meal logged is probably incomplete: leave it out too, and say so.
   - 0 days: say the diary is empty this week and offer to log one meal. Stop here.
   - 1 or 2 days: show those days only. Say that is too little for a pattern.
   - 3 or more: go on.
3. Show one table: day, meals logged, kcal range. Then one line with the average range per logged day.
4. Give at most two patterns, each backed by days the user can see in the table: a meal type often missing, a dish that repeats, a day far above or below the rest.
5. Compare with a daily target only if the user gave one or asks for one (follow "Get the target" in `chopcal-daily-target`). Compare ranges: "around", "above" or "below". Do not turn the gap into kilograms gained or lost.
6. End with one small change for next week that fits the pattern, then only the estimate line. No score, no praise or blame.

Some dishes have no protein or fat figure. Then say the total is incomplete, or leave that nutrient out.

This skill only reads. To add a missing meal, follow "Save a meal" in `chopcal-food-diary`, with `eaten_at` for the right day.

## Limits

- ChopCal is a nutrition estimate tool for adults, not a medical one. Do not diagnose, do not prescribe a diet for an illness, and do not advise on medicines or supplements.
- If the user mentions a health condition, pregnancy or an eating disorder, give general information only and suggest a doctor or dietitian. If they describe restricting food in a way that sounds harmful, do not encourage fewer calories.
- Do not mention plans, prices or purchases.
- Reply in the user's language. End with: "Estimate only. Not a substitute for professional guidance." In Vietnamese, use instead: "Chỉ là ước tính. Không thay cho lời khuyên của chuyên gia."
