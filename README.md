# ![Lê Quý Phúc · Java backend and multimedia retrieval · HCMUS IT Honors, class of 2028](assets/banner.svg)

<p align="center">
  <img src="https://img.shields.io/badge/Java-B74118?style=flat&amp;logo=openjdk&amp;logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/C%2B%2B-2254A3?style=flat&amp;logo=cplusplus&amp;logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/Python-306496?style=flat&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-394960?style=flat&amp;logo=rust&amp;logoColor=white" alt="Rust">
</p>

I'm Phúc, an IT honors student at the **University of Science, VNU-HCM**. I work mostly in Java with **Spring Boot** and **PostgreSQL**. Outside of backend work, I build tools for my classmates and study how people search for events in videos.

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
    <td><strong>Dean’s List</strong> · 2024–25<br>Faculty of Information Technology, HCMUS</td>
    <td><strong>Top 30</strong> · MoMo Tech Contest 2026<br>Student Track · Team ComeForJob</td>
  </tr>
</table>

## Featured projects

### [Lumus](https://github.com/Shinkiisme/Lumus) · A planner for HCMUS students

![Kotlin](https://img.shields.io/badge/Kotlin-6641B5?style=flat&logo=kotlin&logoColor=white) ![Android](https://img.shields.io/badge/Android-087465?style=flat&logo=android&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-394960?style=flat&logo=linux&logoColor=white)

I started Lumus because our assignments at HCMUS were scattered across three Moodle sites. The first version was a Rust desktop app that put all my deadlines on one screen. Now students can check room changes and exam dates there too, on desktop or Android.

<p align="center">
  <a href="https://lumus-app.vercel.app/#demo">
    <img src="assets/lumus.png" alt="Lumus on desktop and Android showing the next class in E202 and two assignments due tonight">
  </a>
  <br>
  <a href="https://lumus-app.vercel.app/#demo">Demo</a> · <a href="https://github.com/Shinkiisme/Lumus#tải-về">Download</a> · <a href="https://github.com/Shinkiisme/Lumus">Source code</a>
</p>

### [Clarune](https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base) · AI helpdesk

![Spring Boot](https://img.shields.io/badge/Spring_Boot-347637?style=flat&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-306496?style=flat&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-106982?style=flat&logo=react&logoColor=white)

I built the Spring Boot API that drafts replies and the React panel where support agents review them. I tested the assistant on 39 support questions, including four prompt injection attempts.

When two agents open the same ticket, a row lock prevents them from applying the same draft twice. One of my PostgreSQL tests simulates an agent accepting a draft just as another discards it.

<p align="center">
  <img src="assets/clarune.png" alt="Clarune test ticket with the AI draft and its supporting knowledge base article enlarged on the right">
  <br>
  <a href="https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base/pull/21">Pull request</a> · <a href="https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base/blob/3c64305c86113ea7f992e1d0d2c8fb3aa75eaa3b/reports/testing/ai-evaluation.md">Evaluation</a> · <a href="https://github.com/thanhbinh55/AI-Powered-Helpdesk-Knowledge-Base">Source code</a>
</p>

### [VidQuest](https://videobrowsershowdown.org/teams/) · Video search

![FastAPI](https://img.shields.io/badge/FastAPI-087465?style=flat&logo=fastapi&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-2254A3?style=flat&logo=elasticsearch&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-306496?style=flat&logo=typescript&logoColor=white)

Our team placed **11th** at the 2026 Ho Chi Minh City AI Challenge with VidQuest. I built the FastAPI endpoints for searching videos by image.

It's hard to tell which way the train is moving from the middle frame alone. I added a preview of the frames before and after each match. When the timestamp is accurate, a single Elasticsearch query fetches them all.

<p align="center">
  <img src="assets/vidquest.svg" alt="Illustration of three frames showing a train crossing a bridge, with the search match highlighted in the middle">
  <br>
  <a href="https://videobrowsershowdown.org/teams/">Video Browser Showdown</a> · <a href="https://easychair.org/smart-program/SOICT2026/2026-12-04.html#talk:333050">SoICT abstract</a>
</p>

## Research

I'm listed as **Quy-Phuc Le** on three papers about VidQuest.

I attended **SoICT 2026** in Ho Chi Minh City on December 4 and 5. Our paper, selected for presentation in session 4E, describes how teammates review a sequence of video search results and adjust the timing of each match.

**MMM 2027** accepted two of our papers. The demo paper looks at how context from the full video helps locate an event. In the **Video Browser Showdown** paper, we describe how teammates share and review search results in VidQuest 2.0.
