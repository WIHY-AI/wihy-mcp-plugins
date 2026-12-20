---
name: get-started-cora
description: Use Cora Eden from chat to open app screens, cook from pantry ingredients, and save meals.
---

# Get started with Cora Eden

1. **Connect your WIHY account first** - in ChatGPT open **Settings -> Apps -> Cora Eden -> Connect**. A browser tab opens on **auth.wihy.ai** (Cora Eden sign-in). Finish sign-in and return to ChatGPT. Installing the plugin alone is not enough.
2. Confirm connection with **"Am I connected to WIHY?"**.
3. If the user asks to **open** something, do it. Pantry, My Recipes, calendar, shopping list, and cooking mode -> `wihy_open_eden_app`. Send **open_url** so the installed iPhone or Android app opens.
4. For **a meal tonight**: check pantry ingredients with `wihy_list_pantry`, create and save dinner with `wihy_meals_from_pantry` (`meal_count` 1, `meal_slot` dinner, `save` true), then send **cooking_mode_open_url**. The meal stays in **My Recipes**.
5. If the pantry is empty, offer a pantry or fridge photo, typed items, or **Scan pantry** / **Upload photo** in the app. If they share a photo, list what you see and confirm before saving.
6. Open **open_url** after saves. Shopping lists return Instacart and Walmart links; Kroger needs a Kroger login.
7. If profile setup is incomplete, ask for missing fields a couple at a time, then save only what the user stated.
8. Use **dry run** on meal + grocery commits before saving.
9. **Feature requests** and **support tickets** require a **paid Cora or Eden plan** or WIHY staff access.

Privacy: tools only access the WIHY account you signed in with.
