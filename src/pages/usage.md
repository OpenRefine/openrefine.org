---
title: OpenRefine Use Cases
description: Who uses OpenRefine
hide_table_of_contents: false
---
# OpenRefine Usage 

OpenRefine is a free, open source power tool for working with messy data and improving it: cleaning it, transforming it from one format into another, and extending it with web services and external data. Requiring no knowledge of a programming or query language, it lets users find and fix inconsistencies interactively, match their data to external databases, pull additional data from these, and perform many other useful operations. The resulting workflows can be extracted and applied to other datasets.

**OpenRefine is downloaded on average 22,000 times per month** and received about 1,200 academic citations per year.

## Our Users Community

OpenRefine is used by many communities and industries due to its user-friendly interface and flexibility.
1. **Journalists and Media Professionals** use OpenRefine to clean and prepare data for investigative reporting, analysis, and visualization in news stories.
2. **GLAM (Galleries, Libraries, Archives, and Museums)** utilizes OpenRefine to clean and enhance catalog records related to artworks and cultural heritage artifacts.
3. **Wikipedians and Wikimedia Contributors**: OpenRefine is a popular tool within the Wikipedia community, enabling users to manage and improve structured data on Wikimedia projects like Wikidata and Wiki Commons.
4. **Scientists and Researchers** across various scientific disciplines, including social, natural, and health sciences, use OpenRefine to clean, transform, and organize research data.
5. **Data Analysts and Scientists** leverage OpenRefine to preprocess and clean data, ensuring high data quality before analysis.
6. **Educators and Trainers**: OpenRefine is integrated into educational curricula and workshops, allowing educators to teach students data wrangling and cleaning skills effectively.


The graphic below shows which communities our users identified with most, based on our [2026](/blog/2026/10/26/2026-survey-results) user survey (174 respondents who use OpenRefine). Please note that each user may identify with multiple communities.

```mermaid
%%{init: {'theme':'forest'}}%%
xychart-beta horizontal
    x-axis  
    ["Data journalism", "Libraries", "Research and Academic", "Arts, cultural sector, cultural heritage", "Digital humanities", "Data science", "Semantic Web", "Wikimedia (Wikidata, Wikimedia Commons…)", "OpenStreetMap", "Wikibase", "Other non-profit sector", "For-profit sector / Business / Consulting", "Education / training", "Civic Tech", "Open-source intelligence (OSINT)"]
    y-axis "Percentage of users" 0 --> 50
    bar "Percentage" 
      [2.87, 44.25, 32.76, 29.31, 20.69, 25.29, 9.77, 20.69, 3.45, 5.75, 5.75, 8.05, 18.39, 2.87, 1.15]
```

## Academic Citations 
OpenRefine is used by many academics in their research and cited in their publications. OpenRefine is also available on Zenodo with the [DOI-10.5281](https://zenodo.org/records/18868465) if you intend to cite it. The chart below tracks the number of citations per year, based on searching the following terms on Google Scholar:
* [Google Refine](https://scholar.google.ca/scholar?hl=en&as_sdt=0%2C5&as_ylo=2023&as_yhi=2023&q=%22Google+Refine%22+-openrefine&btnG=)
* [Open Refine](https://scholar.google.ca/scholar?hl=en&as_sdt=0%2C5&as_ylo=2023&as_yhi=2023&q=%22Open+Refine%22+-openrefine&btnG=)
* [OpenRefine](https://scholar.google.ca/scholar?hl=en&as_sdt=0%2C5&as_ylo=2023&as_yhi=2023&q=%22OpenRefine%22&btnG=)


```mermaid
%%{init: {'theme':'forest'}}%%
xychart-beta
    title "Number of academic citations of OpenRefine per year"
    x-axis [2010, 2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026*]
    y-axis "Count of citation" 0 --> 1200
    bar [4, 67, 162, 251, 356, 424, 477, 502, 584, 571, 586, 727, 861, 893, 975, 1155, 1126]
```

(*) 2026 data are up to December 18, 2026.

## Forum Statistics 

In November 2022, we moved from email lists hosted by Google Groups to a Discourse forum. 

As of December 18, 2026, over the last 12 months:
* 70 new users made their first post[^1] on our forum, which has a total of 1,070 users[^2].
* 125 topics[^3] were created for a total of 450 messages[^4].

## Contribution Statistics

The statistics below only track activity on our primary GitHub repository, which includes code, design, and translation contributions. Our documentation is available in a separate repository.

As of December 18, 2026, over the last 12 months we had:
* 32 contributors with merged pull requests (excluding bots);
* 99 issues [created](https://github.com/OpenRefine/OpenRefine/issues?q=is%3Aissue+created%3A2025-12-18..2026-12-18) and 91 [closed](https://github.com/OpenRefine/OpenRefine/issues?q=is%3Aissue+closed%3A2025-12-18..2026-12-18);
* [112 PRs merged](https://github.com/OpenRefine/OpenRefine/pulls?q=is%3Amerged+created%3A2025-12-18..2026-12-18+-author%3Aapp%2Fdependabot) (excluding those created by dependabot)

The following graphic represents the average number of active contributors to the main repository each year[^5]. You can also review the [Github pulse](https://github.com/OpenRefine/OpenRefine/pulse) and [Github traffic](https://github.com/OpenRefine/OpenRefine/graphs/traffic) pages for real time insights on the activities on our main repository.

```mermaid 
%%{init: {'theme':'forest'}}%%
xychart-beta 
    x-axis   [10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26*]
    y-axis "Average number of GitHub contributors per month" 0 --> 22
    line [3,2,2,3,2,4,1,5,10,7,15,13,13,8,8,8,4]
```
(*) 2026 data are up to December 18, 2026.
[^1]: From [this page](https://forum.openrefine.org/admin/reports/new_contributors?start_date=2025-12-18&end_date=2026-12-18&mode=table) with Discourse admin privilege
[^2]: See the count of users on [this page](https://forum.openrefine.org/u?order=likes_received&period=all)
[^3]: From [this page](https://forum.openrefine.org/admin/reports/topics?start_date=2025-12-18&end_date=2026-12-18&mode=table) with Discourse admin privilege
[^4]: From [this page](https://forum.openrefine.org/admin/reports/posts?start_date=2025-12-18&end_date=2026-12-18&mode=table) with Discourse admin privilege
[^5]: For each month, we count the distinct commit authors with `git log --all --pretty="%an" --after=<month start> --before=<next month start> | grep -viE 'bot\]|weblate|copilot' | sort | uniq | wc -l`, excluding bots (Dependabot, Copilot, Weblate). We then compute a three-month trailing rolling average and average it over each year.
