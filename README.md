<div align="center">

# Anand Jaiswal

**AI engineer — backend systems, full-stack products, and applied ML/RAG.**

[![Portfolio](https://img.shields.io/badge/Portfolio-abstractanand.dev-0f766e?style=for-the-badge)](https://www.abstractanand.dev/)
[![Email](https://img.shields.io/badge/Email-j.anand.dev%40gmail.com-111827?style=for-the-badge&logo=gmail&logoColor=white)](mailto:j.anand.dev@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abstractanand/)
[![LeetCode](https://img.shields.io/badge/LeetCode-_Sterben-ffa116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/_Sterben/)
[![Codeforces](https://img.shields.io/badge/Codeforces--Sterben--1f8acb?style=for-the-badge&logo=codeforces&logoColor=white)](https://codeforces.com/profile/-Sterben-)

</div>

## About me

I'm an Software Engineer interested in building scalable software systems and AI-powered applications, and computer science graduate from IIIT Jabalpur. I build products end to end: interfaces, backend APIs, data pipelines, model orchestration, testing, and deployment.

My recent work focuses on conversational systems, retrieval-augmented generation, hybrid search, and reliable AI services. I enjoy understanding what sits beneath a framework, so several of my projects implement retrieval, chunking, ranking, grounding, and evaluation directly instead of hiding them behind a managed platform.

I care about the parts that turn a demo into dependable software: access control, human approval, deterministic fallbacks, observability, cost limits, privacy, and failure handling.

<img src="https://skillicons.dev/icons?i=python,fastapi,nodejs,ts,react,nextjs,postgres,mongodb,redis,docker,gcp,git,linux&theme=dark" alt="Python, FastAPI, Node.js, TypeScript, React, Next.js, PostgreSQL, MongoDB, Redis, Docker, Google Cloud, Git, and Linux" />

Building with `RAG` · `LangGraph` · `Hybrid Search` · `FastAPI` · `Next.js`

## GitHub stats

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=Dev-an01&theme=tokyonight&hide_border=true" alt="Anand Jaiswal's GitHub contribution streak" />

</div>

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### [FirstWeek](https://github.com/Dev-an01/FirstWeek)

[![Live app](https://img.shields.io/badge/Live%20app-FirstWeek-2563eb?style=flat-square)](https://first-week-blue.vercel.app/)

An onboarding workspace for engineers joining an existing project. It combines project-scoped access, maintained team context, reading paths, and RAG answers with inspectable citations instead of asking a new teammate to reconstruct everything from scattered documents and conversations.

The current curated corpus contains **46 sections across 5 projects**. Recorded checks cover **129 frontend tests**, 13 gateway HTTP checks, 15 RAG API checks, and 16 public-flow checks.

**Stack:** React, Express, FastAPI, Python, PostgreSQL, LangGraph

</td>
<td width="50%" valign="top">

### [AI PR Review Agent](https://github.com/Dev-an01/ai-pr-review-agent)

A GitHub review system that fans a pull-request diff out to four grounded specialists covering security, quality, tests, and documentation. Findings are deduplicated and scored, then either posted or held for human approval based on severity and confidence.

A recorded trial reviewed a **76-chunk repository**, caught critical SQL-injection findings, and routed them to the approval queue. Four specialist calls cost **$0.002247** in that run.

**Stack:** Python, FastAPI, LangGraph, Redis, PostgreSQL, pgvector, Next.js

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [MoneyPlant](https://github.com/Dev-an01/MoneyPlant)

A Telegram-first personal finance tracker for Indian spending patterns. A message such as `dinner 1240` is parsed deterministically, categorized, held in a five-minute correction window, and then reflected in a private dashboard with spending and investment analytics.

The core keeps arithmetic deterministic and sends only ambiguous categorization to an optional AI fallback after masking the amount.

**Stack:** TypeScript, Next.js, Auth.js, PostgreSQL, Drizzle, grammY, Docker

</td>
<td width="50%" valign="top">

### [Movie Enquirer](https://github.com/Dev-an01/movie-enquirer)

[![Live demo](https://img.shields.io/badge/Live%20demo-Streamlit-ff4b4b?style=flat-square&logo=streamlit&logoColor=white)](https://movie-enquirer-byanand.streamlit.app/)

A learning-oriented movie search and RAG system built to make retrieval mechanics visible. It searches **5,000 movies** across **72,909 semantic chunks** using a hand-built BM25 index, MiniLM embeddings, and reciprocal rank fusion before grounding an optional generated answer in the top results.

**Stack:** Python, BM25, Sentence Transformers, NumPy, OpenRouter, Streamlit

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [RAG Builder](https://github.com/Dev-an01/RAG-Builder)

A framework-free PDF RAG learning project built to expose each stage of the pipeline: PyMuPDF extraction, sentence chunking, local embeddings, inspectable CSV persistence, top-5 retrieval, prompt assembly, and Gemini generation.

The committed artifact contains **1,174 chunks**, each with a **768-dimensional** `all-mpnet-base-v2` embedding. Keeping vectors in CSV makes the system easy to inspect, while making the scaling limits of linear retrieval explicit.

**Stack:** Python, PyMuPDF, Sentence Transformers, PyTorch, Pandas, Gemini

</td>
<td width="50%" valign="top">

### [Personal Site](https://github.com/Dev-an01/personal-site)

[![Live site](https://img.shields.io/badge/Live%20site-abstractanand.dev-0f766e?style=flat-square)](https://www.abstractanand.dev/)

A Next.js portfolio, project archive, public technical blog, and private learning-log workspace. Stable project case studies live in version-controlled JSON, while blogs, private notes, and external API caches use MongoDB Atlas.

Local regression measurements improved request throughput by **16.2%** and reduced post-load memory by **11%** without increasing the homepage's first-load JavaScript.

**Stack:** Next.js, React, TypeScript, MongoDB, Mongoose, Tailwind CSS

</td>
</tr>
</table>

## Experience

- **AI Engineer @ Talendy · Tech Japan** — building a production conversational service over LINE with LangGraph, FastAPI, PostgreSQL-backed state, RAG, multi-provider routing, deterministic safety paths, PII redaction, Redis, Celery, and Docker.
- **AI Engineer @ Akatsuki AI Technologies** — shipped a streaming Next.js client used by about **8,200 users across 23,500 sessions**; built provider-agnostic AI APIs, hybrid retrieval, authentication, analytics, integration tests, and CI security checks.
- **Full-Stack Engineer Intern @ AI Talent Force** — built a React/WebRTC client for a real-time AI interview product and a GPU-backed service that converts streamed PCM audio into timestamp-aligned 30 FPS lip-synced video.
- **Application Engineering Intern @ Accenture** — delivered an Android and Python computer-vision system that processed **500+ documents daily at 91.6% extraction accuracy**, reducing manual effort by **60–70%**.

## Selected achievements

- **Co-inventor, Wearable Non-Invasive Asthma Diagnostic System** — Indian patent application `202521069749 A`, published in The Patent Office Journal on 29 August 2025.
- **Winner, ThermaOracle at IIT Roorkee** — placed first among 120 teams with a machine-learning model achieving 3.9 RMSE, 10% better than the second-place solution.

<div align="center">

### Let's build something useful.

[**Portfolio**](https://www.abstractanand.dev/) · [**Email me**](mailto:j.anand.dev@gmail.com) · [**LinkedIn**](https://www.linkedin.com/in/abstractanand/) · [**All repositories**](https://github.com/Dev-an01?tab=repositories)

</div>
