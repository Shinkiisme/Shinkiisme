# ![Lê Quý Phúc · Java backend and multimedia retrieval · HCMUS IT Honors, class of 2028](assets/banner.svg)

<p align="center">
  <img src="https://img.shields.io/badge/Java-B74118?style=flat&amp;logo=openjdk&amp;logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/C%2B%2B-2254A3?style=flat&amp;logo=cplusplus&amp;logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Python-306496?style=flat&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-394960?style=flat&amp;logo=rust&amp;logoColor=white" alt="Rust">
</p>

I’m Phúc, an IT honors student at the **University of Science, VNU-HCM**. I build Java APIs with **Spring Boot** and **PostgreSQL**, make tools for my classmates, and study how people find specific moments in videos.

<p align="center">
  <a href="https://github.com/Shinkiisme/Shinkiisme/raw/refs/heads/main/assets/Le_Quy_Phuc_CV.pdf"><strong>↓ Download CV (PDF)</strong></a>
</p>

## Academic highlights

<table>
  <tr>
    <td width="500"><strong>9.07 / 10</strong> GPA<br>IT Honors, HCMUS</td>
    <td width="500"><strong>11th place</strong> · Potential Award<br>HCMC AI Challenge 2026</td>
  </tr>
  <tr>
    <td><strong>3 papers</strong> · Co-author<br>MMM 2027 and SoICT 2026</td>
    <td><strong>2 consecutive semesters</strong> · 2024–25<br>Academic Encouragement Scholarship</td>
  </tr>
  <tr>
    <td colspan="2"><strong>Top 30</strong> · MoMo Tech Contest 2026 · Student Track · Team ComeForJob</td>
  </tr>
</table>

## Featured projects

### [Lumus](https://github.com/Shinkiisme/Lumus) · A planner for HCMUS students

![Kotlin](https://img.shields.io/badge/Kotlin-6641B5?style=flat&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-087465?style=flat&logo=android&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-394960?style=flat&logo=linux&logoColor=white)

*Where’s my next class, and what’s due tonight?* My university uses three Moodle sites. I started Lumus as a Rust app to sync deadlines across all three. Today it also tracks room changes and exam dates on desktop and Android.

<p align="center">
  <a href="https://lumus-app.vercel.app/#demo">
    <img src="assets/lumus.png" alt="Lumus on desktop and Android showing the next class in E202 and two assignments due tonight">
  </a>
  <br>
  <a href="https://lumus-app.vercel.app/#demo">Demo</a> · <a href="https://github.com/Shinkiisme/Lumus#tải-về">Download</a> · <a href="https://github.com/Shinkiisme/Lumus">Source code</a>
</p>

### [Clarune](https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base) · AI helpdesk

![Spring Boot](https://img.shields.io/badge/Spring_Boot-347637?style=flat&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-306496?style=flat&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-106982?style=flat&logo=react&logoColor=white)

*What happens if one agent accepts a draft just as another discards it?* I built the reply drafting API, used row locks to keep a draft from being applied twice, and tested that race in PostgreSQL. I also evaluated the assistant on 39 cases, including four prompt injection attempts.

<p align="center">
  <img src="assets/clarune.png" alt="Clarune test ticket with the AI draft and its supporting knowledge base article enlarged on the right">
  <br>
  <a href="https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base/pull/21">Pull request</a> · <a href="https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base/blob/3c64305c86113ea7f992e1d0d2c8fb3aa75eaa3b/reports/testing/ai-evaluation.md">Evaluation</a> · <a href="https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base">Source code</a>
</p>

### [VidQuest](https://videobrowsershowdown.org/teams/) · Video search

![FastAPI](https://img.shields.io/badge/FastAPI-087465?style=flat&logo=fastapi&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-2254A3?style=flat&logo=elasticsearch&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-306496?style=flat&logo=typescript&logoColor=white)

*Which way is the train moving?* A single frame can be ambiguous. I built FastAPI image search endpoints and a preview that shows the moments around a match. With a matching timestamp, I can fetch the surrounding frames in one Elasticsearch query.

<p align="center">
  <img src="assets/vidquest.svg" alt="Illustration of three frames showing a train crossing a bridge, with the search match highlighted in the middle">
  <br>
  <a href="https://videobrowsershowdown.org/teams/">Video Browser Showdown</a> · <a href="https://easychair.org/smart-program/SOICT2026/2026-12-04.html#talk:333050">SoICT abstract</a>
</p>

## Research

Our team placed **11th** at the 2026 Ho Chi Minh City AI Challenge with VidQuest. I co-authored three papers on the system under the name **Quy-Phuc Le**.

- **MMM 2027 · Demo track** — Accepted for presentation. We align video search results with the surrounding events.
- **MMM 2027 · Video Browser Showdown** — Accepted. VidQuest 2.0 lets teammates review candidate frames together.
- **SoICT 2026** — Selected for presentation. We study how teams refine the timing and order of events in a video search.
