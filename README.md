# 🎵 Spotify Analytics Dashboard
---

## 📎 Dashboard Preview

📄 **[Click here to view the full dashboard — Spotify Dashboard.pdf](https://github.com/mohamed1710-1998/Spotify-Dashboard/blob/main/Spotify%20Dashboard.pdf)**

---

## 🧩 Project Overview

An interactive multi-page Power BI dashboard built to analyze **Spotify music trends** across artists, songs, albums, and time periods.

The dashboard replicates the Spotify UI aesthetic (dark green theme) and provides music analysts and enthusiasts with deep insights into song popularity, release patterns, and artist performance — across **2023 and 2024** data.

---

## 🎯 Business Questions Answered

- Which artists have the most songs on Spotify's trending lists?
- What are the most popular songs by stream/popularity score?
- How does song popularity vary across months of the year?
- What is the split between albums, singles, and compilations?
- How does explicit vs non-explicit content compare in the catalog?
- Which album type drives the highest average popularity?

---

## 📌 Key KPIs

| Metric | Value |
|---|---|
| 🎵 Distinct Songs | **789** |
| 🎤 Count of Artists | **342** |
| ⭐ AVG Popularity Score | **90** |
| ⏱️ Avg Song Duration | **3.28 min** |

---

## 📄 Dashboard Pages

### 1️⃣ Overview Page
Main analytical page with full breakdown of the catalog.

**Left Panel — Songs & Artists List**
Scrollable list of songs with artist name and album cover art.

**Center KPI Cards**
- 789 Distinct Songs
- 342 Artists
- 3.28 min Avg Duration
- 90 AVG Popularity

**Songs by Artist** — Horizontal bar chart (Top 10):
| Artist | Songs |
|---|---|
| Taylor Swift | 85 |
| Travis Scott | 30 |
| Drake | 27 |
| Bad Bunny | 22 |
| Beyoncé | 17 |
| Kendrick Lamar | 17 |
| Ariana Grande | 15 |
| Eminem | 15 |
| Kanye West | 15 |
| Tyler, The Creator | 15 |

**Songs by Popularity** — Top 10 most popular songs:
| Song | Popularity |
|---|---|
| I Wanna B… | 51K |
| Cruel Sum… | 50K |
| As It Was | 35K |
| One Of Th… | 34K |
| Seven (feat…) | 32K |

**Right Panel Visuals:**
- **Songs by Album Type** — Donut: Album 562 \| Single 269
- **Songs by Explicit** — Donut: Non-Explicit 59.81% \| Explicit 40.19%
- **Songs by Year** — Donut: 2024 (51.66%) \| 2023 (48.34%)
- **Avg Popularity by Album Type** — Single 36% \| Album 34% \| Compilation 30%

**Average Popularity by Month** — Dashed line chart (Jan–Dec):
- Peaks around **January (~94)** and drops mid-year, recovers toward year-end

**Songs by Month** — Bar chart showing release volume:
| Month | Songs |
|---|---|
| Jan | 88 |
| Feb | 91 |
| Oct | 220 *(peak)* |
| Nov | 202 |
| Dec | 115 |

> 📅 October is the highest release month with 220 songs

### 2️⃣ Artists Page *(navigable via top tab)*
### 3️⃣ Songs Page *(navigable via top tab)*

---

## 🔍 Key Insights

- 👑 **Taylor Swift dominates** with 85 songs — nearly 3x the second artist (Travis Scott: 30)
- 📅 **October is peak release month** (220 songs) — artists time releases for year-end charts
- 🎵 **Singles slightly outnumber albums** in popularity score (36% vs 34%)
- 🔞 **40% of catalog is explicit** — significant portion of trending content
- 📆 **2024 slightly edges 2023** in catalog share (51.66% vs 48.34%)
- 📉 Popularity dips mid-year (June–August) and **recovers strongly in Q4**

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| **Microsoft Excel** | Data source & preparation |
| **Power BI Desktop** | Data modeling, DAX measures, visualization |
| **DAX** | Popularity scores, averages, time-based calculations |
| **Power Query** | Data transformation & loading |

---

## 📂 Repository Structure

```
spotify-analytics-dashboard/
│
├── Spotify_Dashboard.pbix                         # Power BI report file
├── Spotify_Dashboard.pdf                          # Full dashboard preview (PDF)
├── spotify-streaming-top-50-world.CSV             # Source dataset
└── README.md                                      # Project documentation
```

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open with **Power BI Desktop** (free — download from Microsoft)
3. Navigate between pages: **Home \| Overview \| Artists \| Songs**
4. Click on any artist or song to cross-filter all visuals
5. To preview without Power BI — open `Spotify_Dashboard.pdf`

---

## 👤 Author

**Mohamed Samir**
- 💼 [LinkedIn](https://www.linkedin.com/in/mohamed-samir-gaber/)
- 📧 mohamed171019988@gmail.com

---

*Dataset: Spotify trending songs dataset (2023–2024) — sourced from Kaggle*
