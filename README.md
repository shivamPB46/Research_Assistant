# Research_Assistant
🧠 Wikipedia Chatbot (Python + Tkinter)

A fully-functional desktop chatbot application built using Python, Tkinter, and Wikipedia search API — no external AI keys required.
The app includes a modern chat UI, async requests, a planner → search → synthesizer pipeline, and a smooth, user-friendly experience.

🚀 Features
✅ Modern Chat UI

Clean Tkinter interface
Chat-style messages (You / Bot)
Responsive text wrapping
Scrollable chat area

✅ Intelligent Chat Flow
Uses a 3-step backend pipeline:
Planner → Breaks user query into smart sub-topics
Search Module → Fetches relevant content from Wikipedia
Synthesizer → Combines results into a clear answer

✅ No API Keys Needed
All responses come from public Wikipedia.
Works fully offline except for internet lookup.

✅ Multi-Threaded

UI never freezes — network calls run in background threads.

✅ Error Handling
Built-in handling for:
No internet
Page not found
Empty queries
API errors
🛠️ Tech Stack
Python 
Tkinter (GUI)
Requests (HTTP)
Threading
Regular Expressions
Wikipedia REST API

🏗️ How It Works
User Query → Planner → Wikipedia Search → Synthesizer → Final Answer

The bot:

Expands the query into smaller research targets
Fetches the best matching Wikipedia pages
Synthesizes structured text
Sends back a clean, readable result

📦 Installation
1. Install dependencies
pip install requests

2. Run the application
python wiki_chat_high_quality.py

📸 Screenshots
<img width="1918" height="1077" alt="Screenshot 2025-11-20 121922" src="https://github.com/user-attachments/assets/cc59807d-bb27-4432-99a9-95d1c8496fb3" />

(Add your own UI screenshots here)

🔮 Future Enhancements (Optional Section)

Add voice input/output

Add dark/light theme toggle

Add ChatGPT/OpenAI mode

Add export to PDF/Markdown

Save chat history

🤝 Contributing

Pull requests are welcome!
Feel free to submit issues or suggestions.
