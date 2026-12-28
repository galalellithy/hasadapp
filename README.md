🌾 HASAD (حَـصـاد) — Offline-First AI AgriTech Platform

![Live Demo
![Architecture
![Languages
HASAD is a multilingual, offline-first, AI-powered agricultural assistant designed to empower small- and medium-scale farmers across Egypt, Europe, and emerging markets. By combining localized agronomy knowledge, real-time meteorological telemetry, financial simulation, and voice-enabled Egyptian dialect NLP, Hasad bridges the digital divide in rural farming communities without requiring expensive hardware or continuous internet connectivity.

🎯 Problem Statement & Motivation

Smallholder farmers face severe operational and financial challenges that existing enterprise AgriTech solutions fail to address:
1. High Cost & Hardware Barriers: Existing European soil and crop monitoring systems cost upwards of €3,000 with steep annual subscriptions, making them inaccessible to everyday farmers.
2. Connectivity Bottlenecks: Cloud-dependent apps fail in remote agricultural fields with weak or unstable cellular data.
3. Language & Literacy Gaps: Most platforms rely on complex dashboards in European languages rather than intuitive, voice-assisted local dialects.
4. Delayed Disease Detection: Late identification of contagious crop diseases (e.g., Wheat Yellow Rust, Rice Blast) leads to devastating yield losses across neighboring farms.

💡 Core Features & Engineering Architecture


1. 💰 Financial Tracker & Yield Forecaster (with Salinity Modeling)

• Tracks seasonal expenses across seeds, irrigation/fuel, fertilizers, and labor.
• Models expected yield and net profit while dynamically adjusting for soil salinity levels (0%, -12%, -25% yield impact).
• Persists farm data locally using browser storage (localStorage / offline architecture) for zero-latency access in the field.

2. 🎛️ "What-If" Agronomic & Financial Decision Simulator

• Allows farmers to simulate the financial trade-offs of modifying chemical fertilizer inputs (±20%) or delaying irrigation schedules before making costly field decisions.

3. 🩺 Crop Doctor (Multimodal Diagnosis & Low-Cost Remedies)

• Supports image capture/upload alongside Egyptian Arabic speech-to-text symptom descriptions.
• Prioritizes economical, active-ingredient-based treatments (e.g., micronized sulfur, potassium soap, targeted systemic fungicides) rather than expensive commercial brands.
• Provides an exact recovery timeline (hours to halt spread, days to full recovery) and reads instructions aloud via Text-to-Speech (TTS) for accessibility.

4. 🚨 Hyper-Local Pest & Disease Radar (5 km Radius)

• Crowdsourced early-warning alert banner that notifies neighboring farmers within a 5 km radius when a contagious outbreak is reported, enabling preventive spraying before the infection spreads.

5. 💧 Smart Irrigation & Live Weather Telemetry

• Integrates live meteorological data (Open-Meteo API) and push notifications to monitor temperature, wind speed, and precipitation probability.
• Automatically delays scheduled irrigation by 3 days when significant rainfall is forecasted, conserving water and preventing root rot.

6. 💬 Dialectal AI Agronomist (Hybrid Offline + Gemini API)

• Features a built-in offline rule-based engine trained on real field problems gathered from Egyptian farmers, seamlessly falling back to Google Gemini AI (via user-configured API key) for open-ended agronomic consultations in rural Egyptian Arabic.

7. 🌍 Built-in Internationalization (i18n)

• Instant switching between Arabic (RTL), English, French, and German (LTR), automatically adapting crop databases, measurement units (Feddan / Hectares), and currencies (EGP / EUR).

🔬 User-Centered Design & Field Validation

Rather than making assumptions in isolation, Hasad was designed using an iterative User-Centered Design (UCD) methodology in collaboration with active Egyptian farmers in Sharqia Governorate. Initial field interviews identified 8 critical local pain points—including Wheat Yellow Rust, Rice Blast, Eggplant Red Spider Mite, Cabbage Worm, Powdery & Downy Mildew, Soil Salinity, and Weak Tillering—which directly shaped the core diagnostic engine and voice-first UI.

🛠️ Tech Stack

• Frontend & UI: Semantic HTML5, Responsive CSS3 (Mobile-First Bottom Navigation), Vanilla JavaScript (ES6+)
• AI & Speech: Web Speech API (Egyptian Arabic STT & TTS), Google Gemini API (gemini-2.5-flash), Edge-ready architecture for TensorFlow Lite / TF.js
• Telemetry & Storage: Open-Meteo REST API, Web Notifications API, Geolocation API, LocalStorage

🗺️ Roadmap

• [x] Phase 1 (MVP): Offline financial calculator, 4-language UI, live weather alerts, and field-validated disease database.
• [x] Phase 2 (Voice & AI Chat): Egyptian dialect voice input/output and hybrid Gemini AI agronomist.
• [ ] Phase 3 (Computer Vision): Training a lightweight MobileNetV3 / YOLOv8-cls model on local Egyptian crop disease datasets for automated leaf image classification.
• [ ] Phase 4 (Mobile Native & Expansion): Packaging into a native Flutter mobile application with SMS fallback alerts for zero-data rural zones.

👨‍💻 Author

Galal Ellithy — Aspiring Computer Science & Artificial Intelligence Researcher
• 🌐 Live Application: github.io
• 💻 GitHub: @galalellithy
