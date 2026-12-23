# CloneMe
Your AI digital twin — built at ACLHacks '26

Can't reply to everyone? Clone yourself. CloneMe builds an AI version of you that chats like you and can even reply to your emails automatically.

## Setup
You need a free Groq API key first. Go to console.groq.com, sign up, and grab your key. Then open code.html and find this line near the top and replace it with your key: const GROQ_KEY = "your-key-here";

## How to use

### 1. Run the chat app
Open code.html in your browser, fill in your name, vibe, passions, and how you talk — then chat with your clone.

### 2. Get your Gmail script
Once your clone is set up, hit Export Gmail Script and copy the code it generates.

### 3. Set it up in Google
Go to script.google.com, paste the code into Code.gs, run saveClonePersona once to save your info, then set a time-based trigger on checkUnansweredEmails to run every hour. Your clone handles emails from there.

## Stack
HTML / CSS / JS · Groq API · Llama 3.1 · Google Apps Script · Claude (Anthropic)

## Built at ACLHacks '26 — Theme: Cloning

## Project recognition and scope

Team hackathon prototype; Best Theme honorable mention at AcademiesHacks 2026. The repository contains the browser chat interface (`code.html`) and Gmail automation (`gmail.gs`).

## Privacy and safe testing

This prototype sends prompts to an external model API. Use synthetic messages and a dedicated test account. The Gmail script can send real replies automatically; review its behavior and permissions before enabling any trigger. Disable the trigger to stop automated replies. Never commit an API key, paste a real key into a shared HTML file, or deploy a browser-side key publicly. A production version should keep credentials on a trusted server and require human approval before sending email.

## Limitations

Generated replies can be inaccurate or misrepresent the user. No production security, accuracy or reliability benchmark is claimed.
