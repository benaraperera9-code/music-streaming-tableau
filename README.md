<a id="top"></a>
<h1 align="center">🎧 Global Music Streaming Analytics: Tableau Dashboard & Story</h1>

<div align="center">

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge) ![Group project](https://img.shields.io/badge/Group%20project-lightgrey?style=for-the-badge)

<i>Tableau dashboard and story on global music streaming: market growth by country, platform competition, how long hits last and artist concentration.</i>

[🎥 Video walkthrough](#video) • [📌 Overview](#overview) • [🔄 How I worked](#process) • [📊 Key findings](#findings) • [🖼️ Screenshots](#screenshots) • [📁 Files](#files)

</div>

![Global streaming dashboard](images/01-dashboard.jpg)

---

<a id="video"></a>

## 🎥 Video walkthrough

**⚡ Quick preview** (plays automatically)

![Dashboard preview](images/00-preview.gif)

**▶️ Full walkthrough** (press play)



https://github.com/user-attachments/assets/8e8dae23-9ec8-494e-af7d-5606b46f3753



---

<a id="overview"></a>

## 📌 Overview

Where is music streaming growing, **which platforms win in each country**, how long does a hit last, and how much does listening depend on a **few superstar artists**?

<table>
<tr><td>🗂️ <b>Data</b></td><td>Three related tables: streaming data, tracks and artists</td></tr>
<tr><td>🛠️ <b>Tools</b></td><td>Tableau (Tableau Public)</td></tr>
<tr><td>👤 <b>Type</b></td><td>Group project, NSBM Green University</td></tr>
</table>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="process"></a>

## 🔄 How I worked

```mermaid
flowchart LR
    S0["📥 3 tables"]
    S1["🔗 Relationships"]
    S2["🧮 Calculated fields"]
    S3["📊 6 worksheets"]
    S4["🖥️ Dashboard"]
    S5["📖 Story"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
```

👇 **Click each step to see the details**

<details>
<summary><b>🔗 Step 1: Data model</b></summary>
<br>

Joined the **streaming, tracks and artists** tables with relationships

</details>

<details>
<summary><b>📊 Step 2: Six analyses</b></summary>
<br>

| Worksheet | Question |
|---|---|
| 🌍 Global Expansion Trajectories | How have streams grown by country, 2018–2025? |
| ⚔️ Platform Battlegrounds | Which platforms and genres lead in each country? |
| ⏳ The Shelf-Life of a Hit | How do streams change in the years after release? |
| ⏱️ Engagement vs Track Length | Does track length affect total listening? |
| 📉 Platform Decay Velocity | How quickly do streams fade on each platform? |
| ⭐ The Superstar Skew | How concentrated are streams among top artists? (**Pareto**) |

</details>

<details>
<summary><b>🖥️ Step 3: Dashboard & story</b></summary>
<br>

- An interactive dashboard with **genre, platform and country filters**
- A Tableau **Story** that walks through the findings step by step

</details>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="findings"></a>

## 📊 Key findings



| | Finding |
|---|---|
| ⏳ | Most tracks **peak within 1–3 years** of release and fade to almost nothing by **year 8** |
| 📉 | Streams decline on **every platform** over time, at broadly similar speeds |
| ⭐ | A small group of artists accounts for a **large share of total streams** (Pareto) |
| ⏱️ | Most tracks are **150–260 seconds** long; a few hits (e.g. *Glass Glass*, *Mirage Nova*) get far more total minutes |
| 🌍 | Platform and genre mix varies widely between countries |

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="screenshots"></a>

## 🖼️ Screenshots

👇 **Click a title to show or hide each screenshot**

<details open>
<summary><b>📸 Global streaming dashboard</b></summary>
<br>

![Global streaming dashboard](images/01-dashboard.jpg)

</details>

<details open>
<summary><b>📸 The shelf-life of a hit</b></summary>
<br>

![The shelf-life of a hit](images/02-shelf-life-of-a-hit.jpg)

</details>

<details>
<summary><b>📸 The superstar skew (Pareto)</b></summary>
<br>

![The superstar skew (Pareto)](images/03-superstar-skew.jpg)

</details>

<details>
<summary><b>📸 Platform decay velocity</b></summary>
<br>

![Platform decay velocity](images/04-platform-decay.jpg)

</details>

<p align="right"><a href="#top">⬆️ Back to top</a></p>

<a id="files"></a>

## 📁 Files

| File | What it is |
|---|---|
| `Global_Music_Streaming.twbx` | Tableau packaged workbook (open with Tableau Public or Desktop) |
| `data/Music_Streaming_Dataset.zip` | Streaming, tracks and artists tables |

<p align="right"><a href="#top">⬆️ Back to top</a></p>

---

<p align="center">
  <b>Benara Perera</b> · Business Analytics undergraduate, NSBM Green University<br>
  <a href="https://www.linkedin.com/in/benara-perera-06a13433a/">LinkedIn</a> •
  <a href="https://benaraperera9-code.github.io">Portfolio</a> •
  <a href="https://github.com/benaraperera9-code">More projects</a>
</p>
