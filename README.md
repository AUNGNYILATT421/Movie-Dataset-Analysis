# Netflix Movie Dataset Analysis

An interactive Excel dashboard that explores the Netflix catalogue through ratings, awards, box office earnings, and the people and places behind each title.

**Author:** aungnyilatt
**Tools:** Microsoft Excel (Power Query, PivotTables, PivotCharts, Slicers)

---

## Project Goal

I wanted to answer a few simple questions about Netflix content:

- What kind of content dominates the platform: movies or series, short or long?
- Which actors, directors, writers and production houses stand out?
- Which genres, languages and countries perform best by score, awards or box office?
- How does performance change across months and years?

To answer them, I cleaned and reshaped the raw data in Excel and built a three-page dashboard that can be filtered by **year** and by **metric**.

## Headline Numbers

| Metric            | Value            |
| ----------------- | ---------------- |
| Total Box Office  | $183,048,944,137 |
| Awards Received   | 53,244           |
| Award Nominations | 107,125          |
| Titles Analysed   | 15,480           |

## How I Built It

1. **Data cleaning:** I removed duplicates, fixed data types, and split multi-value fields (genres, languages, countries, actors, directors, writers) into one row per value.
2. **Reshaping with Power Query:** I unpivoted the score columns (IMDb, Rotten Tomatoes, Metacritic, Hidden Gem, awards, box office, votes) into a single `Category` / `Data` pair, so one chart can switch between metrics.
3. **Analysis:** I built a separate PivotTable for each dimension (genre, language, country, runtime, rating, trailer site, director, writer, actor, production house, monthly revenue).
4. **Dashboard:** I linked every PivotChart to shared **Category** and **Year** slicers, and added navigation buttons between the three pages.

## Dashboard Pages

### 1. Dashboard: Overview

A high-level summary of the catalogue:

- Movies vs. series split
- Runtime distribution
- Trailer hosting sites
- Monthly revenue trend

![Dashboard](images/dashboard.png)

### 2. Industry Professionals

The people and studios behind the content:

- Top 10 production houses
- Top 10 actors
- Top 10 directors
- Top 10 writers

![Industry Professionals](images/industry-professionals.png)

### 3. Regions

Where the content comes from and who it is made for:

- Top 10 genres
- Top 10 languages
- Top 10 countries
- Content rating breakdown

![Regions](images/regions.png)

## Metrics You Can Switch Between

Every Top 10 chart responds to the **Category** slicer, so you can rank by:

- Box Office
- Awards Received
- Awards Nominated For
- IMDb Score
- IMDb Votes
- Rotten Tomatoes Score
- Metacritic Score
- Hidden Gem Score

## Some Things I Noticed

- Movies make up almost the entire catalogue; series are only a small share.
- Most titles run between 1 and 2 hours.
- Nearly all trailers are hosted on YouTube rather than Vimeo.
- English is by far the most common language, followed by Spanish, French and Japanese.
- Ranked by Metacritic score for 2016, Hayao Miyazaki is the top director and the top writer.

## Workbook Structure

| Sheet                                                                                 | Purpose                            |
| ------------------------------------------------------------------------------------- | ---------------------------------- |
| `Dashboard`, `Industry Professionals`, `Regions`                                      | The interactive dashboard pages    |
| `Pivot Table`                                                                         | Supporting PivotTables             |
| `Genre`, `Language`, `Country`, `Movies_Series`, `Run Time`, `Rating`, `Trailer Site` | Cleaned data for each dimension    |
| `Director`, `Writer`, `Actors`, `Production House`                                    | Cleaned data on people and studios |
| `Yearly Revenue`                                                                      | Monthly and yearly revenue data    |
| `Data Source`                                                                         | The full cleaned dataset           |

## How to Use

1. Download `netflix-rotten-tomatoes-metacritic-imdb-analysis.xlsx`.
2. Open it in Microsoft Excel (desktop version recommended for slicers and Power Query).
3. Use the buttons at the top to move between pages, and the **Category** and **Year** slicers to filter.

## Data Source

The dataset is the public _Netflix Rotten Tomatoes Metacritic IMDB_ dataset from Kaggle.

---
