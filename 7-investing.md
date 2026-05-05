# 7. Investing

### 7.1 Primary Market — Launchpad

Click an asset on the Launchpad page to open its detail page.

**What you see on the detail page:**

- Large cover image with thumbnail carousel
- **About**, **Pitch Deck**, and **Video** tabs for due diligence content
- **Price per share** (fixed for the duration of the sale)
- **Minimum holding period** — the number of days you must hold before limit orders unlock
- **Fundraise progress** — percentage raised vs total target
- **Sale countdown** — live countdown to the close of the sale window (refreshes every 60 seconds)
- **Available shares** remaining

**Investing — step by step:**

1. Click **Invest Now**
2. **Invest modal** opens:
   - Enter the number of shares you want to purchase
   - The estimated total updates automatically (shares × price per share)
   - Your tier cap and wallet balance are shown; an alert appears if either is exceeded
3. Click **Review**
4. **Review modal** shows a full summary: asset, quantity, total, fees
5. Click **Confirm**
6. **Enter your PIN** in the transaction auth prompt
7. A success confirmation appears

**Tier limits**

Each account has a tier (1–4) which sets a maximum investment per asset. If your tier is too low for a particular asset, the Invest Now button is blocked and an explanation is shown. Complete KYC and grow your activity to progress through tiers.

**First-time minimum**

First-time investors must have a minimum wallet balance before placing any order. A top-up prompt appears if you are below this threshold.

### 7.2 Secondary Market — Trading

Click any asset on the Markets page to open its trading view.

**Asset detail page layout:**

The left panel shows asset information. The right panel is the trade panel.

**Asset information panel:**

- Current market price (live, colour-coded)
- 24-hour change percentage
- 24-hour volume and total supply
- Market cap
- Price statistics: 24h High, 24h Low, All-Time High, All-Time Low
- On-chain contract address with explorer link
- Tabs: **About**, **Pitch Deck**, **Video**, **Updates**, **Funding Rounds**

**Trade panel — placing a buy order:**

1. Ensure the **Buy** tab is selected (green)
2. Select order type:

   | Order Type | Behaviour |
   |---|---|
   | Market | Executes immediately at the current AMM pool price. Available at any time. |
   | Limit | Sets a custom price; goes into the order book and fills when the market reaches your price. Locked until the asset's minimum holding period has elapsed. |

3. Enter your quantity (market order) or price and quantity (limit order)
4. Review the fee breakdown:
   - Subtotal
   - Processing fee (percentage based on your tier: T1 1%, T2 0.8%, T3/T4 0.5%)
   - Total payable
5. Click **Buy [SYMBOL]**
6. **Enter your PIN**
7. Success confirmation appears; your portfolio updates

**Alerts you may see:**

| Alert | Meaning |
|---|---|
| Insufficient wallet balance | Top up your wallet before proceeding |
| Liquidity unavailable | The AMM pool for this asset has no liquidity at this time; try again later |
| Tier cap exceeded | Your per-transaction cap for your current tier is lower than this order |
| Limit orders locked until [date] | The asset's minimum holding period has not elapsed; use a market order instead |
| Price above market price | Your limit price is higher than the current market; lower it |

**Switching between primary and secondary**

If you land on a primary asset via a secondary market URL (or vice versa), the platform shows a redirect card:
- "Available in Primary Market → Invest in Primary Market" — takes you to the Launchpad detail page
- "Trading on the Secondary Market → Go to Market" — takes you to the trading view
- "This raise is now in its settlement period" — primary sale has closed and secondary trading has not yet opened

---
