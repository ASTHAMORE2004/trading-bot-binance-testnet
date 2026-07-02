OUTPUT OF THE Trade-bot sample chats:

<img width="647" height="229" alt="Screenshot 2026-07-02 210507" src="https://github.com/user-attachments/assets/0a86cc4f-1a9c-4f25-951c-dc2fe8c3d022" />

<img width="614" height="320" alt="Screenshot 2026-07-02 210519" src="https://github.com/user-attachments/assets/0ab69687-a563-4cf4-acd4-2dd435e8fcef" />

<img width="472" height="335" alt="image" src="https://github.com/user-attachments/assets/aac57279-4942-411e-8387-564cb0e17600" />

STEPS TO RUN THE PROJECT LOCALLY:
(.env files already configured by adding the binance API testnet keys)

Download the file from the github repository. 

Extract trading_bot.zip file , then open the folder in VS Code:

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
