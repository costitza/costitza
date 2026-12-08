# Hi, Raul Ababei here

I'm a second-year Computer Science student at the University of Bucharest (FMI) based in Bucharest, Romania. I spend most of my time building full-stack AI tools, training machine learning models, tinkering with robotics, and occasionally dropping down to C++ or Linux shell scripting to see how things work under the hood.

[![raulababei.com](https://img.shields.io/badge/raulababei.com-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://raulababei.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/raul-ababei)
[![Email](https://img.shields.io/badge/ababeiraul13%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ababeiraul13@gmail.com)

---

## Hackathons & Research

- ![Research](https://img.shields.io/badge/Research-6d28d9?style=flat-square) **DFA Extraction from Neural Networks (L\* Algorithm)** — Implemented and presented an active automata learning pipeline (`aalpy`, PyTorch) using Angluin's L\* algorithm with membership and equivalence query oracles to extract interpretable DFAs from trained RNNs at my Formal Languages & Automata course ([dfa-extraction-rnn](https://github.com/costitza/learnai/tree/main/dfa-extraction-rnn)).
- ![2nd Place](https://img.shields.io/badge/2nd%20Place-d97706?style=flat-square) **ITFest Adobe 2026** — Engineered [adreverse](https://github.com/costitza/adreverse), an automated 4-stage competitor ad intelligence and counter-campaign platform with multi-LLM workflows.
- ![4th Place](https://img.shields.io/badge/4th%20Place-0f766e?style=flat-square) **ElevenLabs AI Tinkerers Hackathon (4h)** — Co-developed `.flux` ([dotflox](https://github.com/costitza/dotflox)), a multimodal engineering dashboard using voice-enabled AI agents to explore GitHub PRs, contributors, and meeting transcripts.
- ![International](https://img.shields.io/badge/International-1d4ed8?style=flat-square) **CISPA European Cybersecurity & AI Championship (KTH Stockholm)** — Spent 24 hours building blind-walk dataset inference, model inversion, misclassification analysis, and label anomaly detection solutions ([trustworthy-ai](https://github.com/costitza/learnai/tree/main/trustworthy-ai)).
- ![5th Place](https://img.shields.io/badge/5th%20Place-0f766e?style=flat-square) **HackITall 2026 (The Spice Rush)** — Built a real-time auction bidding, economic modeling, and supply-chain strategy bot in Python and Rust ([hackitall-undefined](https://github.com/costitza/hackitall-undefined)).
- ![10th Place](https://img.shields.io/badge/10th%20Place-334155?style=flat-square) **Nitro NLP / WAICC (2024 & 2025, International)** — Built Romanian NLP classification, NER (RoBERT + CRF), and RoGPT-2 ensembling pipelines ([nitronlp](https://github.com/costitza/learnai/tree/main/nitronlp)).

---

## Projects

Click any project to expand its stack and details.

### AI, Full-Stack & Robotics

<details>
<summary><b>adreverse</b> — Competitor ad intelligence and counter-campaign studio (2nd Place, ITFest Adobe 2026)</summary>

Scrapes competitor ads, breaks down what makes their creative hooks and offers work, spots gaps, and generates frame-by-frame UGC video storyboards through a multi-LLM pipeline.

- **Stack:** TypeScript, Python, Next.js, FastAPI, LangChain, Groq, Apify, Supabase, Clerk
- **Repository:** [github.com/costitza/adreverse](https://github.com/costitza/adreverse)

</details>

<details>
<summary><b>dotflox</b> — Voice-first AI engineering context dashboard (4th Place, ElevenLabs AI Tinkerers)</summary>

Syncs GitHub repositories, pull requests, contributors, and engineering call transcripts into Convex so developers can talk to an AI assistant that actually knows the codebase and recent discussions.

- **Stack:** TypeScript, Next.js, Convex, Clerk, Octokit, AI SDK, ElevenLabs
- **Repository:** [github.com/costitza/dotflox](https://github.com/costitza/dotflox)

</details>

<details>
<summary><b>rippletrace</b> — GraphRAG supply-chain and stock market risk predictor</summary>

Ingests SEC 10-K filings and live financial news into a Neo4j knowledge graph to trace how localized geopolitical or environmental disruptions ripple across companies and tickers.

- **Stack:** TypeScript, Python, Next.js, FastAPI, Neo4j, Cypher, LangChain, SEC-API
- **Repository:** [github.com/costitza/rippletrace](https://github.com/costitza/rippletrace)

</details>

<details>
<summary><b>Quest</b> — Hybrid rover-and-drone robot for search and rescue</summary>

Built a morphing robot from scratch (custom 3D-printed PETG-CF chassis) that switches between a 4-wheeled rover and a quadcopter drone, using YOLOv8n on an Oak-D Pro camera for real-time victim detection and tracking.

- **Stack:** Python, C++, JavaScript, Raspberry Pi, Arduino MEGA, YOLOv8n, Oak-D Pro
- **Repository:** [github.com/costitza/Quest](https://github.com/costitza/Quest)

</details>

<details>
<summary><b>hackitall-undefined</b> — Autonomous bidding and supply-chain bot (5th Place, HackITall 2026)</summary>

Competition bot for *The Spice Rush* combining rank-based auction pricing, live supply-demand estimation, water-filling inventory allocation, and cross-round memory.

- **Stack:** Python, Rust (PyO3)
- **Repository:** [github.com/costitza/hackitall-undefined](https://github.com/costitza/hackitall-undefined)

</details>

<details>
<summary><b>learnai</b> — Deep learning, NLP hackathons, Trustworthy AI & automata extraction</summary>

A collection of my ML experiments and research notebooks: Romanian NLP competitions, Angluin's L* DFA extraction from RNNs, blind-walk dataset inference attacks, and PyTorch CNN/RNN/MLP builds.

- **Stack:** Python, Jupyter Notebook, PyTorch, Hugging Face Transformers, AALpy, scikit-learn
- **Repository:** [github.com/costitza/learnai](https://github.com/costitza/learnai)

</details>

### Systems, Tools & Coursework

<details>
<summary><b>mini-ml-lib</b> — From-scratch C++20 machine learning CLI library</summary>

Built Linear Regression, Logistic Regression, and KNN without ML frameworks, complete with JSON model serialization, CSV batch evaluation, audit logging, and classic OOP design patterns.

- **Stack:** C++20, CMake, Eigen, nlohmann/json
- **Repository:** [github.com/costitza/mini-ml-lib](https://github.com/costitza/mini-ml-lib)

</details>

<details>
<summary><b>nextjs-ababeiraul</b> — Personal Next.js web project</summary>

Web application built with Next.js and TypeScript and deployed on Vercel.

- **Stack:** TypeScript, Next.js, CSS
- **Repository:** [github.com/costitza/nextjs-ababeiraul](https://github.com/costitza/nextjs-ababeiraul) · **Live:** [project-37w7o.vercel.app](https://project-37w7o.vercel.app)

</details>

<details>
<summary><b>amsh_itbi</b> — Custom Linux shell with TTL auto-mounting</summary>

A custom Bash shell that automatically mounts configured storage devices when you access their mountpoints and unmounts them after a configurable period of inactivity.

- **Stack:** Shell (Bash), Linux
- **Repository:** [github.com/costitza/amsh_itbi](https://github.com/costitza/amsh_itbi)

</details>

<details>
<summary><b>udraw</b> — C# Windows Forms drawing app backed by SQL Server</summary>

Desktop painting application with custom canvas controls and SQL Server persistence for saving and loading drawings.

- **Stack:** C#, .NET Windows Forms, SQL Server
- **Repository:** [github.com/costitza/udraw](https://github.com/costitza/udraw)

</details>

<details>
<summary><b>myclasses</b> — University coursework across paradigms</summary>

Ongoing archive of university assignments and exercises spanning logic programming, functional programming, OOP, databases, and low-level systems.

- **Stack:** Prolog, Python, C++, C#, Haskell, R, x86 Assembly, Web
- **Repository:** [github.com/costitza/myclasses](https://github.com/costitza/myclasses)

</details>

---

## Skills

**Languages**

![Python](https://img.shields.io/badge/Python-3730a3?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-3730a3?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-3730a3?style=flat-square&logo=c&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3730a3?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-3730a3?style=flat-square&logo=javascript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-3730a3?style=flat-square)
![PHP](https://img.shields.io/badge/PHP-3730a3?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-3730a3?style=flat-square)
![Cypher](https://img.shields.io/badge/Cypher-3730a3?style=flat-square)
![Bash](https://img.shields.io/badge/Bash-3730a3?style=flat-square&logo=gnubash&logoColor=white)
![Prolog](https://img.shields.io/badge/Prolog-3730a3?style=flat-square)
![Haskell](https://img.shields.io/badge/Haskell-3730a3?style=flat-square&logo=haskell&logoColor=white)
![Assembly](https://img.shields.io/badge/x86%20Assembly-3730a3?style=flat-square)
![R](https://img.shields.io/badge/R-3730a3?style=flat-square&logo=r&logoColor=white)

**AI & Machine Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-6d28d9?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-6d28d9?style=flat-square&logo=huggingface&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-6d28d9?style=flat-square&logo=langchain&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-6d28d9?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-6d28d9?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-6d28d9?style=flat-square&logo=pandas&logoColor=white)
![GraphRAG](https://img.shields.io/badge/GraphRAG-6d28d9?style=flat-square)
![AALpy](https://img.shields.io/badge/AALpy-6d28d9?style=flat-square)
![YOLOv8](https://img.shields.io/badge/YOLOv8-6d28d9?style=flat-square)

**Web, Backend & Data**

![Next.js](https://img.shields.io/badge/Next.js-0f766e?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-0f766e?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0f766e?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-0f766e?style=flat-square&logo=flask&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET-0f766e?style=flat-square&logo=dotnet&logoColor=white)
![Convex](https://img.shields.io/badge/Convex-0f766e?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0f766e?style=flat-square&logo=tailwindcss&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-0f766e?style=flat-square&logo=clerk&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-0f766e?style=flat-square&logo=elevenlabs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f766e?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-0f766e?style=flat-square&logo=supabase&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-0f766e?style=flat-square&logo=neo4j&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-0f766e?style=flat-square)

**Systems, Tooling & Hardware**

![Linux](https://img.shields.io/badge/Linux-b45309?style=flat-square&logo=linux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-b45309?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-b45309?style=flat-square&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-b45309?style=flat-square&logo=cmake&logoColor=white)
![Eigen](https://img.shields.io/badge/Eigen-b45309?style=flat-square)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-b45309?style=flat-square&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino%20MEGA-b45309?style=flat-square&logo=arduino&logoColor=white)
![Oak-D Pro](https://img.shields.io/badge/Oak--D%20Pro-b45309?style=flat-square)

---

## Beyond Code

<details>
<summary><b>Robotics, Honors & Certifications</b></summary>

**Robotics**
- **Kronbot — FIRST Tech Challenge Romania (2022–2024):** Led the mechanical team in Brasov—CAD modeling, rapid prototyping, live match repairs, and integrating hardware with embedded software, qualifying for the 2023 FTC National Championship.

**Honors & Certifications**
- **InfoEducatie National Olympiad** — 3rd Place (2024)
- **Robochallenge International** — Honorable Mention, Freestyle Showcase (2024)
- **CS50's Introduction to Programming with Python** — HarvardX (2025)
- **AI Fundamentals: Foundations for Understanding AI** — IBM (2026)
- **Introduction to Automation** — UiPath (2026)

</details>
