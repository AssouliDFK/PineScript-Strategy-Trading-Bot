# PineScript Strategy Trading Bot

A beginner-friendly, modular Pine Script trading strategy bot for TradingView.

## Features

- Example trading strategies ready to use on TradingView
- Modular structure to add your own strategies
- Buy/Sell signal generation
- Backtesting support
- Well-documented code for educational purposes

## Usage

1. Copy the script from the `strategies/` folder.
2. Paste it into the TradingView Pine Script editor.
3. Add the strategy to your chart and run backtests.

## Example

```pinescript
//@version=5
strategy("Simple Moving Average Crossover", overlay=true)
fast = ta.sma(close, 9)
slow = ta.sma(close, 21)
if ta.crossover(fast, slow)
    strategy.entry("Buy", strategy.long)
if ta.crossunder(fast, slow)
    strategy.entry("Sell", strategy.short)
plot(fast, color=color.green)
plot(slow, color=color.red)
```

## Contributing

Pull requests are welcome! Feel free to suggest new strategies or improvements.

## License

MIT License