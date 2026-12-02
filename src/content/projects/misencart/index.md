---
title: "MiseEnCart"
summary: "A self-hosted shopping list for a household. Plan the week with recipes, buy only what is missing, and let the app learn how you shop. Claude can read and change the list through a built-in MCP server."
date: "2026-12-02"
highlight: "Our family's shopping list"
tags:
  - Web app
  - Self-hosted
  - AI
repoUrl: https://github.com/ThomasVanRiel/misencart
ai:
  level: vibecoded
  usage:
    architecture: human
    code: ai
    tests: ai
    docs: ai
---

MiseEnCart is mise en place for your cart: everything ready before you shop. The whole family shares one live list on their phones. Recipes act as presets: put them on days of the week, and the check screen merges their ingredients into one list of what to buy. It is deliberately not a pantry app. You only ever type names.

There is nothing to set up. No categories, no aisles, no units. The app learns from use: the order you walk through your shop, what is usually still in the cupboard, your regulars and usual amounts, and your typos and nicknames for products. Every learned value can be rebuilt from an event log.

It has a built-in MCP server, so Claude can add things to the list, plan meals, import a recipe or walk you through one while you cook. One rule holds: an assistant only adds what you name. Planning a meal never puts its ingredients on the list, because only someone in the house knows what is in the cupboard.

It runs as one container with SQLite on a home server, and other families can be invited onto the same server. The interface is in Dutch, English or French.

## Tips and tricks

- **Untick what you have on the check screen.** That is how the app learns what is usually in the house. After a few weeks those products start unticked, with the reason ("8 of the last 9 times skipped").
- **Don't mark pantry items optional** in a recipe to keep them off the list. Optional means the dish works without it.
- **Type badly.** "kpdj" finds Kippendijen. Adding something already on the list raises the amount instead of adding a duplicate.
- **Paste a whole list** or an English recipe. Ingredients are mapped to your own products, with a question where it is unsure.
- **Recipes can contain recipes.** A lasagne is a bolognese plus a bechamel, and the cooking view spells both out.
- **Swipe left in the shop** for *Not bought*. Whatever you didn't buy stays on the list for next time.
- **Install it on the home screen.** Shop mode keeps the screen on, works without signal and shows your loyalty card at the till.
- **Connect Claude** under Settings → Connectors → Add custom connector with `https://your-server/mcp`. You choose whether it may only read, read and add, or change everything.
