# Adaptive Grid Trading Bot (WEEX Integration)

A Python-based, algorithmic paper-trading bot designed for the WEEX exchange. This project demonstrates a modular architecture for automated cryptocurrency trading, real-time market sentiment analysis, and robust risk management using the CCXT library.

<img width="1440" height="900" alt="Screenshot (469)" src="https://github.com/user-attachments/assets/ca983446-01af-427c-8609-53317780b5ac" />


🎥 **Watch the Demo Video:** [YouTube Demo]( )

## 🚀 Key Features
- **Adaptive Grid Strategy**: Dynamically calculates buy levels based on market volatility.
- **Strict Risk Management**: Enforces a strict limit of maximum 3 open positions. The bot will not execute new buys until a position is closed in profit (or hits the stop-loss).
- **Instant State Persistence**: Saves trading state to ![Uploading Screenshot (469).png…]()
a local JSON file *immediately* after every trade and upon network disconnection. Recovers the exact position seamlessly upon reconnection.
- **Exchange Agnostic**: Uses the `ccxt` library, making it easy to switch between WEEX, Binance, or any other supported exchange.
- **Market Intelligence**: Fetches real-time Fear & Greed Index and calculates RSI to filter trades.

## 🛠️ Tech Stack
- **Language**: Python 3.10+
- **Exchange API**: `ccxt`
- **GUI**: Tkinter
- **Data & APIs**: `requests`, `yfinance`
- **Concepts**: Object-Oriented Programming (OOP), Multi-threading, REST APIs, Error Handling, State Persistence.

## ⚙️ Architecture
- `weex_smart_bot.py`: The main execution file and GUI dashboard.
- `market_intel.py`: A dedicated module for fetching external market data and technical indicators.
- `config.json`: External configuration file for loading sensitive strategy parameters (ignored in version control for security).
- **Strategy Core**: The exact mathematical parameters for grid spacing are abstracted to protect proprietary trading logic.

## 🚀 Getting Started
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Create a `.env` file and add your API keys:
   ```env
   WEEX_API_KEY=your_api_key
   WEEX_API_SECRET=your_api_secret
   WEEX_API_PASSPHRASE=your_passphrase
