<img alt="Raabta AI: your WhatsApp answers, sells and books for you" src="public/top.png" />

<h1>Raabta AI</h1>

<p><b>A WhatsApp AI agent for Pakistani businesses</b>: it answers customers from the business's own documents in Roman Urdu and English, takes orders and bookings, and hands off to a human when it's out of its depth.</p>

<p>🌐 <b>Live at <a href="https://www.raabtaai.com">raabtaai.com</a></b> · open to everyone, 14 days free, no card</p>

> This repository is a public overview. The product is closed source, so there is no application code here.

---

## 🧭 The problem

Small businesses in Pakistan sell over WhatsApp, and the owner ends up typing the same replies all day: *price kya hai? delivery charges? order kahan hai?* Unofficial WhatsApp bots get numbers banned, and generic chatbots make up prices.

## ⚙️ How it works

<img alt="How Raabta works: connect your number, feed it what you know, it handles the conversation" src="public/how-it-works.png" />

1. **Connect the number** on the official WhatsApp Business Platform, through Meta's own signup. The shop keeps using the WhatsApp Business app on its phone
2. **Feed it what you know**: price lists, menus, policies and catalogues as PDFs, docs or a website link
3. **It handles the conversation**: answers, quotes, takes the order or booking, confirms the address, and escalates anything it can't handle

## ✨ What it does

<img alt="Raabta features: answers from your documents, Roman Urdu and English, orders, customer list, human handoff" src="public/features.png" />

**In the chat**

- **Grounded answers (RAG)**: retrieves from the business's own documents and answers only from them, so it quotes real prices instead of inventing them
- **Roman Urdu, English, or both in one line**: reads mixed-language chats the way customers actually type
- **Voice notes and photos**: transcribes customer voice notes (ElevenLabs speech-to-text) and reads images, so audio and photo messages get answered too
- **Orders and bookings**: cash on delivery or online; confirms items, address and slot, then writes the order into the business dashboard
- **Human handoff**: when unsure, it says so and passes the name, number and whole thread to staff on WhatsApp or by email

## 🖥️ Inside the dashboard

<sub>The names, orders and numbers in these screens are sample data.</sub>

### The day at a glance

<img alt="Raabta AI dashboard home page with messages by the hour and orders that need attention" src="public/dashboard.webp" />

The dashboard opens on what needs a person first, then what's ready to pack.

### Every order in one list

<img alt="Raabta AI orders list with WooCommerce, WhatsApp, manual and imported orders" src="public/orders.webp" />

- **One list for every source**: WhatsApp, WooCommerce, file uploads and orders added by hand
- **Cash-on-delivery confirmations**: messages the customer to confirm or cancel before anything ships, sends a reminder, and flags the orders nobody answered
- **WooCommerce sync**: orders come in from the store, and status changes, edits and cancellations go back to it
- **Order import**: upload a CSV or Excel file, match the columns, fix the bad rows and import

### From first message to delivered order

<img alt="Raabta AI analytics page showing the path from first message to delivered order" src="public/analytics.webp" />

One chart follows customers from their first message to a delivered order, so it's easy to see where they drop off. There are separate tabs for conversations, sales, appointments, products and knowledge, and the report can be exported.

### Follow-ups that send themselves

<img alt="Raabta AI automations page with follow-ups and appointment reminders on a timeline" src="public/automations.webp" />

- **Follow-ups**: a message goes out when a chat goes quiet, and stops if the customer writes back
- **Appointment messages**: sent before and after a visit, with the exact wording shown on the timeline
- **Google Calendar**: appointments are copied to the owner's own calendar, with a reminder before each one

### And the rest

- **Customer CRM**: every number that messages in, with names, tags and full conversation history, exportable
- **Subscriptions and billing**: plans, upgrades and renewals through Polar

Designed, built and shipped **solo**: product, frontend, backend, AI pipeline, billing and the marketing site. There's a shorter case study on [my portfolio](https://www.webdevkaleem.com/projects/raabta).

## 🛠️ Tech stack

| Layer | Tech |
|---|---|
| Web app, dashboard & site | Next.js, TypeScript, Tailwind CSS |
| Backend & realtime data | Convex |
| Auth | Clerk |
| AI pipeline | TypeScript, Vercel AI SDK, OpenRouter (LLMs), RAG over business documents |
| Speech | ElevenLabs speech-to-text |
| Messaging | WhatsApp Business Platform (Meta Cloud API) |
| Payments | Polar |

## 📍 Status

Live at [raabtaai.com](https://www.raabtaai.com) and open to everyone. WhatsApp runs on Meta's Cloud API, where Raabta is a Tech Provider. Google sign-in is verified, and payments are live through Polar.

---

Built by **[Kaleem Bhatti](https://github.com/webdevkaleem)** · [webdevkaleem.com](https://webdevkaleem.com) · [LinkedIn](https://www.linkedin.com/in/webdevkaleem)
