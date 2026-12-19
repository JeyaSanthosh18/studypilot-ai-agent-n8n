# StudyPilot: A Tool-Routing AI Agent (n8n + Gemini)

An AI agent that reads each question and decides on its own whether to use a Calculator, Wikipedia, or answer directly.
  
**What it does:**
- Chats using Google Gemini (free tier) as the LLM
- Remembers the conversation within a session (Simple Memory)
- Uses a Calculator tool for all arithmetic , mathematical operations 
- Uses a Wikipedia tool for factual questions
- A system prompt controls when each tool is used

****Architecture
Chat trigger -> AI Agent (Gemini + Memory + Tools)**

**How to run it**
1. Run n8n locally with Docker:
   docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
2. Open http://localhost:5678 and import study-agent.json
3. Create a Google Gemini credential with your own free API key
4. Open the chat and try: "What is the population of Tamil Nadu multiplied by 3?"

**What I tested**
- Math always goes through the Calculator, even when told to skip it
- Questions it can't answer (live news) are admitted honestly
