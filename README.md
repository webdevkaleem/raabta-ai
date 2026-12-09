<img alt="Raabta AI: your WhatsApp answers, sells and books for you" src="public/top.png" />

<h1>Raabta AI</h1>

<p><b>A WhatsApp AI agent for Pakistani businesses</b>: it answers customers from the business's own documents in Roman Urdu and English, takes orders and bookings, and hands off to a human when it's out of its depth.</p>

<p>🌐 <b>Live at <a href="https://www.raabtaai.com">raabtaai.com</a></b> · sign-in is invite-only for now</p>

> This repository is a public overview. The product is closed source, so there is no application code here.

---

## 🧭 The problem

Small businesses in Pakistan sell over WhatsApp, and the owner ends up typing the same replies all day: *price kya hai? delivery charges? order kahan hai?* Unofficial WhatsApp bots get numbers banned, and generic chatbots make up prices.

## ⚙️ How it works

<img alt="How Raabta works: connect your number, feed it what you know, it handles the conversation" src="public/how-it-works.png" />

1. **Connect the number** on the official WhatsApp Business Platform, so no unofficial automation and no ban risk
2. **Feed it what you know**: price lists, menus, policies and catalogues as PDFs, docs or a website link
3. **It handles the conversation**: answers, quotes, takes the order or booking, confirms the address, and escalates anything it can't handle

## ✨ What I built

<img alt="Raabta features: answers from your documents, Roman Urdu and English, orders, customer list, human handoff" src="public/features.png" />

- **Grounded answers (RAG)**: retrieves from the business's own documents and answers only from them, so it quotes real prices instead of inventing them
- **Roman Urdu, English, or both in one line**: reads mixed-language chats the way customers actually type
- **Orders and bookings**: cash on delivery or online; confirms items, address and slot, then writes the order into the business dashboard
- **Customer CRM**: every number that messages in, with names, tags and full conversation history, exportable
- **Human handoff**: when unsure, it says so and passes the name, number and whole thread to staff on WhatsApp or by email
- **Voice notes and photos**: transcribes customer voice notes (ElevenLabs speech-to-text) and reads images, so audio and photo messages get answered too
- **Subscriptions and billing**: plans, upgrades and renewals through Polar

Designed, built and shipped **solo**: product, frontend, backend, AI pipeline, billing and the marketing site.

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| Web app, dashboard & site | Next.js, TypeScript, Tailwind CSS |
| Backend & realtime data | Convex |
| Auth | Clerk |
| AI pipeline | Python, OpenRouter (LLMs), RAG over business documents |
| Speech | ElevenLabs speech-to-text |
| Messaging | WhatsApp Business Platform (Meta Cloud API) |
| Payments | Polar |

## 📍 Status

Live at [raabtaai.com](https://www.raabtaai.com) with invite-only sign-in while I finish the move to Meta's Cloud API and Google OAuth verification.

---

Built by **[Kaleem Bhatti](https://github.com/webdevkaleem)** · [webdevkaleem.com](https://webdevkaleem.com) · [LinkedIn](https://www.linkedin.com/in/webdevkaleem)
