# Metrics

!!! info

    **Last updated**: December 19, 2026 for OJS 3.5.0-7

This section discusses the various metrics available to you as a YDJ journal.

!!! warning "&quot;How many readers does my journal have?&quot;"

    [Readership statistics found in OJS](#ojs-article-and-editorial-stats) appear to be much higher than [web analytics traffic recorded by Matomo](#web-analytics): see [this thread in the PKP Forums](https://forum.pkp.sfu.ca/t/understanding-the-disparity-between-counter-stats-and-web-analytics-ojs-3-3/98369) for a brief but inconclusive discussion of this disparity.

    Based on a partial and unscientific comparison conducted in May 2026, YDJ **estimates** that readership stats derived from OJS are 6x higher than those from Matomo. Due to methodological differences between the tools and due to technical challenges in identifying and filtering for bot traffic (compounded by rapid uptake of AI tools), it's impossible to give precise numbers for real readership. The "real" number is likely in the range between the Matomo numbers and the OJS numbers, and _likely_ closer to the Matomo numbers.

## OJS article and editorial stats

!!! info

    **Last updated:**  December 19, 2026 for OJS 3.5.0-7

OJS offers statistical reporting tools for article views and downloads and for editorial activity. [Learn about OJS’ built-in statistics reports](https://docs.pkp.sfu.ca/learning-ojs/editorial-workflow/en/publication#statistics) in PKP's _Learning OJS_ guide. [This comment in the PKP Forums](https://forum.pkp.sfu.ca/t/editorial-activity-statistics-what-do-each-of-the-stats-correspond-to-ojs-3-3-3-5/98621/10) describes the calculation of statistics that appear on the Editorial Activity page.

## Web analytics

!!! info

    **Last updated:** December 19, 2026 for OJS 3.5.0-7

Analytics packages only provide statistics as of the date of their implementation. YDJ cannot provide retroactive statistics for periods where web analytics were not configured or were not working properly.

YUL uses a locally-hosted instance of [Matomo](https://matomo.org/) for all journals as an alternative to Google Analytics. As of late 2023, Matomo is configured for all YDJ publications. YDJ does not have standardized reporting procedures: if you would like to request stats from Matomo, please [contact YDJ](ydj-contact.md).

Some YDJ journals created in OJS prior to 2019 used Google Analytics Universal Analytics, which was shut down in 2024. YDJ no longer maintains Google Analytics accounts for journals and has replaced the service with Matomo.

## Bibliometrics and citation counts

!!! info

    **Last updated:** December 19, 2026 for OJS 3.5.0-7

    The following content is adapted from material provided to journals in support of SSHRC Aid to Scholarly Journals 2025 applications. YDJ has limited in-house expertise on bibliometrics beyond this guide.

Most bibliometrics are based on citation counts, and citation counts will vary on who is counting. Note as well that bibliometrics may be of limited value in representing a journal’s impact – to learn more, see the University of Oxford’s page on [Principles to promote responsible use of research metrics](https://www.ox.ac.uk/research/support/governance-and-committees/principles-to-promote-responsible-use-of-research) or University of Toronto Library’s [responsible use of metrics guide](https://guides.library.utoronto.ca/c.php?g=516222&p=5077135). 

### Journal level metric reports using Publish or Perish

You can generate citation reports for your journals using a software client called [Publish or Perish](https://harzing.com/resources/publish-or-perish). For most journals, it can report on data from [Google Scholar](https://scholar.google.ca/), [Crossref](https://www.crossref.org/), and [OpenAlex](https://openalex.org/).

Some metrics, such as Journal Impact Factor, are proprietary metrics owned by commercial publishers and are not available for many journals. If you do not see those metrics in your reports, or if you do not see reports for Scopus or Web of Science, it is because your journal is not covered by those sources and those metrics are not available for it. To learn more about getting indexing in those databases and others, see [Getting started with indexing](getting-started-with-indexing/).

Publish or Perish searches its data sources for articles published by your journal (using ISSN, title, or both) and then calculates several different metrics based on the results. You can learn more about the metrics (including their basic definitions) at [Publish or Perish Manual: Citation Metrics](https://harzing.com/resources/publish-or-perish/manual/using/query-results/metrics). That page also discusses the methods of calculation and the accuracy of the data sources.

Publish or Perish can search and create reports for one data source at a time. Because sources uses different methods, the same metric for your journal will likely be different for each source. It is up to you to decide which, if any, metrics you use or how to synthesize them. Note: if your journal has changed its name during its publication history, you will find more than one report from Google Scholar. If your journal does not receive DOIs, you will not receive reports from Crossref or OpenAlex. 

The number of search results is limited for each data source, which may affect the calculation of journal metrics if your journal has published a number of articles greater than the limit. Crossref and OpenAlex are limited to 1,000 results each, and Google Scholar is limited to 200 results. However, it seems that search results are returned starting with the most-cited articles, which may skew the metrics higher if you have published a greater number of articles than the sources’ limits. 

It is not possible to get the same journal metrics yourself from the data sources, because the calculations are performed by the Publish or Perish software. OpenAlex provides a limited source profile for your journal (if covered there – you can access it by performing a [source search](https://openalex.org/sources)), but Google Scholar and Crossref do not. 

### Altmetric Explorer

YDJ journals have access to altmetric data through [YUL’s subscription to Altmetric Explorer](https://www.library.yorku.ca/web/research-metrics/altmetric-explorer/). York-affiliated editors can access [Altmetric Explorer directly](https://www.altmetric.com/explorer/login). Editors without a York University affiliation can request reports for their journal by [contacting YDJ](ydj-contact.md).

Altmetric Explorer can track mentions of your journal’s articles in social media, Wikipedia, blogs and news sources, policy briefs, and other, non-scholarly outputs. It mostly uses DOIs to track mentions and, because non-scholarly mentions may not use the DOI, it does not strike me as comprehensive; however, it may be useful for highlighting particular mentions of your articles in novel and interesting places and therefore provide examples of your journal’s reach outside of academic research. 