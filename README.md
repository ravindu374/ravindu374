<h1 align="center">Hi 👋, I'm Ravindu Lakshan</h1>

<h3 align="center">
AI / ML Engineer · Data Engineer · LLM Agents · Computer Vision
</h3>

<p align="center">
  Final-year Electronic &amp; Telecommunication Engineering undergraduate · University of Moratuwa, Sri Lanka
</p>

<p align="center">
  <a href="https://github.com/ravindu374">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&pause=1000&color=58A6FF&center=true&vCenter=true&random=false&width=700&lines=Building+LLM+agents+that+run+as+services;Multi-agent+systems+over+A2A+and+MCP;RAG%2C+text-to-SQL+and+LoRA+fine-tuning;ETL+pipelines+in+Microsoft+Fabric" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://portfolio-jade-tau-5v6ew062d0.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/ravindu-lakshan-247a30284/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/ravindu374?tab=followers"><img src="https://img.shields.io/github/followers/ravindu374?label=Followers&style=for-the-badge&logo=github&color=24292F" alt="GitHub followers" /></a>
  <img src="https://komarev.com/ghpvc/?username=ravindu374&style=for-the-badge&color=blue&label=PROFILE+VIEWS" alt="Profile views" />
</p>

---

## About Me

- 🤖 I build **AI systems and the data pipelines underneath them**: LLM agents, RAG, text-to-SQL, parameter-efficient fine-tuning and computer vision.
- 💼 Completed a six-month **Data Engineer internship at Dialog Axiata PLC**, building production ETL pipelines in Microsoft Fabric over nationwide telecom data.
- 📜 **Microsoft Certified: Fabric Data Engineer Associate (DP-700).**
- 🛠️ I care about making models run as reliable services: tested, containerised, observable and safe to automate.
- 🔭 Open to **AI/ML engineering, data engineering and data science** roles.

## Experience

**Data Engineer Intern · Dialog Axiata PLC** — Network Analytics and Automation Division · *Dec 2025 – May 2026*

- Built and maintained **ETL pipelines in Microsoft Fabric**, ingesting telecom data from Lakehouses, SQL databases and cloud storage into analytics-ready tables.
- Re-engineered notebook workflows into **parameter-driven backfilling pipelines**, and automated data retention with validated deletion pipelines.
- Supported model training and real-time / batch inference endpoints in **Azure Machine Learning Studio** for a cellular energy-saving prediction project.
- Delivered geo-spatial tables (**PostgreSQL**) and network maps (**QGIS**) for planning teams, plus **Power BI** KPI dashboards.

## Featured Projects

### 🚨 [Multi-Agent Incident Response](https://github.com/ravindu374/multi-agent-incident-response)

An on-call system for a data platform. A controller routes each incident to specialist LLM agents (network, data, infrastructure, security) served over the **A2A protocol**, merges their proposals into the lowest-expected-loss repair plan, and holds risky fixes for human approval.

- Agents read evidence only through read-only **MCP** servers; every fix must pass an **MCP execution gateway** with signed tickets, a kill switch and a tamper-evident audit log.
- An experience memory in PostgreSQL learns which agents to trust from verified outcomes, cutting agent calls per incident by **~71%** at unchanged plan quality (synthetic benchmark of 1,400 incidents).
- Durable **LangGraph** runs that survive a restart, a **FastAPI** service with a live **Next.js** dashboard, three Docker containers and **391 tests** under GitHub Actions CI.

`Python` `A2A` `MCP` `LangGraph` `Ollama` `FastAPI` `Next.js` `PostgreSQL` `Docker`

### 🗄️ [Autonomous Data Analyst](https://github.com/ravindu374/autonomous-data-analyst)

Ask a PostgreSQL database questions in plain English. The system finds the relevant tables with RAG, writes the SQL with a local Llama 3, runs it and explains the result.

- Schema retrieval with **LlamaIndex + ChromaDB**, so only relevant tables enter the prompt; an LLM-feedback retry loop repairs failed SQL, including multi-table JOINs.
- Hardened for LLM-written SQL: a **read-only PostgreSQL role**, read-only transactions with a statement timeout, and a row cap on a server-side cursor.
- FastAPI backend, Next.js chat frontend, ChromaDB in its own container, full stack on Docker Compose.

`Python` `LlamaIndex` `ChromaDB` `Ollama` `FastAPI` `Next.js` `PostgreSQL` `Docker`

### 🧠 [LoRA / DoRA Fine-Tuning for Vision and Tool Calling](https://github.com/ravindu374/lora-dora-vlm-toolcalling)

*Two-person university assignment.*

- Fine-tuned **SmolVLM-256M** on TextVQA five ways: LoRA at r=4 came within 4 pp of full fine-tuning using **0.15% of the parameters**, and DoRA's claimed pattern did not transfer to the vision encoder — reported as a negative result.
- Turned **Qwen2.5-0.5B** into a tool-calling agent with LoRA: task success 65% → **84%**, correct abstention on no-tool requests 42% → **100%** on held-out data.

