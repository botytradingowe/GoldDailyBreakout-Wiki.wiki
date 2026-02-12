# 🎯 TP / SL / BE Parameters
All distances are calculated as a **percentage of the previous day's (D1) High-Low range**.

### Trade Exit Settings
* **Take Profit distance**: Target profit based on % of D1 range (Default: 25.0%).
* **Stop Loss distance**: Stop loss based on % of D1 range (Default: 10.0%).
* **Move SL to breakeven**: Moves Stop Loss to the entry price after price reaches X% of the D1 range profit.

### Partial Profits (PRO)
* **Close partial position**: Enables closing a portion of the trade at a specific profit level.
* **What % of position volume to close**: Percentage of the lot to be closed (e.g., 5.0 = 50%).

### Gold Protection (USD)
* **Min / Max SL in USD**: Sets the minimum and maximum Stop Loss in dollars per 1 lot. This protects the account during days with extremely small or large D1 candles.