# Hi, Raul Ababei here

I'm a second-year Computer Science student at the University of Bucharest (FMI). Most of what I build is web apps that use AI for something practical, usually with Next.js and FastAPI. I also like training and fine-tuning models, tinkering with robots, and occasionally dropping down to C++ or Bash to see how things work under the hood.

[![raulababei.com](https://img.shields.io/badge/raulababei.com-0f172a?style=flat-square&logo=googlechrome&logoColor=white)](https://raulababei.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/raul-ababei)
[![Email](https://img.shields.io/badge/ababeiraul13%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ababeiraul13@gmail.com)

---

## My main interests

### AI tools

I like building web apps where AI takes over something that would be slow or boring to do by hand, like going through long reports or keeping up with what changed in a project. I work on the whole app, from the interface to the part that talks to the models.

- [adreverse](https://github.com/costitza/adreverse) looks at your competitors' ads, explains why they work and drafts ideas for yours.
- [rippletrace](https://github.com/costitza/rippletrace) reads news and company filings to show how a problem at one company can reach others.
- [dotflox](https://github.com/costitza/dotflox) keeps up with your GitHub repos and calls, so you can just ask what's going on, out loud.

### Fine-tuning & research

I enjoy training and fine-tuning models, and understanding why they behave the way they do. So far I've worked mostly with language models for Romanian, like BERT and GPT-2, using Hugging Face and PyTorch for training and pandas for preparing the data.

- **[DFA extraction](https://github.com/costitza/learnai/tree/main/dfa-extraction-rnn):** a small research project where I trained a neural network to recognize a pattern, then extracted the rule it had learned as an automaton.
- **[WAICC 2026](https://github.com/costitza/learnai/tree/main/nitronlp/waicc2026):** an international NLP hackathon where my team placed 10th. We fine-tuned Romanian BERT models to tell whether a president really answered an interview question.
- **[CISPA European Championship](https://github.com/costitza/learnai/tree/main/trustworthy-ai):** a 24-hour hackathon in Stockholm about AI and cybersecurity. I learned how models can be attacked and how they can leak information about their training data, for example by checking whether certain images were used to train them.

### Robotics

I've been interested in robotics since high school, where I designed and 3D printed parts, assembled robots and connected the hardware to the software. What I enjoy most is taking an idea from a sketch to a robot that works.

- [Quest](https://github.com/costitza/Quest) is a search and rescue robot I built with a friend. It drives on four wheels, unfolds its arms to fly like a drone and uses a camera to spot people.

---

## Projects

Click any project to expand its stack and details.

### AI, Full-Stack & Robotics

<details>
<summary><b>adreverse</b> — Competitor ad intelligence and counter-campaign studio</summary>

Scrapes competitor ads, breaks down what makes their creative hooks and offers work, spots gaps, and generates frame-by-frame UGC video storyboards through a multi-LLM pipeline.

- **Stack:** TypeScript, Python, Next.js, FastAPI, LangChain, Groq, Apify, Supabase, Clerk
- **Repository:** [github.com/costitza/adreverse](https://github.com/costitza/adreverse)

</details>

<details>
<summary><b>dotflox</b> — Voice-first AI engineering context dashboard</summary>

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
<summary><b>hackitall-undefined</b> — Benjamin, a bidding and trading bot for SAP's challenge at HackITall 2026</summary>

In the game, teams bid on shops, buy stock and set prices through an API. My bots are in `benjamin/`: they started with simple rules, then got a local simulator with beam search, a Rust version for the slow parts, and a solver that plans supplies for all the shops at once.

- **Stack:** Python, Rust (PyO3), HiGHS
- **Repository:** [github.com/costitza/hackitall-undefined](https://github.com/costitza/hackitall-undefined)

</details>

<details>
<summary><b>learnai</b> — My machine learning notebooks</summary>

Where I keep everything I try: the NLP hackathons, [turning an RNN into an automaton](https://github.com/costitza/learnai/tree/main/dfa-extraction-rnn), [finding names and places in Romanian text](https://github.com/costitza/learnai/blob/main/nitronlp/learning_tasks/ronec-tokenclassification.ipynb), checking whether a model was trained on certain images (from the CISPA championship), and small CNNs, RNNs and MLPs in PyTorch.

- **Stack:** Python, PyTorch, Hugging Face Transformers, pandas, scikit-learn, AALpy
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

## What I work with

**AI & machine learning**

![PyTorch](https://img.shields.io/badge/PyTorch-6d28d9?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-6d28d9?style=flat-square&logo=huggingface&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-6d28d9?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-6d28d9?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-6d28d9?style=flat-square&logo=langchain&logoColor=white)
![Fine-tuning](https://img.shields.io/badge/Fine--tuning-6d28d9?style=flat-square)
![GraphRAG](https://img.shields.io/badge/GraphRAG-6d28d9?style=flat-square)
![YOLOv8](https://img.shields.io/badge/YOLOv8-6d28d9?style=flat-square)

**Web & data**

![Next.js](https://img.shields.io/badge/Next.js-0f766e?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-0f766e?style=flat-square&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0f766e?style=flat-square&logo=tailwindcss&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0f766e?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-0f766e?style=flat-square&logo=flask&logoColor=white)
![ASP.NET](https://img.shields.io/badge/ASP.NET-0f766e?style=flat-square&logo=dotnet&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-0f766e?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0f766e?style=flat-square&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-0f766e?style=flat-square)
![Supabase](https://img.shields.io/badge/Supabase-0f766e?style=flat-square&logo=supabase&logoColor=white)
![Convex](https://img.shields.io/badge/Convex-0f766e?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-0f766e?style=flat-square&logo=neo4j&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3730a3?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-3730a3?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-3730a3?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-3730a3?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3730a3?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-3730a3?style=flat-square&logo=javascript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-3730a3?style=flat-square)
![PHP](https://img.shields.io/badge/PHP-3730a3?style=flat-square&logo=php&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-3730a3?style=flat-square&logo=gnubash&logoColor=white)
![Haskell](https://img.shields.io/badge/Haskell-3730a3?style=flat-square&logo=haskell&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-3730a3?style=flat-square)

**Tools & hardware**

![Linux](https://img.shields.io/badge/Linux-b45309?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-b45309?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-b45309?style=flat-square&logo=docker&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-b45309?style=flat-square&logo=cmake&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-b45309?style=flat-square&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-b45309?style=flat-square&logo=arduino&logoColor=white)
![3D printing](https://img.shields.io/badge/3D%20printing-b45309?style=flat-square)

---

## Beyond Code

<details>
<summary><b>Robotics, hackathons & certifications</b></summary>

**Robotics**
- **Kronbot — FIRST Tech Challenge Romania (2022–2024):** Led the mechanical team in Brasov—CAD modeling, rapid prototyping, live match repairs, and integrating hardware with embedded software, qualifying for the 2023 FTC National Championship.

**Hackathons**
- **ITFest Adobe 2026**: 2nd place, with [adreverse](https://github.com/costitza/adreverse)
- **ElevenLabs AI Tinkerers**: 4th place, with [dotflox](https://github.com/costitza/dotflox)
- **HackITall 2026**: 5th place, with [hackitall-undefined](https://github.com/costitza/hackitall-undefined)
- **Nitro NLP / WAICC 2026**: 10th place
- **CISPA European Cybersecurity & AI Championship**: took part in the 24-hour hackathon at KTH Stockholm

**Honors & Certifications**
- **InfoEducatie National Olympiad** — 3rd Place (2024)
- **Robochallenge International** — Honorable Mention, Freestyle Showcase (2024)
- **CS50's Introduction to Programming with Python** — HarvardX (2025)
- **AI Fundamentals: Foundations for Understanding AI** — IBM (2026)
- **Introduction to Automation** — UiPath (2026)

</details>