`PyTorch` `Hugging Face` `PEFT` `Google Colab`

### More Projects

| Project | What it does | Tech |
|---|---|---|
| [RAG Chatbot](https://github.com/ravindu374/rag-chatbot) | Retrieval-augmented QA built stage by stage without a framework: chunking, embeddings, FAISS search and TinyLlama generation, all local on GPU. | Python, FAISS, Transformers |
| [SAM2 Object Removal](https://github.com/ravindu374/Vision-Based-Object-Removal-Application-using-SAM2) | Click an object to remove it: SAM2 point-prompt segmentation plus Telea inpainting, no retraining. | Python, SAM2, OpenCV |
| [Wireless Signal Classification](https://github.com/ravindu374/Wireless-Signal-Classification) | Residual 1D CNN that classifies modulation schemes from raw I/Q samples (RadioML 2016.10a); >70% accuracy above 10 dB SNR. | TensorFlow / Keras |
| [Customer Churn Prediction](https://github.com/ravindu374/Customer-Churn-Prediction) | Imbalanced-data pipeline; Logistic Regression chosen on recall (79%) because a missed churner is the costly error; an ANN reached 81% accuracy. | scikit-learn, Keras |
| [LearnHub](https://lms-sooty-three.vercel.app/) · *live* | Deployed learning platform with student and admin dashboards; initial bundle cut by ~86% with code splitting. | React, Express, PostgreSQL |
| [EngineerFlow](https://engineer-flow.vercel.app) · *live* | Project and task manager on async FastAPI, with PostgreSQL for core data and MongoDB for activity logs. | FastAPI, Next.js, MongoDB |
| [Medibox](https://github.com/ravindu374/Smart-Medication-Management-System) | ESP32 medication box: storage sensors, NTP-synced alarms, servo shading and MQTT telemetry to Node-RED. | ESP32, C++, MQTT |

## Skills

| Area | Tools |
|---|---|
| **Machine Learning** | PyTorch · TensorFlow/Keras · scikit-learn · Hugging Face Transformers · PEFT (LoRA/DoRA) · OpenCV · NumPy · Pandas |
| **LLMs & Agents** | RAG · LlamaIndex · LangGraph · ChromaDB · FAISS · Ollama · A2A protocol · Model Context Protocol · structured outputs |
| **Data & Cloud** | Microsoft Fabric · PySpark · Spark SQL · Delta Lake · Azure ML Studio · PostgreSQL · MongoDB · Power BI · QGIS |
| **Engineering & MLOps** | FastAPI · Docker / Compose · GitHub Actions · pytest · Next.js · React · Node.js / Express · Git |
| **Embedded & Comms** | ESP32 / Arduino · MQTT · Node-RED · GNU Radio · BladeRF SDR · MATLAB |

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,c,ts,js&theme=dark" />
  <br />
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv&theme=dark" />
  <br />
  <img src="https://skillicons.dev/icons?i=fastapi,nextjs,react,nodejs,express&theme=dark" />
  <br />
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,docker,githubactions,azure&theme=dark" />
  <br />
  <img src="https://skillicons.dev/icons?i=git,linux,arduino,matlab,latex&theme=dark" />
</p>

## Certifications

- **Microsoft Certified: Fabric Data Engineer Associate (DP-700)** — Microsoft, 2026 · [certificate](https://lnkd.in/p/gbvfyVds)
- **Machine Learning Specialization** — Stanford University & DeepLearning.AI, 2025
- **Neural Networks and Deep Learning** — DeepLearning.AI, 2026 · [certificate](https://coursera.org/share/27b37700a89aaa4e454a5912c4358383)
- **Fundamentals of NLP and Transformers** — NVIDIA, 2026 · [certificate](https://coursera.org/share/28b8366c6fdffce52c789846cca2190b)
- **CCNA** — Cisco Networking Academy · [badge](https://www.credly.com/users/ravindu-lakshan.07015ae8)

## GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=ravindu374&show_icons=true&include_all_commits=true&theme=github_dark&hide_border=true" alt="GitHub stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ravindu374&layout=compact&langs_count=8&theme=github_dark&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ravindu374&theme=github-dark-blue&hide_border=true" alt="GitHub streak" />
</p>

## Connect

<p align="center">
  <a href="mailto:rgravindul@gmail.com"><img src="https://img.shields.io/badge/Email-rgravindul%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/ravindu-lakshan-247a30284/"><img src="https://img.shields.io/badge/LinkedIn-Ravindu_Lakshan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://portfolio-jade-tau-5v6ew062d0.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-ravindu--lakshan-111827?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
</p>

<p align="center">
  <i>Building reliable AI systems, one experiment at a time.</i>
</p>
