# 💰 Risk Management Settings

### Core Risk Settings
* **Reference / starting balance**: 
  * `0` = EA uses **Current Account Balance** (Dynamic Risk).
  * `Value (e.g., 5000)` = EA uses a **Fixed Balance** to calculate Lot size.
* **Risk per trade in %**: Percentage of capital at risk per trade (Recommended: 0.5% - 1.0%).
* **Risk multiplier when account is in profit**: Increases risk when the account is above the starting balance (0 = Disabled).
* **Hard maximum lot size**: A safety cap. The EA will never open a position larger than this value, regardless of calculations.

### Advanced Risk Management
* **Block trades by Risk Multiplier**: If `true`, the EA prevents trade execution if the calculated risk exceeds the base risk limits.
* **Max multiplier of base risk**: The threshold for the block (e.g., 2.0 = max 2x base risk).