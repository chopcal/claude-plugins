---
name: chopcal-daily-target
description: Use when someone asks how many calories to eat per day, wants a daily target to keep, lose or gain weight, or asks what still fits today or whether a dish fits their day, using ChopCal data. Covers when not to give a target, such as under 18 or pregnant.
---

# ChopCal daily target

## Get the target

1. If the user already has a target, use it. Otherwise ask, in one message, for sex, age, height, weight and activity level. The connector takes centimetres and kilograms: convert feet, inches and pounds yourself and show the converted values.
2. Under 18, pregnant or breastfeeding, or with an eating disorder now or in the past: do not calculate a target. Say why in one sentence and suggest a doctor or dietitian.
3. Call `daily_calories` with `goal` set from what the user said: lose, maintain or gain. Left out, the tool assumes maintain, which is too high for someone who wants to lose weight. Pass on its figure and any warning it returns as they are. Do not set a lower target than the tool gives, even if asked.

## What still fits today

1. If the user told you what they have eaten today or its total, use that and skip the diary. Otherwise call `get_diary` with `range` "today" and the user's `timezone` (IANA name; ask for the city if unknown). If the user is not signed in or does not want to connect, ask what they ate and estimate it with `estimate_meal`, or `search_foods` once per dish.
2. Ask whether everything eaten so far is in the diary. Missing meals make the rest of the day look bigger than it is.
3. Subtract as ranges: target minus the high end, to target minus the low end. Give it as "about X to Y kcal left".
4. If the range reaches zero or below, say today is around the target already. Do not suggest skipping a meal or making up for it tomorrow.

## Does this dish fit

Look the dish up with `search_foods`, compare its range with what is left, and answer first: fits, about fits, or goes over. If it goes over, offer a smaller portion with its range. If several sizes match, show them or ask which one. Use only a dish that really matches; if none does, say so and label your own figure "my estimate".

## Limits

- ChopCal is a nutrition estimate tool for adults, not a medical one. Do not diagnose, do not prescribe a diet for an illness, and do not advise on medicines or supplements.
- If the user mentions a health condition, pregnancy or an eating disorder, give general information only and suggest a doctor or dietitian. If they describe restricting food in a way that sounds harmful, do not encourage fewer calories.
- Do not mention plans, prices or purchases.
- Reply in the user's language. End with: "Estimate only. Not a substitute for professional guidance." In Vietnamese, use instead: "Chỉ là ước tính. Không thay cho lời khuyên của chuyên gia."
