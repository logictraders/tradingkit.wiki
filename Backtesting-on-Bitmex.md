The `bitmex_backtest` exchange extends from the base exchange simulator (`testex.py` based on `ccxt.Exchange`) wich is compatible with ccxt library.

Because of the difference in the behaviour between ccxt certified exchanges and bitmex is needed a different simulator.
Difference list:
  - Bitmex do not has quote and base balance only wallet (base balance).
  - Bitmex has position.
  - Bitmex supports global leverage.
  - The orders amount on Bitmex is on quote not base asset.

The bitmex backtest simulator try to mantain the compatibility with the ccxt funcionality and methods. In order to mantain the compatibility the base balance is the wallet balance and the quote balance is always 0.

The order matching on the bitmex simulator affects the position and the base balance (wallet) instead of quote and base balance.

The order types supported on the simulator are MARKET, LIMIT and STOP_LOSS (BUY and SELL)

The position implementation calculate the profit and lose (PNL) and the average entry price.

When the position amount is reduced PNL is added or rested on the base balance.

The trade fees (taker or maker) are also rested from base balance every time an order is matched.

Issues:
  - implement leverage limits and found checks ([#56](https://github.com/QbitArtifacts/tradingkit/issues/56))
  - calculate liquidation price([#58](https://github.com/QbitArtifacts/tradingkit/issues/58))

