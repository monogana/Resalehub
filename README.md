# Resalehub — USA Resale Deals Mini App

A Telegram Mini App for **@usaresale_bot**. Lets people browse resale deals and place orders directly inside Telegram — no separate website or app needed.

## What this is

This repo hosts a single-page web app (`index.html`) that opens when someone taps the **Open App** button on the bot. It shows a catalog of deals, lets people search and add items, then sends the order straight to the bot.

## How it works

1. **Catalog** — Items are listed in the `ITEMS` array inside `index.html`. Each item has a name, description, price, and original price (for the % off badge).
2. **Search** — Typing in the search box filters the catalog by name or description.
3. **Add to order** — Tapping "Add" on a card adds it to the order. The bottom bar shows a live count and total.
4. **Send order** — Tapping "Send order" (Telegram's built-in button) sends the order as JSON back to the bot using `tg.sendData()`. The bot needs a handler to receive and process this — see "Bot-side setup" below.

## Files

| File | Purpose |
|---|---|
| `index.html` | The full Mini App — layout, styling, and logic all in one file |
| `README.md` | This file |

## Setup

### 1. Host this repo with GitHub Pages
- Go to **Settings → Pages**
- Source: **Deploy from a branch** → branch `main`, folder `/(root)`
- Save — your live URL will be `https://monogana.github.io/Resalehub/`

### 2. Connect it to your bot
- Open **@BotFather** → `/mybots` → select your bot → **Bot Settings** → **Configure Mini App**
- Paste the Pages URL above

### 3. Bot-side setup (still needed)
Your bot needs to listen for the order data sent from the Mini App. This part lives in your bot's own code (Python/Node/etc.), not in this repo. The Mini App sends a JSON payload shaped like:

```json
{
  "type": "order",
  "items": [
    { "id": 1, "name": "Nike Air Max 90", "price": 68 }
  ],
  "total": 68
}
```

Your bot should parse this from the `web_app_data` update and reply confirming the order.

## Updating the catalog

Edit the `ITEMS` array near the top of the `<script>` section in `index.html`:

```js
const ITEMS = [
  {id:1, name:"Nike Air Max 90", meta:"Size 10 · Used, Good", price:68, was:110},
  // add more items here
];
```

Commit the change on GitHub — Pages updates automatically within a minute or two.

## Roadmap ideas
- Pull inventory from a real backend instead of the hardcoded array
- Add item images
- Add order history / status tracking inside the Mini App
