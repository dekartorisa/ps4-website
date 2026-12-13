# Do investors care about impact, or just about owning good things?

Website for Problem Set 4, Empirical Methods (22MO0010), University of Zurich, HS 2026. Group: Déborah Eckmann, Kartik Khandpur, Vasilisa Gorbolskaya, Victoria Botelho Kröger.

A plain-language, interactive guide to Bonnefon, Landier, Sastry and Thesmar (2025), "The moral preferences of investors: Experimental evidence", *Journal of Financial Economics* 163, 103955. https://doi.org/10.1016/j.jfineco.2024.103955

**Live site:** https://dekartorisa.github.io/ps4-website/

## What is in this repository

| File | What it is |
|---|---|
| `index.html` | The main page: overview, how the game worked, interactive results chart, regression table, impact simulator and self-test questions. |
| `data-methods.html` | The Data & Methods page: sources, who took part (by wave), variable definitions, how we analysed the data, limits, and a searchable glossary. |
| `README.md` | This file. |

Both pages are single self-contained HTML files (styles and scripts included) with no build step and no external libraries. They link to each other, so they must stay in the same folder with these exact names.

The site is published with GitHub Pages from the root of the `main` branch.

## Where the numbers come from

All coefficients and standard errors on the site are from the published paper (Tables 4 and 6 to 9). Our own R replication, which reproduces them up to rounding, is in https://github.com/vkroeger/ps3-replication. The data come from the authors' replication package (Mendeley Data, Version 2): https://data.mendeley.com/datasets/d5gxv5tc8b/2

The "What could the truth be?" graph tests, for each impact share s, whether (1 − s) × pivotal slope = baseline slope, using the clustered standard errors of both slopes (independent groups, normal approximation).


