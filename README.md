# SEVA — AI Copilot for India's Invisible Logistics Workforce

> Because India's hardest workers deserve smarter tools too.

---

## 🚨 The Problem

Every day, 1.4 crore tempo and freight drivers wake up across 
India's Tier-2 and Tier-3 cities. They find freight jobs through 
WhatsApp forwards. They accept whatever rate the broker gives — 
because they have no idea what's fair. After every delivery, 
they drive back empty.

No insurance. No credit score. No digital identity.
They are invisible to the formal economy.

**3 core pain points:**

| Problem | Impact |
|---|---|
| No freight rate visibility | Drivers underpaid daily |
| 40% of trips return empty | Direct daily income loss |
| No digital identity | Zero insurance or credit access |

---

## 💡 Our Solution — SEVA

SEVA is a WhatsApp-based AI assistant that works in 
Tamil and Hindi on any basic smartphone. No app to 
download. No English needed. Just WhatsApp. Just their voice.

### 3 AI Layers

**🧠 FairRate AI**
ML model that tells the driver if the offered freight 
rate is fair — based on route, fuel prices, and real-time 
market demand. Delivered via WhatsApp voice in Tamil/Hindi.

**🔄 EmptyMile Eliminator**
Demand forecasting model that automatically matches 
return loads before the driver starts driving back empty. 
Boosts driver income by 30–40%.

**🪪 TrustScore Engine**
Every completed trip is logged and rated — building a 
verifiable digital work history that unlocks insurance 
and micro-credit access for the first time.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React.js (Aggregator Dashboard) |
| Worker Interface | WhatsApp Business API |
| Backend | FastAPI — Python |
| ML Models | Scikit-learn, Facebook Prophet |
| Voice & NLP | Sarvam AI (Tamil & Hindi) |
| Database | PostgreSQL + Redis |
| Cloud | AWS / GCP |
| Other | Twilio, Docker |

---

## 🏗️ System Architecture
```
Worker (WhatsApp Voice)
        ↓
Sarvam AI (Tamil/Hindi NLP)
        ↓
FastAPI Backend
        ↓
ML Engine
(FairRate · EmptyMile · TrustScore)
        ↓
PostgreSQL + Redis
        ↓
Response → Worker (Voice) + Aggregator (Dashboard)
```

---

## 🌱 SDG Alignment

| UN Goal | How SEVA supports it |
|---|---|
| **SDG 8** — Decent Work & Economic Growth | Direct income increase for 1.4Cr workers |
| **SDG 9** — Industry & Innovation | AI reaching India's last-mile workforce |
| **SDG 10** — Reduced Inequalities | Bridges tech gap for unorganized sector |

---

## 🎯 Target Impact — Year 1

- 10,000 drivers onboarded
- ₹4,000/month average income increase per driver
- 40% reduction in empty return trips
- 10,000 families with access to insurance & credit

---


## 📁 Repository Structure
```
SEVA/
├── README.md
├── architecture/
│   └── diagram.png
├── prototype/
│   └── demo.mp4
└── references/
    └── references.md
```



## 📚 References

- NITI Aayog — National Logistics Policy 2024
- IBEF — India Logistics Market Report 2025
- Sarvam AI — [sarvam.ai](https://sarvam.ai)
- Facebook Prophet — [facebook.github.io/prophet](https://facebook.github.io/prophet)
- UN Sustainable Development Goals — [sdgs.un.org](https://sdgs.un.org)
- India Logistics Industry Report — KPMG 2024

---

