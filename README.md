<div align="center">

# Ubayd Hattas

**Computer Science, Statistics & Data Science @ University of Cape Town**<br>
I build data products for South Africa and run small, honest research projects on AI evaluation.

[![Website](https://img.shields.io/badge/ubayd.me-151d2b?style=flat-square&logo=googlechrome&logoColor=white)](https://ubayd.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ubayd-hattas/)
[![Email](https://img.shields.io/badge/uhattas@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:uhattas@gmail.com)
[![SA Data Hub](https://img.shields.io/badge/sadatahub.tech-0F766E?style=flat-square&logo=databricks&logoColor=white)](https://sadatahub.tech)
[![Sponsor](https://img.shields.io/badge/Sponsor-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/ubayd-hattas)

</div>

---

## About

I'm a first-year student in Cape Town. Most of what I know I've learned by shipping things: a public statistics site that real people use, population estimates for every ward in South Africa, a course-review and study platform for UCT students, and small research projects in machine learning and AI evaluation.

I care about data you can trace back to its source, software that's useful to people around me, and claims that survive an audit.

**Open to:** internships and research collaborations in data engineering, machine learning and AI evaluation.

## What I'm working on now

<table>
<tr>
<td width="50%" valign="top">

### [SA Data Hub](https://github.com/ubayd-hattas/SA_DataHub)
[sadatahub.tech](https://sadatahub.tech) · solo, since May 2026

South Africa's official numbers, explained where you live. Figures from Stats SA, the Reserve Bank, SAPS, DBE and the IEC, with every statistic traced to its release.

- 213 municipality pages: Census 2011 vs 2022, peer comparisons and 2026 local election results
- Release explainers for inflation and unemployment, plus a release calendar (with `.ics`)
- The build fails if any displayed figure is missing its source, and corrections are logged publicly
- CI runs type-check, lint, Vitest, Python dataset validation and a full build on every PR

`Next.js 16` `TypeScript` `Tailwind` `Recharts` `Python` `Vitest` `Vercel`

</td>
<td width="50%" valign="top">

### [Ward population estimates](https://github.com/ubayd-hattas/sa-ward-population)
[sa-ward-population.vercel.app](https://sa-ward-population.vercel.app) · solo, launched December 2026

A model estimate of the 2022 population of each of South Africa's 4,468 wards, from satellite-derived building data. Not an official statistic and not affiliated with Stats SA.

- LightGBM on 44 features per ward, built from open data in Google Earth Engine and trained on Stats SA's ward figures
- Tested by holding out whole districts: the median estimate differs from Stats SA's figure by 18.0%, against 30.5% for a building-volume baseline
- A 90% interval on every ward. They are wide, and the site says so
- Ward map, ward lookup, and CSV and Parquet downloads with a model card

`Python` `LightGBM` `Polars` `GeoPandas` `Earth Engine` `Next.js` `MapLibre`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### [Kwaai](https://github.com/UbaJaz/kwaai)
UbaJaz · pre-launch

Unofficial course ratings, workload scores and study tools for South African university students, starting at UCT. Not affiliated with any university.

- About 3,160 courses, 1,060 staff and 156 programmes parsed from UCT's ten 2026 handbooks
- Anonymous reviews with `@myuct.ac.za` passwordless sign-in, comment screening, reporting, takedowns and a moderator audit log
- Semester planner (clashes, prerequisites, credits), timetable with calendar feed, marks and DP calculator
- Study timer with heartbeat-verified hours, streaks, opt-in leaderboards, study groups and an installable offline PWA

`Node 22` `Express 5` `SQLite` `JavaScript` `Fly.io`

</td>
</tr>
</table>

## Research and hackathons

| Project | Event | What it found |
|---|---|---|
| **[Building Age Transfer](https://github.com/ubayd-hattas/Data_Science_Hackathon)** | Hack4Dev Data Science Hackathon, Sep 2026 · **won Best Performance under Low Data Conditions** | Random Forest transfer model improved when reuse was selected for its domain relevance rather than by raw embedding similarity. |
| **[Beaten by a Cheap Surface Classifier](https://github.com/UbaJaz/Digital_Minds_Research)** | Apart Research, Digital Minds Sprint, Aug 2026 · with Jaswin | Can an LLM predict its own outputs well enough to judge whether its agent has noticed a prompt-injection attack? |
| **[Evidence Before Erasure](https://github.com/ubayd-hattas/AI_Incident)** | Apart × CeSIA AI Incident Response Sprint, Sep 2026 | Benchmarked snapshot vs event-driven evidence collection on a 29-incident, seven-agent benchmark. |
| **[AfriGuard](https://github.com/ubayd-hattas/AfriGuard)** | Global South AI Safety Hackathon, Jun 2026 | 1,120 red-teaming responses across 7 South African languages and 4 models. V3 replaced keyword matching with rubrics and consensus, cutting false positives. |

## UbaJaz

[UbaJaz](https://github.com/UbaJaz) is the org I run with [Jaswin Chinthala](https://github.com/jaswin-codes) (Mechatronics, UCT), where we build products and research together.

- **[Kwaai](https://github.com/UbaJaz/kwaai):** course reviews and study tools for UCT students (above)
- **[ColorHunt](https://github.com/UbaJaz/Color_Hunt_YC1):** pass-and-play party game where you match real objects to a target colour with your phone camera, scored with CIELAB k-means and CIEDE2000
- **[Digital Minds Research](https://github.com/UbaJaz/Digital_Minds_Research):** our Apart Research sprint project (above)

## Other builds

- **[TaxiGraph](https://github.com/ubayd-hattas/TaxiGraph):** journey planning for Cape Town's minibus taxi network, where every route, stop and fare has to be sourced and verified before it reaches the site
- **[Trafalgar High School website](https://github.com/ubayd-hattas/Project-Trafs):** an unpaid redesign prototype for my old school (I was Head Boy, Class of 2025), built as a proposal for the principal
- **[ubayd.me](https://github.com/ubayd-hattas/Ubayds_Website):** my portfolio and blog. `Next.js` `React` `Framer Motion`

## Skills

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Web**<br>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Data and ML**<br>
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-2980B9?style=flat-square)
![Polars](https://img.shields.io/badge/Polars-0075FF?style=flat-square&logo=polars&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?style=flat-square&logo=geopandas&logoColor=white)
![Google Earth Engine](https://img.shields.io/badge/Google_Earth_Engine-4285F4?style=flat-square&logo=googleearthengine&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square&logo=chartdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Tooling and deployment**<br>
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Fly.io](https://img.shields.io/badge/Fly.io-24175B?style=flat-square&logo=flydotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Practice:** ETL from official releases (Stats SA, SARB, IEC), data provenance and validation, spatial cross-validation and prediction intervals, LLM evaluation and red-teaming, preregistered experiments with audit trails, reproducible pipelines and CI/CD.

---

<div align="center">

Cape Town, South Africa · [ubayd.me](https://ubayd.me) · [LinkedIn](https://www.linkedin.com/in/ubayd-hattas/) · uhattas@gmail.com

</div>
