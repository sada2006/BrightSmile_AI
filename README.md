# BrightSmile AI – Autonomous Dental Voice Receptionist

> **📌 Project Type & Deployment Note**  
> Unlike traditional web apps, **BrightSmile AI is a voice-first AI agent with no visual frontend (like React or HTML)**. The only user interface is a **direct phone**. The caller speaks naturally with the AI receptionist, while the backend handles real-time patient checks, slot booking, Google Sheets updates, and Telegram alerts using **n8n**.
>
> **Why this project is demonstrated locally / on test tier:**  
> The free voice tier only allows **less than 5 minutes of total call time**, and purchasing a dedicated public cloud setup with full live telephony and unlimited minutes costs around **₹1,000+**. Because of this, the project is fully functional and tested locally/on test credentials rather than kept on a paid permanent public deployment.
---

## 🌟 Overview

**BrightSmile AI** is an intelligent, 24/7 autonomous voice receptionist engineered for dental clinics. It eliminates missed patient calls, prevents appointment double-booking collisions with dynamic real-time slot checking, recalls past patient visit records, and provides clinic staff with a 1-tap Telegram attendance management loop.

---

## 🏗️ System Architecture & Workflow

1. **Workflow 1 (Real-Time Patient & Slot Verification):**
   * Triggered dynamically during the phone call via Retell Custom Function.
   * Looks up patient records by Patient ID or Name to greet returning patients with their visit history.
   * Validates requested appointment slots against the clinic schedule and dynamically suggests open alternatives if a conflict exists.

2. **Workflow 2 (Post-Call Extraction & Alerting):**
   * Triggered automatically upon `call_ended`.
   * Passes the conversation transcript to **Google Gemini 1.5 Flash** to extract clean, structured booking JSON.
   * Appends the new appointment to Google Sheets with status `Scheduled`.
   * Sends a styled notification card to clinic staff on **Telegram** with interactive inline buttons.

3. **Workflow 3 (Interactive Attendance Lifecycle & EHR Sync):**
   * Listens for staff callback interactions (`✅ Mark Completed` / `❌ Mark No-Show`) on Telegram.
   * Updates appointment status in Google Sheets and refreshes the patient's permanent `Last_Visit` date in the EHR tab.

---

## 🛠️ Technology Stack

* **Voice Conversational Layer:** Retell AI (WebRTC / Inbound Telephony)
* **LLM Engine:** Google Gemini 1.5 Flash (via Google AI Studio)
* **Workflow Automation & Logic:** n8n Cloud (Webhooks, JavaScript Code Nodes, Conditional Routing)
* **Database / Electronic Health Records (EHR):** Google Sheets API
* **Clinic Operations & Alerts:** Telegram Bot API (Interactive Inline Keyboards)

---

## 📋 Features

* **Zero Human Touch Scheduling:** Full conversational booking from greeting to confirmation.
* **Collision Detection:** Automatic prevention of overlapping or double-booked slots.
* **Dynamic Patient History:** Live recall of prior dental visits and notes.
* **Mid-Call Interruption Recovery:** Handles caller changes in dates, times, or intents smoothly.
* **1-Tap Staff Actions:** Front-desk team marks attendance directly inside Telegram without manually editing spreadsheets.

---



### 1. Agent Name / Problem Statement Title
BrightSmile AI – Dental Voice Receptionist

### 2. What problem should it solve?
Dental clinics frequently lose potential patients due to unanswered calls during peak hours and after-work closures. Manual front-desk coordination results in high scheduling errors, double-booked appointments, and tedious routine patient history verification. BrightSmile AI solves this by deploying a 24/7 autonomous voice receptionist that verifies calendar availability in real time, prevents slot booking collisions, instantly pulls patient records, and synchronizes live attendance across clinic databases without human intervention.

### 3. Who will use it? (Target Audience & Stakeholders)
* Dental Patients & Callers seeking 24/7 instant appointment scheduling and queries.
* Clinic Front-Desk Staff & Receptionists looking to automate phone triage and attendance.
* Dental Clinic Owners & Administrators wanting zero dropped calls and full chair utilization.

### 4. What will users give the agent? (Inputs & Modalities)
* Real-time Voice Audio via inbound phone/web calls.
* Spoken Patient Identifiers (Patient ID, Full Name, Contact Number).
* Appointment Requests (preferred date, preferred time slot, treatment reason).
* Staff Telegram Interactive Callbacks (1-tap inline buttons for attendance tracking).

### 5. What information should it use? (Databases, Knowledge Bases & Telemetry)
It uses the BrightSmile Dental database on Google Sheets containing patient profiles, visit history, and scheduled appointments, along with clinic working hours, treatment service types, and real-time telephony call metadata streamed via Retell AI.

### 6. What decisions should it make? (Autonomous Logic & Reasoning)
It decides whether a caller is a new or returning patient, detects appointment double-booking collisions, calculates and suggests alternative open slots, handles mid-sentence rescheduling interruptions, and updates post-visit attendance records.

### 7. Which tools may be needed? (APIs, Frameworks, LLMs & Libraries)
Retell AI for conversational voice handling, Google Gemini 1.5 Flash for dialogue entity extraction, n8n Cloud for workflow routing and JavaScript logic, Google Sheets API for the database, and the Telegram Bot API for interactive staff alerts.

### 8. What should happen step by step? (Agent Execution Pipeline)
1. Caller dials the clinic number and speaks with the Retell AI voice receptionist.
2. AI captures the patient ID and triggers an n8n webhook to look up patient history from Google Sheets.
3. AI checks the requested appointment date and time against existing bookings to prevent double-booking.
4. AI confirms the slot or suggests alternative available times if the requested slot is taken.
5. Once the call ends, Retell sends the transcript to a second n8n workflow where Gemini LLM extracts booking details.
6. n8n appends the new appointment row into the Google Sheets database.
7. n8n dispatches an instant summary card with interactive buttons (Mark Completed / Mark No-Show) to the clinic's Telegram bot.
8. Staff taps Mark Completed on Telegram after the visit, triggering an n8n callback to update the patient's permanent Last_Visit date in the database.

### 9. What should the final result be? (Output & Deliverable)
An autonomous end-to-end voice receptionist system that achieves zero-human-touch appointment scheduling, conflict-free database synchronization in Google Sheets, instant Telegram notification cards with interactive attendance buttons, and automatic patient visit history updates.

### 10. How will you know it is useful? (Impact & Success Metrics)
Reduces missed patient booking calls by 100% via 24/7 autonomous answering, cuts staff scheduling workload by 80%, achieves zero double-booking errors through real-time calendar verification, and accelerates post-visit attendance tracking to a single tap on Telegram.

### 11. What can go wrong, and what should a person check? (Failure Modes & Human Verification)
Risk of incorrect patient name or date extraction due to poor audio quality or heavy caller accents. Human check: Staff verifies the structured Telegram alert against the call transcript and can manually edit the Google Sheet if details are misheard before appointment confirmation.

## 🚀 Live Demo & Endpoints

* **EHR Database:** Google Sheets (`BrightSmile_Dental_DB`)  https://docs.google.com/spreadsheets/d/1GPH7Us7rAL3HFnqnexxRtjZItPbwCgSWyaNpsau53X0/edit?usp=sharing 
* **Staff Notification Bot:** Telegram (`@AgriOfficer_Alerts_Bot`)
