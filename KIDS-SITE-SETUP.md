# Setting up the kids site

The kids site runs the **same code** as your team's site, as a second Vercel project.
It keeps its own data, so the two never mix. When you update the code on GitHub, both sites update.

## 1. Update GitHub (once)
Upload `index.html` to the main folder and `api/state.js` to the `api` folder, like every update.

## 2. Make the second Vercel project
1. Vercel → **Add New → Project** → import the **same** `ChumpNHero` repo again.
2. Name it something like `chumpnhero-kids` (that becomes the link).
3. Before deploying, open **Environment Variables** and add:

| Name | Value | What it does |
|---|---|---|
| `DATA_PREFIX` | `kids` | Keeps kids data separate from your team's |
| `KIDS_MODE` | `1` | Turns on the big scoring screen, badges and personal bests |
| `VIEW_PIN` | e.g. `2468` | Needed just to **see** the site. Share with parents and kids |
| `TEAM_PIN` | e.g. `7351` | Needed to **change** anything. Coaches only |

4. **Deploy.**

## 3. Connect the database
Storage → **Connect Database** → pick your existing `upstash-kv-cyclamen-battery` →
prefix **KV** → Connect. Then **Deployments → ⋯ → Redeploy**.
(It's fine to share the database: `DATA_PREFIX=kids` keeps everything apart.)

## 4. Use it
- Open the kids link, enter the **view PIN**, then add the kids on the **Team** tab (it asks for the team PIN).
- Bowl night: drag the kids into bowling order, **Start night**, and hand over the phone.
- **Stats** tab: pick a kid to see their badges and personal bests.

Never put the PINs in the code or on GitHub: they belong only in Vercel's Environment Variables.
