# 🩺 Clini-Q — AI-Powered Skincare Platform  

> **Accurate Dermatology, Anytime, Anywhere**  
> _Personalized • Accessible • Smart_

---

## 🧠 Overview  

The skincare industry faces a major challenge in delivering **personalized dermatological care**. Many individuals struggle to understand their unique skin conditions, often leading to ineffective products or worsened skin issues. Visiting dermatologists can be **time-consuming, expensive, or inaccessible**.  

**Clini-Q** aims to solve this by offering an **AI-powered platform** that:  
- 📸 Analyzes **user-uploaded skin images** for potential issues  
- 💆 Generates **personalized skincare routines**  
- 🤖 Provides **AI chatbot-based dermatological guidance**  
- 🌍 Makes **professional-level advice** available anytime, anywhere  

---

## 🚀 Features  

✅ **AI Skin Analysis** – Detect acne, dryness, redness, and other skin conditions  
✅ **Personalized Skincare Routines** – Tailored suggestions based on AI diagnosis  
✅ **Chatbot Guidance** – Instant dermatology advice using AI  
✅ **Secure Data Storage** – MongoDB-powered user data safety  
✅ **Multi-API Integration** – Gemini & Groq AI models for enhanced prediction and conversation  

---

## 🛠️ Tech Stack  

| Layer | Technologies |
|-------|--------------|
| **Frontend** | Next.js, Tailwind CSS, TypeScript |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB |
| **AI Models** | Gemini API, Groq API |
| **Authentication** | NextAuth.js |
| **Hosting** | Localhost / Vercel / Render |

---


## ⚙️ Local Setup  

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/your-username/clini-q.git
cd clini-q
npm install

Create a file named .env.local in the root directory and add the following environment variables:

MONGODB_URI="mongodb://localhost:27017/skindisease"
MONGODB_DB="skindisease"
NEXTAUTH_URL="http://localhost:5173/"
NEXTAUTH_SECRET="YOUR_NEXTAUTH_SECRET"
GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
GROQ_API_KEY="YOUR_GROQ_API_KEY"
NEXT_PUBLIC_API_URL="http://localhost:5173/api"

npm run dev

## 💡 Future Enhancements  

- 🧬 **Integration with certified dermatologists** – Expert-verified recommendations  
- 📊 **Skin progress tracking over time** – Monitor improvements and trends  
- 📱 **Mobile app version (React Native)** – Access Clini-Q on the go  
- 🌈 **Dark mode & multi-language support** – Enhanced accessibility and user experience  
