# Hey, I'm Ajay 👋

### AI Engineer × Product Builder

**I build intelligent software that solves real problems.** I design and build AI-powered products, scalable applications and developer-focused systems, from idea to deployment.

- 🎓 B.Tech (Honours) in Computer Science & Engineering, AI & ML specialization, at **RV University, Bangalore** (2023–2027)
- 🚀 Currently building **[VidyaTid](https://vidyatid.in)**, an AI learning platform, and **[ARI Sync](https://ajaytn.in/work/ari-sync)**, a real-time AI coaching engine
- 🔍 Exploring LLM and RAG systems
- 💼 **Open to SDE / AI-ML roles**
- 🗣️ English · Kannada · Telugu

🌐 Portfolio and full case studies: **[ajaytn.in](https://ajaytn.in)**

---

## ⚡ What I build

**🧱 Software Engineering: systems & backends**  
FastAPI backends, PostgreSQL data models, queues and real-time pipelines over WebSockets and WebRTC, with React and Next.js front ends on top, so one person can carry a feature from the database to the screen.

**🧠 AI / Machine Learning: models & evaluation**  
I train and evaluate models for vision and language, and build LLM systems that are checked before they are trusted. When a model scores well on its own data and worse on new data, I report the lower number.

**🚀 Product Engineering: idea to users**  
I take an idea from a problem statement to something people use: scope it, clean the data, build it and deploy it. I built VidyaTid and lead its development, and with my team I shipped Raitha Mitra for farmers.

---

## 🛠 Tech stack

**Frontend:** React · Next.js · TypeScript · JavaScript · Tailwind CSS · Three.js · Streamlit · WebAssembly  
**Backend & APIs:** Python · FastAPI · Flask · REST APIs · WebSockets / Socket.IO · WebRTC · Celery · C++  
**AI / ML / LLM:** LLMs & RAG · PyTorch · TensorFlow / TF Lite · Hugging Face Transformers · scikit-learn · OpenCV · MediaPipe · Ollama (local LLMs) · LangChain · NLP  
**Data:** PostgreSQL · pgvector · Redis · ChromaDB · DuckDB · SQLite · MongoDB · SQL  
**Cloud, DevOps & Hardware:** Docker · Kubernetes · Cloudflare · Git / GitHub · Raspberry Pi · ESP32 · Arduino / Embedded · KiCad · Blockchain / Web3

---

## 🔥 Projects

Ranked as on [ajaytn.in/work](https://ajaytn.in/work). Every project links to its full case study.

### 1. [ARI Sync](https://ajaytn.in/work/ari-sync) · Real-time AI coaching engine `BUILDING`
Turns a tutorial video into an interactive coaching session: a webcam follows your body, your joint angles are measured against the trainer's, and a spoken correction arrives before the rep is over. Every model runs on one local machine, with no paid cloud AI.
- 🎯 Design targets: **~30 FPS** pose tracking · **2.5 ms** form check · **1.9 s** from error to first spoken word
- 👥 Team of 4 · Jan 2026 – May 2026
- 🧰 Python · FastAPI · MediaPipe · React · TypeScript · PostgreSQL · Ollama · WebSockets · Celery · Redis · faster-whisper · WebAssembly

### 2. [VidyaTid](https://ajaytn.in/work/vidyatid) · AI tutor for NEET prep `LIVE` · 🌐 [vidyatid.in](https://vidyatid.in)
An AI-powered learning platform that prepares students for NEET with a tutor whose answers are drawn from the NCERT textbooks, a timed mock-test engine and a bilingual (English and Hindi) question bank.
- 📊 **39,385** questions in the cleaned bank · **340,692** broken glyphs repaired · mixed-language entries **2,236 → 0**
- 👥 Lead Developer · Team of 3 · Dec 2025 – present
- 🧰 Python · FastAPI · PostgreSQL · Redis · pgvector · ChromaDB · LLMs · RAG · Next.js · Cloudflare

### 3. [Live3D](https://ajaytn.in/work/live3d) · Live 3D reconstruction from any camera `BUILT`
Accepts video from a phone browser, a file upload, a drone or a CCTV feed and grows a 3D model of the scene as the camera moves, then produces a refined, metric-scale model, all on one workstation with no cloud GPU.
- 📊 Live delay under 1 s on **34 / 36** benchmark datasets · **0.47 s** median live delay · **0.08%** best camera-path error (TUM)
- 🔬 Research project
- 🧰 Python · PyTorch (Apple MPS) · OpenCV · Depth Anything 3 · GTSAM · Open3D · FastAPI · WebRTC · three.js · Blender

### 4. [LawVerse](https://ajaytn.in/work/lawverse) · Legal NLP for Indian courts `RESEARCH`
A research platform for Indian law and a study of meaning drift across 231,908 court judgments. Fixing four silent pipeline defects cut the concepts flagged as drifting from 22 to 1.
- 📊 **231,908** judgments · **22 → 1** drifting concepts after the fixes · **115,537** cases in the citation graph
- 👥 RV University CSE capstone · team project
- 🧰 Python · PyTorch · Hugging Face Transformers · BGE-large-en-v1.5 · legal-RoBERTa · FastAPI · Next.js · React · Flutter · Gemini

### 5. [AI Employees](https://ajaytn.in/work/ai-employees) · Role-based AI agents with certified answers `BUILT`
A shared runtime hosting five AI employees for finance, data analysis, HR, QA and DevOps. Deterministic engines supply every number and rule, and an answer is certified only after checks pass and a reviewer from another model family signs off.
- 📊 **246 / 250** analyst questions correct (tuned set, no blind set yet) · **68 / 68** certified answers correct · **0 / 554** planted-bad finance documents marked ready
- 🚀 Startup project
- 🧰 Python · FastAPI · Next.js 16 · React 19 · PostgreSQL · DuckDB · Docker · Kubernetes · MCP · hosted & local LLMs

### 6. [Textegrity](https://ajaytn.in/work/textegrity) · AI-text detection, robustness and plagiarism `BUILT`
An eight-detector ensemble that asks whether an AI wrote a text, whether that verdict survives rewriting, and whether it was copied.
- 📊 **97.86%** on held-out rows from the training pool · **55.7%** on text from newer models (the number to trust) · **93.57%** plagiarism cross-encoder accuracy
- 👥 RV University course project · team of 4 with a faculty guide
- 🧰 Python · PyTorch · Hugging Face Transformers · sentence-transformers · scikit-learn · MinHash · FastAPI · opus-mt

### 7. [AI Raitha Mitra](https://ajaytn.in/work/raitha-mitra) · Agricultural intelligence for farmers `LIVE` · 🌐 [Live app](https://raitha-mitra-85ej.onrender.com/)
"Farmer's friend" in Kannada: a farmer photographs a leaf, a CNN picks the disease from 38 classes across 14 crops, and the app gives advice in Kannada or English. We presented it as a poster at RV University's AI SoCSE Day.
- 📊 **38** disease classes across **14** crops · **87,867** leaf images · **83%** smaller model after TF Lite conversion
- 👥 Team of 4 · Jan 2024 – Apr 2024
- 🧰 Python · TensorFlow · TensorFlow Lite · OpenCV · Flask · PostgreSQL · Gemini AI

### 8. [AI Contract Copilot](https://ajaytn.in/work/ai-contract-copilot) · Generative AI contract analysis `SHIPPED`
A contract analysis engine that reads legal documents the way a lawyer does: extracting clauses, flagging risk, tracking obligations and drafting counter-proposals.
- ✨ Clause extraction · risk detection & scoring · semantic search over contracts · obligation tracking
- 🧑‍💻 Independent build
- 🧰 Python · FastAPI · LLMs · pgvector · PostgreSQL · Redis

### 9. [Creeper X](https://ajaytn.in/work/creeper-x) · AI-driven quadruped robot `SHIPPED`
A bio-inspired spider robot for hazardous spaces, with onboard vision and Wi-Fi teleoperation on a Raspberry Pi 4, followed by a four-layer controller board designed to replace its breakout modules.
- 📊 **8**-servo robot build · **142** components on 89 nets (board designed, not yet fabricated) · 4-layer 100 × 100 mm board · **3 × 5 A** independent power rails
- 👥 Team of 3 · Jan 2025 – May 2025
- 🧰 Python · Raspberry Pi · OpenCV · TensorFlow Lite · Embedded · KiCad · SKiDL · ESP32 · PCA9685

### 10. [OpenFunds](https://ajaytn.in/work/openfunds) · Crowdfunding with ML insight `SHIPPED`
A crowdfunding web app where creators list campaigns with a Bitcoin testnet address, with ML that estimates a campaign's chance of success and catches copied campaigns.
- ✨ Logistic regression + random forest success predictor · MiniLM near-duplicate detection · Docker image with Kubernetes deployment files
- 🧑‍💻 Independent build
- 🧰 Python · Streamlit · SQLite · scikit-learn · sentence-transformers (MiniLM) · Docker · Kubernetes · Blockchain · Web3

---

## 🏆 Achievements

- 🥇 Qualified for the **State-Level OpenAI Academy × NxtWave Buildathon 2025**

## 📜 Certifications

- **Affective Computing**, NPTEL (IIT Madras & IIIT Delhi) · Elite · 87%
- **Design & Implementation of Human-Computer Interfaces**, NPTEL (IIT Guwahati) · 12-week
- **Programming in Modern C++**, NPTEL (IIT Kharagpur) · 12-week

---

## 📫 Let's connect

[![Portfolio](https://img.shields.io/badge/Portfolio-ajaytn.in-22d3ee?style=for-the-badge&logo=googlechrome&logoColor=white)](https://ajaytn.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ajaykumartn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ajaykumartn/)
[![Email](https://img.shields.io/badge/Email-tnajaykumar563%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/mail/?view=cm&fs=1&to=tnajaykumar563%40gmail.com)

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=ajaykumartn&show_icons=true&theme=tokyonight&hide_border=true)
