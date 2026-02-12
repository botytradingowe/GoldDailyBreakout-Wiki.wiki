# ⏰ Trading Hours & Filters

### Trading Session
* **Trading session start**: Time when the EA begins placing pending orders.
* **Hour/Minute to close all positions**: Automatic "Hard Close" time (Default: 21:55).
* **At close time - close only profitable**: If `true`, only winning trades are closed at the end of the session.
* **Delete pending orders at**: Time to remove unfilled Buy/Sell Stop orders.

### Maximum Spread Filter
* **Enable spread filter**: Prevents placing orders during high volatility or news.
* **Maximum spread (points)**: Set the limit (e.g., 40-50 for Gold).