# Part 2 Development — Core Improvements — Todo

- [ ] **User Authentication** — Integrate a free-tier auth provider (Auth0 or Amazon Cognito) suitable for a small user base (<10 users)
- [ ] **Caching** — Cache documents, chats, and projects to reduce redundant backend calls and improve responsiveness
- [ ] **Update page title** — The browser tab currently shows "frontend"; update to the app name
- [ ] **Download uploaded PDF** — Add an option for users to download a PDF file they have previously uploaded
- [ ] **PDF file size limit** — Set a sensible upload size cap based on typical content-heavy research paper sizes
- [ ] **Context management & dynamic response token limit** — LLM replies occasionally get cut off when the response exceeds the preset token limit; implement dynamic token budgeting and better context window management

---
