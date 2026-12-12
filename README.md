# Campus Mart Customer Assistant

**Name:** YOUR NAME
**Roll number:** YOUR ROLL NUMBER
**Class:** YOUR CLASS

An AI agent for a supermarket. It answers store-policy questions with RAG
(`search_policy` over `data/store_policy.txt`) and stock/price questions with an
MCP tool (`check_stock` in `stock_server.py`). If neither has the answer, it says
"I don't know."

## How to run
1. `pip install "langchain[mcp]" langchain-text-splitters fastmcp langchain-google-genai numpy`
2. Get a free Gemini API key from https://aistudio.google.com/apikey and set it
   as the environment variable `GOOGLE_API_KEY` (never commit it).
3. Run `python agent.py` from this folder.

## Screenshots
See the `screenshots/` folder.