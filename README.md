STEPS TO RUN THE PROJECT LOCALLY:
(.env files already configured by adding the binance API testnet keys)

Extract trading_bot.zip, then open the folder in VS Code:

Open project

In VS Code: File → Open Folder... → select the trading_bot folder.
Install Python extension (if not already)

Install Microsoft's Python extension from the VS Code marketplace.
Create a virtual environment

Open the integrated terminal (Ctrl+`` orCmd+`` on Mac).
python -m venv .venv
Activate it

Windows:
.venv\Scripts\activate
macOS/Linux:
source .venv/bin/activate
Install dependencies

pip install -r requirements.txt
Set up environment variables

Copy the example file:
cp .env.example .env
Open .env and add your Binance Futures Testnet API key and secret.
Run the bot

python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.01
