---
name: get-started-eden
description: Use Eden Cora from chat to open app screens, pick a class, cook from pantry ingredients, and save meals.
---

# Get started with Eden Cora

1. **Connect your WIHY account first** - in ChatGPT open **Settings -> Apps -> Eden Cora -> Connect**. A browser tab opens on **auth.wihy.ai** (Eden Cora sign-in: Google, Apple, Microsoft, or email). Finish sign-in and return to ChatGPT. Installing the plugin alone is not enough.
2. Confirm connection with **"Am I connected to WIHY?"** (`wihy_session_status`).
3. If the user asks to **open** something, do it. "Open my Eden workouts" -> `wihy_open_eden_app` with `screen: fitness_workouts`. "Open Classes" -> `screen: fitness_classes`. Pantry, My Recipes, calendar, and cooking mode work the same way. Send **open_url** so the installed iPhone or Android app opens.
4. For **a class**: call `wihy_offer_classes`, show the options, and wait for the user to pick one. Then call `wihy_schedule_class` with that `option_id`, date, and time. Default time is 18:00. If nothing matches, open Classes.
5. For **a meal tonight**: check pantry ingredients with `wihy_list_pantry`, create and save dinner with `wihy_meals_from_pantry` (`meal_count` 1, `meal_slot` dinner, `save` true), then send **cooking_mode_open_url**. The meal stays in **My Recipes**.
6. If the pantry is empty, offer a pantry or fridge photo, typed items, or **Scan pantry** / **Upload photo** in the app. If they share a photo, list what you see and confirm before saving.
7. **Read** steps/water/calories with **`wihy_health_overview`**; **log food** with **`wihy_log_meal`**; **log water** with **`wihy_log_water`**. After a save, open **open_url**. Shopping lists return Instacart and Walmart links; Kroger needs a Kroger login.
8. If profile setup is incomplete, ask for missing fields a couple at a time, then save only what the user stated.
9. If a request cannot be done, ask whether to file a bug report or feature request.
10. **Feature requests** and **support tickets** require a **paid plan** or WIHY staff access.

Privacy: tools only access the WIHY account you signed in with.
