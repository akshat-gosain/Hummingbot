# Hummingbot Strategy Development: From Zero to Live Trading

This guide explains the complete lifecycle of creating a trading strategy in Hummingbot, moving from the Backtesting environment (The Lab) to the Live environment (The Factory).

## 1. The Concept: How Hummingbot Works
Think of Hummingbot as a **Robot Body**.
*   **The Body (Hummingbot Engine):** It handles connections to exchanges (like Binance), data downloading, order placement, and PnL calculation. This part is pre-built.
*   **The Brain (The Controller):** This is the component that contains the strategy logic. It instructs the body *when* to buy and sell.

**The goal is to build a "Brain" (Controller) and plug it into the "Body" (Hummingbot).**

---

## 2. The Architecture: Three Key Files
To run a strategy, three components are required:

1.  **The Controller Code (`.py`):** The logic (e.g., "If RSI < 30, Buy").
2.  **The Config File (`.yml`):** The settings (e.g., "RSI Length = 14", "Pair = SOL-USDT").
3.  **The Engine Script (`v2_with_controllers.py`):** The standard script that runs the controller. **(Do not edit this)**.

---

## 3. The Workflow: Step-by-Step

### Step A: The Laboratory (Backtesting)
*Goal: Write the Brain and prove it works using past data.*
*Location: `backtesting-hummingbot` repo.*

1.  **Find the Controller Folder:**
    *   Navigate to: `backtesting-hummingbot/app/controllers/directional_trading/`.
    *   This is where the strategy file is created, e.g., `my_strategy.py`.

2.  **Code the "Brain" (The Controller):**
    *   Open `my_strategy.py`. Two main functions require editing:
    *   **Function 1: `update_processed_data` (The Eyes):**
        *   Hummingbot provides this function with a table of raw price data (`df`).
        *   **Action:** Add columns for indicators.
        *   **Custom Indicators:** Any indicator from the `pandas_ta` library can be added here. It is possible to stack multiple indicators (EMA, RSI, MACD, Bollinger Bands, ATR, etc.) in the same file.
        ```python
        def update_processed_data(self, df):
            # The 'df' contains 'close', 'open', 'high', 'low', 'volume'
            
            # Example 1: Standard Indicators
            df["rsi"] = ta.rsi(df["close"], length=14)
            df["ema_fast"] = ta.ema(df["close"], length=20)
            df["ema_slow"] = ta.ema(df["close"], length=50)
            
            # Example 2: Custom/Advanced Indicators (Add as many as needed)
            df["macd"], df["macd_signal"], _ = ta.macd(df["close"])
            df["adx"] = ta.adx(df["high"], df["low"], df["close"])["ADX_14"]
            df["atr"] = ta.atr(df["high"], df["low"], df["close"], length=14)
            
            return df
        ```
    *   **Function 2: `get_signal` (The Decision):**
        *   Hummingbot queries this function for a trade decision.
        *   **Action:** Return 1 (Buy), -1 (Sell), or 0 (Wait).
        ```python
        def get_signal(self, df):
            # Access the indicators created above
            current_rsi = df["rsi"].iloc[-1]
            current_ema = df["ema_fast"].iloc[-1]
            
            # Combine multiple indicators for logic
            if current_rsi < 30 and df["close"].iloc[-1] > current_ema:
                return 1 # Buy Signal!
            return 0
        ```

3.  **Test in the Notebook:**
    *   Navigate to `research_notebooks/` and open a notebook.
    *   Import the `my_strategy` class.
    *   The notebook simulates the robot body, feeding historical data into `update_processed_data`, checking `get_signal`, and calculating potential performance.

---

### Step B: The Factory (Live Deployment)
*Goal: Move the Brain into the Real Body.*
*Location: `hummingbot` (Production) repo.*

4.  **Copy the Brain:**
    *   Take the **exact same** `my_strategy.py` file created in Step 2.
    *   Copy it to the production folder: `hummingbot/strategy_v2/controllers/directional_trading/`.
    *   *Reason:* The "Body" needs to read the "Brain" file to execute the logic.

5.  **Create the Instructions (Config):**
    *   Navigate to `hummingbot/conf/controllers/`.
    *   Create a new file `my_strategy_conf.yml`.
    *   This specifies *which* pair to trade and *what* settings to use.
    ```yaml
    id: my_live_bot
    controller_name: my_strategy  # Matches the filename
    trading_pair: SOL-USDT
    rsi_length: 14
    stop_loss: 0.01
    ```

---

### Step C: Execution (Go Live)
*Goal: Activate the Robot.*

6.  **Start the Engine:**
    *   Run the command: `start --script v2_with_controllers.py --conf my_strategy_conf.yml`.

7.  **Internal Process (The Flow):**
    1.  **Loader:** The `v2_with_controllers.py` script starts and reads the YAML file.
    2.  **Connection:** It identifies `trading_pair: SOL-USDT` and connects to Binance automatically.
    3.  **Initialization:** It loads the `my_strategy.py` class.
    4.  **Loop (Every few seconds):**
        *   The Script fetches the **latest live price** from Binance.
        *   It passes this price to `update_processed_data`.
        *   The code calculates all indicators (RSI, EMA, MACD, etc.).
        *   It passes the result to `get_signal`.
        *   If `1` is returned, the Script automatically sends a "Buy" order to Binance.

---

## Summary Flowchart

```mermaid
flowchart TD
    subgraph Basics ["The Basics"]
        HB[Hummingbot Engine] ---|Provides| CONN["Connectors <br/> (Binance, etc.)"]
        HB ---|Provides| DATA["Data Feed <br/> (Candles)"]
        HB ---|Provides| EXEC["Executors <br/> (Orders/Risk)"]
        YOU[Developer] ---|Writes Only| CTRL["The Controller <br/> (Strategy Logic)"]
    end

    subgraph Step1 ["Step 1: The Lab (Backtesting Repo)"]
        A[Write 'my_strategy.py'] -->|Define| B["update_processed_data() <br/> (Add Custom Indicators)"]
        A -->|Define| C["get_signal() <br/> (Buy/Sell Logic)"]
        B & C -->|Test in| D[Jupyter Notebook]
        D -->|Verify| E{Profitable?}
    end

    subgraph Step2 ["Step 2: The Move"]
        E -- YES: Copy File --> F["/hummingbot/strategy_v2/ <br/> controllers/my_strategy.py"]
        G[Define Parameters] --> H["/hummingbot/conf/ <br/> controllers/my_conf.yml"]
    end

    subgraph Step3 ["Step 3: Live Execution"]
        I[Run 'v2_with_controllers.py'] -->|Loads| F
        I -->|Reads| H
        J[Binance Live Price] -->|Feeds into| B
        C -->|Returns Signal| K[Position Executor]
        K -->|Places Order| L((Binance))
    end
```
