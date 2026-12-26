AI AGENT ORCHESTRATOR BOT

Overview:
Deploy modular AI agents across multi platform chats effortlessly. Integrate custom LLM models, sync multi platform chats, and run secure plugins inside an isolated environment.

Features:
- Custom LLM model connectivity
- Multi platform chat context sync
- Secure sandboxed plugin engine
- Async SQLite database storage

Local Setup:
1. Clone the repository
2. Install requirements:
   pip install -r requirements.txt
3. Set up environment variables:
   cp .env.example .env
4. Add your Telegram bot token to .env
5. Run the bot:
   python main.py

Free Cloud Deployment Guide:

Deploy on Render:
1. Create a Web Service or Background Worker on Render.
2. Link your repository.
3. Set Build Command: pip install -r requirements.txt
4. Set Start Command: python main.py
5. Add BOT_TOKEN in Environment Variables.

Deploy on Koyeb:
1. Create a service on Koyeb.
2. Connect GitHub repository.
3. Set Run Command: python main.py
4. Add BOT_TOKEN in Environment Variables.
