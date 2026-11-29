# Hi, I'm Ather Sayed 👋

### Software Engineer | B.Sc. Electrical Engineering (2024)

I'm a Software Engineer who has shipped multiple **live, production-deployed** systems: an **AI-powered restaurant management platform** with XGBoost demand forecasting and Gemini LLM integration, an **AI-powered hospital management platform** (FastAPI, React, PostgreSQL, RAG/LLM features), and a real-time **Credit Card Fraud Detection system**. I'm a graduate of **Ain Shams University** (B.Sc. Electrical Engineering — Computer & Systems, 2024) with strong foundations in data structures, algorithms, OOP, and software design — and **13 AI/ML certifications** from Stanford, DeepLearning.AI, and IBM spanning deep learning, computer vision, NLP, and LLMs.

📍 Cairo, Egypt | 🟢 Open to Work

---

### 🚀 Technical Skills

- **Languages:** Python, TypeScript, JavaScript, SQL, HTML5, CSS3
- **Web Development:** React, Vite, Tailwind CSS, shadcn/ui, REST APIs, Responsive Design, Chakra UI, Node.js (basics)
- **Backend & MLOps:** FastAPI, REST APIs, Docker, Docker Compose, PostgreSQL, SQL, Git, GitHub, Linux, CI/CD, Model Deployment
- **Software Engineering:** Object-Oriented Programming, Data Structures & Algorithms, Software Design, Testing, Code Review, Agile/Scrum
- **Machine Learning:** Supervised & Unsupervised Learning, Deep Learning, CNNs, Transfer Learning, Reinforcement Learning, XGBoost, Anomaly Detection, Model Evaluation, Hyperparameter Tuning
- **Computer Vision:** Image Classification, Medical Imaging, OpenCV, Data Augmentation, ONNX Inference
- **Generative AI & NLP:** Large Language Models (LLMs), Generative AI, Transformer Architecture, Foundational Models, NLP, RAG (FAISS)
- **Foundations:** Linear Algebra, Calculus, Probability & Statistics, Data Preprocessing, Feature Engineering
- **Libraries:** TensorFlow, Keras, PyTorch, Scikit-learn, OpenCV, NumPy, Pandas, Matplotlib, Seaborn, Hugging Face

---

### 📊 Featured Projects

