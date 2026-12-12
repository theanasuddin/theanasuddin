👋 **Hi, I'm Anas**

#### I love to code!

![I love to code!](https://raw.githubusercontent.com/theanasuddin/theanasuddin/main/banner.jpg)

A **data & software engineer** based in **Tampere, Finland**. I recently completed an **MSc in Data Science** at **[Tampere University](https://www.tuni.fi/en)**, minor in **Software, Web & Cloud Technologies**, where my thesis built a metadata-driven, LLM-assisted engine that integrates heterogeneous EV charging data on **Apache Spark**.

With **over four years** of professional experience, I've delivered enterprise systems for clients in **Finland** and **Japan**, modernized legacy platforms and built research-grade data pipelines. My work blends **clean architecture**, **precise problem-solving** and a strong sense of **design & aesthetics**, so that systems not only work efficiently but feel _intuitively right_.

**Open to data engineering, software engineering and applied AI roles.**\
[Portfolio](https://anas-uddin.vercel.app/) · [CV](https://anas-uddin.vercel.app/anas_uddin_cv.pdf) · [LinkedIn](https://www.linkedin.com/in/theanasuddin)

----------

## **What I Do**

- **Data engineering:** metadata-driven pipelines on Apache Spark, Delta Lake and Unity Catalog, canonical data models and integration of heterogeneous sources
- **Backend & full-stack:** Java, Spring Boot, Angular, React and Python services, REST APIs and reporting
- **Applied AI:** LLM-assisted data mapping, retrieval-augmented generation (RAG) and guardrails against prompt injection
- **Modernization:** migrating legacy PowerBuilder systems to Java Spring Boot
- **Collaboration:** Agile delivery in cross-cultural teams across Finland and Japan

----------

## **Featured Projects**

#### **SECHA EV Charging Data Interoperability Framework**

_Research · Master's thesis_\
The system behind my thesis, split into three repositories: a vendor-agnostic ingestion layer, a metadata repository that holds all transformation knowledge as validated config-as-code, and a generic engine that turns raw vendor data into one canonical Delta Lake table on Spark. Onboarding a new data source means writing configuration, not code.\
**Tech:** Python, Apache Spark, Delta Lake, Unity Catalog, Pydantic, JSON Schema, YAML, pytest, Mistral AI, NVIDIA NIM\
**Links:** [Ingestion](https://github.com/secha-project/secha-ingestion) · [Metadata (config-as-code)](https://github.com/secha-project/secha-metadata) · [Transform engine](https://github.com/secha-project/secha-transform)

#### **AI Profile Assistant**

_Personal_\
A security-first AI assistant that answers questions about my profile and refuses everything else. Every message passes a five-layer guard pipeline built against prompt injection, any free-tier Gemini model can be swapped in with a flag, and it ships as both a terminal CLI and a Next.js web chat.\
**Tech:** Python, Google Gemini API, FastAPI, Next.js, TypeScript, Tailwind CSS, pytest, Ruff, mypy, GitHub Actions\
**Links:** [Live demo](https://anas-uddin-ai.vercel.app/) · [Source code](https://github.com/theanasuddin/Gemini-Context-Guard)

#### **MovieLens 1M: Recommender Systems**

_Academic · Team of 3_\
A reproducible recommendation framework on the MovieLens 1M dataset. We implemented collaborative filtering, matrix factorization, Bayesian Personalized Ranking (BPR), EASE and content-based filtering from scratch, then evaluated the trade-offs between accuracy, diversity and catalog coverage.\
**Tech:** Python, NumPy, pandas, SciPy, scikit-learn, Matplotlib, pytest\
**Links:** [Source code](https://github.com/theanasuddin/movielens-recsys)

#### **EduChat: Smart AI Tutor**

_Academic · Team of 6 · Test Manager_\
An AI learning assistant inside Tampere University's Plussa LMS, combining a retrieval-augmented generation (RAG) pipeline with an on-premises LLM. Over six Scrum sprints and a QA sprint, we shipped the EduLens teacher dashboard, a better chat exercise workflow and multi-format file support, and grew the automated test suite to around 500 tests. I owned the test strategy, automated testing and documentation, plus feature work on public chat usability.\
**Tech:** React, TypeScript, Material UI, Django, Django REST Framework, PostgreSQL, pgvector, Docker, Jest, React Testing Library, LTI

#### **Smart Road Weather Dashboard**

_Academic_\
A web platform that combines real-time data from Digitraffic and the Finnish Meteorological Institute (FMI) to show live road, traffic and weather conditions across Finland, with interactive maps, traffic cameras, forecasts, safety alerts and historical analytics.\
**Tech:** React, Redux, Material UI, Recharts, Leaflet, Spring Boot, Docker, Digitraffic, FMI and Open-Meteo APIs\
**Links:** [Source code](https://github.com/theanasuddin/Smart-Road-Weather-Dashboard)

#### **Cannon Craze**

_Personal_\
A minimal neon-noir arcade cannon game. Pull, aim, release. Built for desktop and Android.\
**Tech:** Processing, Java, Android\
**Links:** [Play online](https://cannoncraze.vercel.app/) · [Source code](https://github.com/theanasuddin/CannonCraze)

**More:** [typeRage](https://theanasuddin.github.io/typeRage/) · [Yahtzee™](https://github.com/theanasuddin/Simplified-Version-of-Yahtzee) · [Stationery Shop Management](https://github.com/theanasuddin/Stationary-Shop-Management) · [All repositories](https://github.com/theanasuddin?tab=repositories)

----------

## **Professional Experience**

### **Research Assistant (Data Engineering) · [Tampere University](https://www.tuni.fi/en)**

**Tampere, Finland · Full-time · May&nbsp;2026&nbsp;– Nov&nbsp;2026**

Master's thesis research in the [Database Systems Research Group](https://dbs-research.github.io/) for [SECHA](https://www.tuni.fi/en/tau/research/scaling-ev-charging-solutions-new-values-and-services-collaboration-networks-secha), a €4M [Business Finland](https://www.businessfinland.fi/en/) co-innovation project with [VTT](https://www.vttresearch.com/en) and [LUT University](https://www.lut.fi/en) on scalable, interoperable EV charging ecosystems.

- Built and deployed a metadata-driven interoperability framework on the university's Apache Spark, Delta Lake and Unity Catalog platform, integrating 3 structurally different sources into one canonical table
- Designed a canonical data model for EV charging and power quality measurements from the needs of 7 SECHA stakeholders
- Kept all vendor-specific logic in validated configuration: 8 of 11 tested source changes needed only a configuration edit, while the legacy pipeline needed compiled code for 4 and could not express 2 at all
- Transformed 72M+ source records into 359M standardized rows, with complete record accounting and idempotent reloads
- Benchmarked local and commercial LLMs on drafting data mappings: documenting a source's naming conventions raised accuracy from 38–56% to 78–84%

### **Software Engineer · [BJIT Ltd.](https://bjitgroup.com/)**

**Dhaka, Bangladesh · Full-time · Oct&nbsp;2021&nbsp;– Jun&nbsp;2025**

Built and modernized enterprise systems for clients in Finland and Japan.

- Named **Best Performer of the Year (2023–2024)**
- Delivered critical modules for **[Fikuro ERP](https://www.fikuro.fi/)**, an ERP platform for Finnish manufacturing SMEs under [Visma](https://www.visma.fi/), with Java, Spring Boot, Angular, MariaDB, RabbitMQ and JasperReports
- Migrated **[Mealkun](https://mealkun.jp/)**, a school meal management system used across Japan, from PowerBuilder to Spring Boot and Angular for [GCC](https://www.gcc.co.jp/), and added reporting features
- Led the reporting and API migration of **RIMS**, a laboratory chemical management system for [Shin-Etsu Chemical](https://www.shinetsu.co.jp/en/)
- Kept delivery on time and code quality high through testing, peer reviews and CI/CD across Finnish and Japanese teams

### **IT Executive · DVL Denim Ltd.**

**Dhaka, Bangladesh · Part-time · Mar&nbsp;2021&nbsp;– Sep&nbsp;2021**

- Built a headless NAS server with Raspberry Pi, Samba and Ubuntu, giving the team low-cost, scalable shared storage
- Developed and maintained the company website and improved internal networking

----------

## **Publications**

#### **A Decision Support Demonstrator for Planning Electric Vehicle Charging Infrastructures**

_ICICT 2027, London, UK · Springer LNNS · Accepted for oral presentation_\
An open, browser-based tool for early EV charging site planning that compares uncontrolled and smart charging under identical assumptions, revealing whether a site is limited by grid capacity, charger availability or concentrated demand. Co-authored with the SECHA research team.\
**Links:** [Preprint (PDF)](https://anas-uddin.vercel.app/icict_2027_ev_charging_decision_support_demonstrator.pdf) · [Source code](https://github.com/secha-project/secha-ev-charging-data-demonstrator)

----------

## **Education**

### **[Tampere University](https://www.tuni.fi/en), Finland**

**MSc in Data Science** · Minor in Software, Web & Cloud Technologies · 2025&nbsp;– 2026\
Thesis: _Design and Evaluation of a Metadata-Driven, LLM and Configuration-Based Transformation Engine for Heterogeneous EV Charging Data Integration_

### **[North South University](https://www.northsouth.edu/), Bangladesh**

**BSc in Computer Science & Engineering** · CGPA 3.56 / 4.00 (Cum Laude) · 2015&nbsp;– 2020

----------

## **Technical Skills**

- **Languages:** Python, Java, SQL, TypeScript, JavaScript, Scala, R, C, Processing
- **Data engineering:** Apache Spark (PySpark), Delta Lake, Unity Catalog, Databricks, Apache Parquet, Pydantic, JSON Schema
- **Backend & web:** Spring Boot, FastAPI, Node.js, Angular, React, Next.js, Astro, Tailwind CSS
- **Databases & messaging:** PostgreSQL, MariaDB, MySQL, MongoDB, RabbitMQ
- **Machine learning & AI:** PyTorch, scikit-learn, pandas, NumPy, Jupyter, Google Gemini, Mistral AI
- **DevOps & testing:** Docker, GitHub Actions, Jenkins, Vercel, Linux, pytest, Jest
- **Tools:** Git, Jira, Confluence, JasperReports, IntelliJ IDEA, VS Code, Postman, uv, LaTeX
- **Legacy:** PowerBuilder

----------

## **Certifications & Awards**

- **International Advancement Scholarship** (€1,500) · Tampere University · 2026
- **50% Tuition Fee Scholarship** · Tampere University · 2026–2027
- **[Best Performer of the Year](https://drive.google.com/file/d/1YRxjtloVRXxqRICq7MUid4YDt8NCfuEB/view?usp=sharing)** · BJIT Ltd. · 2023–2024
- **IELTS Academic** · Band 7.0 · 2023
- **[Java Gold Badge (5★)](https://www.hackerrank.com/profile/theanasuddin)** · HackerRank · 2023
- **Google FooBar Challenge** · All levels completed · 2023
- **[Scrum Team Member Accredited Certification™](https://www.scrum-institute.org/badges/14713464368134)** · International Scrum Institute · 2022
- **Cum Laude** · North South University
- **Regional Champion** · [BdMOC Mathematical Olympiad](https://matholympiad.org.bd/) · 2009

----------

## **Volunteer Experience**

### **Student Ambassador & Content Crew · [Tampere University](https://www.tuni.fi/en)**

**Tampere, Finland · Part-time · Sep&nbsp;2025&nbsp;– Present**

I create content and answer applicants' questions to help prospective international students choose Tampere University, sharing authentic stories of study and life in Finland.

**Featured Works**

- _[From Dhaka to Tampere: The Day I Finally Said “Yes” to My Dream](https://blogs.tuni.fi/studentambassadors/tampere-university/from-dhaka-to-tampere-the-day-i-finally-said-yes-to-my-dream/)_ (blog post)
- _[A Love Letter to Tampere](https://blogs.tuni.fi/studentambassadors/studentlife/a-love-letter-to-tampere/)_ (blog post)
- _[Finnish Friendships 101](https://blogs.tuni.fi/studentambassadors/studentlife/finnish-friendships-101/)_ (blog post)
- _[Humans of TAU](https://www.instagram.com/tampereuni/p/DSaS-B0ir8X/)_ (Instagram carousel)
- _[Finnish Phrases You'll Actually Use](https://www.instagram.com/reel/DUSq3ukCPX9/)_ (Instagram reel)

### **International Student Tutor · [Tampere University](https://www.tuni.fi/en)**

**Tampere, Finland · Part-time · Aug&nbsp;2026&nbsp;– Dec&nbsp;2026**

Onboarding support for incoming exchange students: arrival and practical questions, Finnish student life and connecting with the university community.

### **Conference Assistant · [ECER 2026](https://eera-ecer.de/conferences/ecer-2026-tampere)**

**Tampere, Finland · Aug&nbsp;2026**

Helped run the European Conference on Educational Research, with 3,600+ participants from more than 80 countries: reception, wayfinding, room preparation and technical support during sessions.

----------

## **Beyond Code**

- **Languages:** English (fluent, C1) · Bengali (native) · Finnish (elementary, A2) · Hindi (basic)
- **Interests:** fitness, nutrition, design & aesthetics, photography, music and lifelong learning

----------

## **Connect with Me**

- **Portfolio:** [anas-uddin.vercel.app](https://anas-uddin.vercel.app/)
- **LinkedIn:** [linkedin.com/in/theanasuddin](https://www.linkedin.com/in/theanasuddin)
- **Research:** [Google Scholar](https://scholar.google.com/citations?user=3hUiSfsAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0003-7191-2787)
- **Ask my AI assistant:** [anas-uddin-ai.vercel.app](https://anas-uddin-ai.vercel.app/)
- **Photography:** [anas-uddin-photography.vercel.app](https://anas-uddin-photography.vercel.app/)
