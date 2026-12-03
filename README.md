# PAS: Public Attention Surges Dataset

PAS (**P**ublic **A**ttention **S**urges) is a benchmark for nowcasting surges in public attention: given the news articles and news videos about a public figure on a given day, predict whether online search interest in that person surges on the same day.

Each sample is a (person, date) pair in 2025. It links to the news articles and YouTube news videos that mention the person on that date, and carries a binary label (`1` = surge, `0` = no surge). The dataset releases identifiers and URLs only; it does not redistribute article text or video content.

## Files

| File | Columns | Rows |
|---|---|---|
| `persons.csv` | `person_id`, `name` | 123 |
| `news.csv` | `news_id`, `url` | 41,707 |
| `videos.csv` | `video_id` (YouTube video ID), `url` | 43,362 |
| `samples.csv` | `date`, `person_id`, `label`, `news_ids`, `video_ids` | 26,625 |
| `trends.csv` | `person_id`, `date`, `value` | 52,398 |
| `checksums.txt` | SHA-256 of each CSV | — |

In `samples.csv`, `news_ids` and `video_ids` are `;`-separated lists of IDs from `news.csv` and `videos.csv`. An empty field means the sample has no linked items of that type. Every ID in `samples.csv` appears in the corresponding table.

Some YouTube IDs begin with `-` (for example `--4Jh9x9XNw`). Read them as strings.

`trends.csv` holds the daily search interest of every person from 2024-12-01 to 2026-01-30, so the series also covers the days before the first sample. `value` is on the Google Trends 0–100 scale. The daily series is stitched from overlapping 60-day query windows, so values are not always integers. An empty `value` means no data for that day.

## Sources

| Component | Source |
|---|---|
| News articles | [GDELT](https://www.gdeltproject.org/) Global Knowledge Graph (GKG) 2.0, 2025 records; article URLs whose pages were successfully retrieved |
| News videos | YouTube news videos uploaded in 2025, linked to a person through name mentions (title, description, transcript) or face recognition |
| Search interest | [Google Trends](https://trends.google.com/) daily search interest for each person |
| Persons | 123 public figures appearing in 2025 GDELT news coverage |

## Statistics

| | |
|---|---|
| Period | 2025-01-01 to 2025-12-31 (348 dates with at least one sample) |
| Persons | 123 (samples per person: min 58, median 214, max 337) |
| Samples | 26,625 |
| Positive (surge) samples | 2,333 (8.8%) |
| News articles | 41,707 unique URLs from 27 news domains |
| Sample–article links | 58,208 (per sample: median 2, mean 2.19, max 17; every sample has at least one article) |
| News videos | 43,362 unique YouTube videos |
| Sample–video links | 108,471 (16,849 samples have at least one video; among them median 3, mean 6.44, max 149) |
| Search interest | 123 daily series × 426 days (2024-12-01 to 2026-01-30); 185 missing values in 4 series |

### Temporal split used in the paper

| Split | Period | Samples | Positive |
|---|---|---|---|
| Train | 2025-01-01 – 2025-09-30 | 19,266 | 1,755 (9.1%) |
| Validation | 2025-10-01 – 2025-10-31 | 2,550 | 198 (7.8%) |
| Test | 2025-11-01 – 2025-12-31 | 4,809 | 380 (7.9%) |

The split follows from the `date` column.

## License

PAS is released under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). See [`LICENSE`](LICENSE). You may share and adapt the data for non-commercial purposes with appropriate credit.

The license covers the files in this repository: identifiers, URLs, labels, and search-interest values. The linked news articles and YouTube videos remain the property of their respective owners and are subject to their original terms. News article URLs are derived from [GDELT](https://www.gdeltproject.org/), and search-interest data from [Google Trends](https://trends.google.com/).
