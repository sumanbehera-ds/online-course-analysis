# Online Course Analysis Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![Power Query](https://img.shields.io/badge/Power_Query-Data_Cleaning-217346)
![Domain](https://img.shields.io/badge/Domain-EdTech-6f42c1)
![License](https://img.shields.io/badge/License-MIT-green)

An interactive Power BI dashboard that turns raw online-course data into decisions for an EdTech startup expanding into **recorded lectures**. It answers 9 business questions, with category-wise analysis as the main focus.

### [▶ View the live interactive dashboard](https://app.powerbi.com/view?r=eyJrIjoiNjhmZWE5ZWYtNDEzMS00NTBiLTgyMTYtOGU2ZmNkN2I3NGJiIiwidCI6ImM2NDllZGIzLTkwZTMtNGExNS1hODliLTY4NDdlODE2YmVlZSJ9&pageName=fb82e829aa4ceae5529d)

![Online Course Analysis dashboard](docs/dashboard-preview.png)

[Download the PDF export](docs/Online_Course_Analysis.pdf)

## Contents

[Business problem](#business-problem) · [Questions answered](#questions-answered) · [Key observations](#key-observations) · [Features](#features) · [Data](#data) · [Run it yourself](#run-it-yourself) · [Repository structure](#repository-structure) · [Author](#author)

## Business problem

An EdTech startup collected course data from several learning websites and wants to know where to invest in recorded lectures. The task: clean the data, analyse it, and build a dashboard that shows which course types, languages, skills, durations and instructors drive viewer engagement in each category.

## Questions answered

| # | Business question | Dashboard visual |
|---|---|---|
| 1 | Which course types dominate each category, and how many courses exist per category and sub-category? | Course Count by Type, with Category and Sub-Category slicers |
| 2 | What is the average viewership by category, sub-category and language? | Total Viewers by Language and Subcategory; Category > Language rank table |
| 3 | Which skills are taught most, by category? | In-Demand Skills word cloud |
| 4 | In which languages are courses created? | Course Count by Language |
| 5 | What are the language preferences in the top 5 categories? | Category > Language rank table |
| 6 | Do subtitles affect views? | Average Viewers by Subtitle Language Count |
| 7 | Who are the top 3 instructors per category and sub-category? | Instructor Rating by Instructor |
| 8 | How does course duration relate to views? (60 content hours per month; flexible schedule = 200 hours) | Average Viewers by Lecture Duration |
| 9 | Does skill variety affect viewership? | Category / Sub-Category table: average skills provided and average duration |

## Key observations

From the unfiltered report:

- Courses far outnumber specializations.
- English accounts for about 97.5% of all courses, so other languages are a small, underserved share.
- Average viewers rise sharply for courses with the most subtitle languages.
- The most frequent skills include Data Analysis, Python Programming, Machine Learning, Communication, Leadership and Project Management.

## Features

- Category and Sub-Category slicers that filter the whole page
- Word cloud of in-demand skills (custom visual bundled in the file)
- Viewer, duration and subtitle trends side by side
- Instructor ranking by rating for talent outreach
- Dark gradient theme with a single-page, presentation-style layout

## Data

The source file is [`data/Online_Courses.csv`](data/Online_Courses.csv): 8,092 rows from Coursera, FutureLearn, Udacity and Simplilearn. **Scope:** only the 2,819 Coursera rows have category, language and course type, so the dashboard analyses Coursera courses. See [`data/README.md`](data/README.md) for the data dictionary.

| Table | Key fields |
|---|---|
| `Online_Courses` | `Course_id`, `Course Type`, `Category`, `Sub-Category`, `Language`, `Number of viewers`, `Duration in Hours`, `Subtitle Language count`, `Skills`, `Count of Skills Provided` |
| `Teachers` | `Instructors`, `Instructor_rating`, `Sub-Category` |

Data preparation and logic in the model:

- Duration normalised to hours (60 content hours per month; flexible schedule = 200 hours)
- Top 5 categories by viewer preference
- Top 3 instructors by rating
- Rank measure for categories by average views

Count visuals use distinct course IDs where appropriate. Viewer visuals are labelled with the aggregation they show (sum or average).

## Tech stack

Power BI Desktop · Power Query · DAX · Word Cloud custom visual

## Run it yourself

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open [`Online_Course_Analysis.pbix`](Online_Course_Analysis.pbix).
3. To use your own copy of the data, follow the [refresh guide](docs/refresh-data.md).

The report page is a fixed 1500 x 2000 px canvas, designed for desktop viewing.

## Repository structure

```
├── Online_Course_Analysis.pbix    Power BI report and data model
├── data/
│   ├── Online_Courses.csv         Source data (8,092 rows, 4 sites)
│   └── README.md                  Data dictionary and scope notes
├── docs/
│   ├── dashboard-preview.png      Screenshot used in this README
│   ├── Online_Course_Analysis.pdf Static PDF export of the report
│   └── refresh-data.md            How to point the report at a CSV
├── LICENSE
└── README.md
```

## Author

**Suman Behera**: ML and data practitioner based in Bhubaneswar, India

[GitHub](https://github.com/sumanbehera-ds) · [LinkedIn](https://linkedin.com/in/suman-01-behera) · [Portfolio](https://sumanbehera-ds.netlify.app)

## License

Released under the [MIT License](LICENSE).