- **[AI-Powered Restaurant Management System](https://github.com/ather8/pizza-store)** — [🔗 Live Demo](https://pizza-store-frontend-iota.vercel.app)
  - Full-stack restaurant management platform with JWT authentication and role-based access control across three roles (Admin, Manager, Cashier).
  - **ML layer:** XGBoost demand forecasting model trained on 48,000 real restaurant orders with RandomizedSearchCV hyperparameter tuning — MAE of 1.74 units. Implements recursive 7-day multi-step forecasting with lag features and rolling averages.
  - **LLM layer:** Natural language query interface using Google Gemini with template-based intent classification and three independent security layers including a read-only PostgreSQL user at the database level.
  - Stack: **FastAPI**, **React/TypeScript**, **PostgreSQL**, **XGBoost**, **Gemini API**, **Tailwind CSS**, **Docker** — deployed live on Railway, Vercel, and Supabase.

- **[AI-Powered Hospital Management System](https://github.com/ather8/AI-Powered-Hospital-System)** — [🔗 Live Demo](https://ai-powered-hospital-system.vercel.app/)
  - Full-stack, AI-powered hospital management platform with JWT auth, Google OAuth, and role-based access control across five roles (admin, doctor, nurse, receptionist, patient).
  - Core hospital modules: patients, doctors, appointment scheduling with conflict detection, EMR with audit trail, and line-item billing.
  - AI features: multi-turn triage chatbot, medical report summarization, structured clinical notes, and a RAG-based clinical search pipeline (FAISS + LLM) with OCR document ingestion.
  - Stack: **FastAPI**, **React/TypeScript**, **PostgreSQL**, **Redis**, **Docker Compose** — deployed to production on Vercel, Railway, and Supabase.

- **[FraudWatch AI — Credit Card Fraud Detection System](https://github.com/ather8/Fraud_Detection_System)**
  - End-to-end fraud detection platform: a supervised **XGBoost** model as the primary signal plus an **Isolation Forest** as a secondary anomaly score, served through **ONNX Runtime** behind a **FastAPI** backend. Trained on the 284K-transaction ULB dataset (0.17% fraud) with class weighting and a time-based split to avoid leakage.
  - **Results:** PR-AUC 0.81 on a held-out test set of 142K transactions; deployed threshold tuned to **~85% precision / ~75% recall**.
  - JWT-authenticated scoring API, **WebSocket** live scoring feed, and every prediction persisted to a **PostgreSQL** log for auditing.
  - **Engineering quality:** pytest suite (auth, prediction, audit-log tests) and **GitHub Actions CI** running ruff, pytest, frontend lint/build and Docker image build on every push; pinned dependencies for reproducible model serving.
  - **React + TypeScript + Vite + Tailwind** analyst dashboard; fully containerized with **Docker Compose**.

- **[Game Hub — Game Discovery Web App](https://github.com/ather8/game-hub)** — [🔗 Live Demo](https://game-hub-six-tau.vercel.app/)
  - Responsive, production-deployed web app for discovering games, with dynamic filtering, search, sorting, and platform/genre browsing.
  - Architected reusable, type-safe **React + TypeScript** components and custom hooks, integrating a third-party REST API with loading states and error handling.
  - Styled with **Tailwind CSS** for a clean, modern UI.

- **[Breast Cancer Detection using Deep Learning](https://github.com/ather8/Breast_Cancer_Detection)**
  - Transfer learning pipeline (**VGG16**) with two-phase fine-tuning to detect Invasive Ductal Carcinoma across 280,000+ histopathology image patches, using **OpenCV** preprocessing and data augmentation.
  - Result: **~94% accuracy, 0.99 AUC, ~98% recall** — critical for minimizing missed cancer diagnoses.

---

### 📜 Certified Expertise

#### 🏛️ Stanford & DeepLearning.AI

| Certificate Name | Issuer | Verification |
| :--- | :--- | :---: |
| Supervised Machine Learning | Stanford / DL.AI | [Verify Official Record](https://coursera.org/verify/2M8Y6KVACWCN) |
| Advanced Learning Algorithms | Stanford / DL.AI | [Verify Official Record](https://coursera.org/verify/XGUEQRD9IL53) |
| Unsupervised Learning, Recommenders, RL | Stanford / DL.AI | [Verify Official Record](https://coursera.org/verify/74OLOK7O4GG2) |
| Neural Networks and Deep Learning | DeepLearning.AI | [Verify Official Record](https://coursera.org/verify/MB1901TQOOXL) |

#### 💻 IBM Professional Certifications

| Certificate Name | Issuer | Verification |
| :--- | :--- | :---: |
| Machine Learning with Python | IBM | [Verify Official Record](https://coursera.org/verify/WCZCDDFTHVSC) |
| Introduction to Deep Learning & Neural Networks with Keras | IBM | [Verify Official Record](https://coursera.org/verify/WK40ZAUFNVZU) |
| Deep Learning with Keras & TensorFlow | IBM | [Verify Official Record](https://coursera.org/verify/ZWMFZU5RQ7M7) |
| Introduction to Neural Networks and PyTorch | IBM | [Verify Official Record](https://coursera.org/verify/62ON4TGSHYYZ) |
| Deep Learning with PyTorch | IBM | [Verify Official Record](https://coursera.org/verify/QFF25B5F803I) |
| AI Capstone Project with Deep Learning | IBM | [Verify Official Record](https://coursera.org/verify/2KPR40KM1EYI) |
| Generative AI and LLMs: Architecture and Data Preparation | IBM | [Verify Official Record](https://coursera.org/verify/DS4EY4UONHTL) |
| Gen AI Foundational Models for NLP & Language Understanding | IBM | [Verify Official Record](https://coursera.org/verify/CQUX8QFHP1KV) |

#### 🐳 DevOps & Infrastructure

| Certificate Name | Issuer | Verification |
| :--- | :--- | :---: |
| Docker Training for Absolute Beginners | KodeKloud | [Verify Official Record](https://learn.kodekloud.com/user/certificate/1f969372-5641-40ff-806b-35dae9acf4b9) |

---

### 📫 Connect with me

- **LinkedIn:** [linkedin.com/in/ather-sayed](https://www.linkedin.com/in/ather-sayed)
- **Portfolio:** [ather8-github-io.vercel.app](https://ather8-github-io.vercel.app/)
- **Email:** athersayed8@gmail.com
