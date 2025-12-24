# 🤖 AI-Powered Voice & Web Appointment Booking System

An enterprise-grade automation ecosystem that orchestrates **n8n**, **Google Gemini**, **Twilio**, and **ElevenLabs** to provide a seamless appointment booking experience via both web and real-time voice calls.

##  Website Demo
![image1](Voice_to_appointment_booking.png)

## n8n workflow
![image1](Voice_to_appointment_booking1.png)

---

## 🚀 High-Level Overview
This system is an AI-driven orchestration layer designed to automate the end-to-end scheduling process. It handles natural language understanding (NLU), checks real-time availability in Google Calendar, and manages bookings without human intervention. 

**Key Capabilities:**
* **Omnichannel:** Supports US-based Twilio phone numbers (Voice) and Frontend Webhooks (Web).
* **Intelligent Routing:** Distinguishes between checking availability and final booking intents.
* **Real-time Synthesis:** Uses ElevenLabs for human-like voice interactions during calls.
* **Conflict Resolution:** Ensures zero double-bookings through direct Google Calendar API integration.

---

## 🛠️ Tech Stack
* **Orchestration:** [n8n](https://n8n.io/) (Low-code workflow automation)
* **LLM (Brain):** [Google Gemini Pro](https://ai.google.dev/) (NLU and structured data extraction)
* **Telephony:** [Twilio](https://www.twilio.com/) (US Phone Number & Programmable Voice)
* **Voice AI:** [ElevenLabs](https://elevenlabs.io/) (Conversational AI & TTS)
* **Storage/Calendar:** [Google Calendar API](https://developers.google.com/calendar)
* **Custom Logic:** Node.js / JavaScript

---

## 📐 Workflow Architecture



### 1. Entry Point & Trigger
The workflow is triggered via a **Webhook Node**. It accepts JSON payloads from:
* **Web Frontend:** Direct API calls.
* **Voice Backend:** Audio-to-text data processed via ElevenLabs/Twilio.

### 2. Intent Classification (The Decision Engine)
A **Switch Node** acts as the primary router. Using the initial user input, it categorizes the request into:
* **Route A:** Availability Check (e.g., "When are you free tomorrow?")
* **Route B:** Appointment Creation (e.g., "Book me in for Friday at 3 PM.")

### 3. Logic Validation & AI Processing
* **IF Node:** Determines if the user provided a specific date or a general timeframe (e.g., "next week").
* **Google Gemini Chat Model:** Extracts entities from natural language.
    * *Input:* "I want an appointment this Friday evening."
    * *Output (via Structured Output Parser):* `{ "date": "2025-01-17", "timePreference": "evening" }`

### 4. Calendar Integration & Slot Processing
* **Google Calendar Node:** Queries the calendar for existing "Busy" events.
* **Aggregate Node:** Compiles available gaps into a clean, readable format for the AI to present back to the user (e.g., 10:00 AM, 11:30 AM).
* **Free Slot Logic (IF Node):** A safety check that triggers a "No slots available" message if the calendar is full, preventing a dead-end user experience.

### 5. Final Execution & Response
* **Create Event Node:** Finalizes the booking in Google Calendar.
* **JavaScript Node:** Custom scripts format the final confirmation string to ensure it sounds natural when read by the Voice AI.
* **Webhook Response:** Returns the final confirmation to the source (Web or Voice).

---

## 📞 Voice Integration Details (Twilio + ElevenLabs)
The system leverages a **Twilio US Phone Number** to make the automation accessible to mobile users:
1.  **Call Inbound:** User dials the Twilio number.
2.  **Voice Processing:** ElevenLabs handles the conversational flow, sending text transcripts to our n8n webhook.
3.  **Real-time Response:** n8n processes the request and sends back the text-to-speech response, which ElevenLabs speaks back to the caller in a high-fidelity, human voice.

---

## 💻 Frontend Integration
The system is fully "Headless." Any frontend (React, Vue, or simple HTML) can communicate with the **n8n Webhook**. 
* **Live Updates:** Shows available slots in real-time.
* **Click-to-Call:** Integrated button to trigger the Twilio voice agent directly.

---

## 🏁 Closing Statement
This project demonstrates the power of **AI Orchestration**. By combining NLU, telephony, and calendar APIs, I have built a production-ready tool that solves the "scheduling friction" for small businesses and US-based service providers. It is scalable, handles errors gracefully, and provides a multi-modal user experience.

---
*Created by [Your Name] - 2025*