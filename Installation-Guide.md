# 🚀 Installation Guide

Follow these steps to correctly install and activate the **Gold Daily Breakout EA** on your MetaTrader 5 (MT5) platform.

### 1. File Placement
1. Open your MT5 platform.
2. Go to `File` -> `Open Data Folder`.
3. Navigate to `MQL5` -> `Experts`.
4. Copy the `2668_GoldDailyBreakout_vip.ex5` file into this folder.
5. Restart your MT5 or right-click **Experts** in the Navigator window and select **Refresh**.

### 2. License Activation (Gumroad)
After purchasing the EA on **Gumroad**, you will receive a unique License Key. 
* Open the EA settings (Inputs tab).
* Locate the **License Key** field at the top.
* Paste your key there. Without a valid key, the EA will not execute trades.


### 3. Platform Configuration (Critical Step)
To allow the EA to verify your license and trade automatically, you must configure the MT5 Options:

1. Go to `Tools` -> `Options` (or press `Ctrl+O`).
2. Select the **Expert Advisors** tab.
3. Enable **"Allow algorithmic trading"**.
4. Enable **"Allow WebRequest for listed URL"**.
5. Click the **"+"** icon and add the following URL exactly as shown:
   `https://api.gumroad.com`

<img width="625" height="406" alt="tools_options" src="https://github.com/user-attachments/assets/f06453b3-97f0-49b1-b894-039058dc74bd" />

> **Note:** This connection is required only for license verification.

### 4. Expert Advisor Settings
* Drag the EA from the Navigator to an **XAUUSD (Gold)** chart.
* We recommend using the **M15** timeframe for optimal performance.
* In the **Common** tab, ensure **"Allow Algo Trading"** is checked.
* In the **Inputs** tab, load your `.set` file or configure your risk settings manually.

---
*If the EA icon in the top right corner of the chart is blue/smiling, the setup is correct!*