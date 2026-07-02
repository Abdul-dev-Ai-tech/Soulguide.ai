# 🌟 SoulGuide AI: Holistic Mental Health & Spiritual Guidance Platform

SoulGuide AI is a specialized, privacy-first companion web application designed to bridge the gap between modern psychotherapy and spiritual healing. Powered by advanced AI semantics, the platform offers users a calming, distraction-free environment to navigate emotional distress, anxiety, and mental health challenges using Cognitive Behavioral Therapy (CBT) principles integrated with authentic Islamic guidance from the Quran and Hadith.

---

## 🚀 Key Features

* **Empathetic AI Companion:** Implements a specialized context-aware engine focused entirely on mental support, active listening, and spiritual counseling.
* **Three-Tier Response Framework:** Every chatbot response is structurally organized into three healing layers: **Empathy** (mental validation), **Divine Wisdom** (authentic Quranic or Hadith context), and **Spiritual Remedy** (actionable steps and CBT-based cognitive re-framing).
* **Semantic Context Matching:** Instead of rigid keyword searches, the application translates user feelings and Roman Urdu text into high-dimensional embedding vectors to dynamically map and fetch the closest contextually relevant Quranic verses and Ahadith.
* **Privacy-First Design & Guest Mode:** Users can leverage a seamless "Guest Mode" allowing up to 4 interactions stored inside client-side cached browser storage (`LocalStorage`) before requiring a secure account.
* **Secure Authentication:** Lightweight, friction-free login built using Supabase OTP module with custom developer backdoors (`123456`) designed explicitly for rapid evaluation during live exhibitions.
* **Voice Integration:** Built-in multilingual Text-to-Speech (TTS) using native web speech tools to read out responses to users seeking auditory peace.

---

## 🛠️ Tech Stack & Architecture

### Frontend
* **Core Framework:** React.js with TypeScript (for compile-time type safety and solid architecture)
* **Styling & UI:** Tailwind CSS (featuring a dark frosted glassmorphic theme designed to induce calmness)
* **Animations:** Framer Motion (for fluid transitions and lightweight rendering)

### Backend & Core AI
* **Database & Auth:** Supabase PostgreSQL Serverless Backend
* **AI Orchestration:** Google Gemini 3 Flash Preview (configured via strict system prompts and custom guardrails)
* **Client-Side Storage:** Browser `LocalStorage` for fast fallback, configuration metrics, and caching data loops to ensure a 0% lag interface.

---

## 📊 System Architecture Flow

1. **User Input:** User submits an emotional query or problem (supports English, Urdu Script, and Roman Urdu).
2. **Intent Analysis & Embedding Mapping:** The custom prompt model gauges the emotional baseline while semantic structures map queries against remote databases.
3. **Data Grounding:** Instead of relying on raw LLM generation (which causes hallucinations), data is dynamically fetched from verified endpoints:
   * **Quran Database:** Hosted via Al Quran Cloud API (`api.alquran.cloud`)
   * **Hadith Database:** Managed via verified Open-Source Hadith API routers
4. **Response Delivery:** Outputs are formatted into structured markdown sheets utilizing the Three-Tier framework.

---

## ⚙️ Installation & Local Setup

Follow these steps to run the project locally on your machine:

### 1. Clone the Repository
```bash
git clone [https://github.com/YOUR_USERNAME/soulguide-ai.git](https://github.com/YOUR_USERNAME/soulguide-ai.git)
cd soulguide-ai
git clone [https://github.com/YOUR_USERNAME/soulguide-ai.git](https://github.com/YOUR_USERNAME/soulguide-ai.git)
cd soulguide-ai
