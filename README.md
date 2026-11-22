 # Steam Profile Stats Card
 
 Dynamically generate a Steam profile stats card for your GitHub README.
 
 Inspired by [github-stats-extended](https://github.com/stats-organization/github-stats-extended) and [github-readme-stats](https://github.com/anuraghazra/github-readme-stats).
 
 ## Quick Start
 
 Paste this into your GitHub profile README, replacing `YOUR_STEAM_ID` with your Steam64 ID:
 
 ```markdown
 [![Steam Stats](https://steam-profile-stats.vercel.app/api/card?steamid=YOUR_STEAM_ID)](https://steamcommunity.com/profiles/YOUR_STEAM_ID)
 ```
 
 Don't know your Steam ID? Use your vanity URL name instead:
 
 ```markdown
 [![Steam Stats](https://steam-profile-stats.vercel.app/api/card?username=YOUR_USERNAME)](https://steamcommunity.com/id/YOUR_USERNAME)
 ```
 
 ## Card Preview
 
 The card shows:
 
 - **Avatar** — Your Steam profile picture
 - **Username** — Your Steam persona name
 - **Steam Level** — Your Steam level badge
 - **Games Owned** — How many games you own
 - **Hours Played** — Total playtime across all games
 
 ### Themes
 
 Add `&theme=light` for a light-themed card (default is dark).
 
 ```markdown
 [![Steam Stats](https://YOUR_VERCEL_DOMAIN.vercel.app/api/card?steamid=YOUR_STEAM_ID&theme=light)](https://steamcommunity.com/profiles/YOUR_STEAM_ID)
 ```
 
 ## How to Get a Steam ID
 
 1. Go to your [Steam profile](https://steamcommunity.com/my)
 2. Look at the URL:
    - **Steam64 ID** — The 17-digit number: `steamcommunity.com/profiles/76561197960435530`
    - **Vanity URL** — Your custom name: `steamcommunity.com/id/anuraghazra`
 
 If you don't have a custom URL set, use the numeric Steam64 ID.
 
 ## Wizard (Frontend)
 
 Visit `https://YOUR_VERCEL_DOMAIN.vercel.app/` to use the interactive wizard. Enter your Steam ID, see a live preview, and copy the markdown code.
 
 
 ## API Reference
 
 ### `GET /api/card`
 
 | Parameter    | Type   | Required | Description                                    |
 |-------------|--------|----------|------------------------------------------------|
 | `steamid`   | string | No*      | Steam64 ID (17-digit number)                   |
 | `username`  | string | No*      | Vanity URL name (custom profile URL slug)      |
 | `theme`     | string | No       | Card theme: `dark` (default) or `light`        |
 
 *You must provide either `steamid` or `username`.
 
 Returns an SVG image with `Content-Type: image/svg+xml`.
 
 ## License
 
 MIT
