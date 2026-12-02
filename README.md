# Case Study 6 — Migration, Skill Flows & Economic Inclusion in OECD Countries

**Course:** DAEN 400 · **Authors:** Preston Kouyoumdjian, Zach Knight · **Date:** December 2026
**Notebook:** `CS6_OECD_Migration_Analysis.ipynb`

**Setting:** analysts at the International Monetary Fund (IMF) recommending immigration policies to member countries.
**Question:** does the skill composition of migration translate into labour-market inclusion, and do strong
innovation ecosystems (high R&D spending) increase the benefits for migrants and host countries?

---
## 0. Definitions
The following table can be used as reference for the terms covered throughout this ReadMe.

| Term | Definition |
|---|---|
| **Anchor year** | The main year of comparison, DIOC 2015/16: the most recent wave released, used for the cross-country comparison and to pick exemplar countries. |
| **Balanced panel** | Only the countries observed in *every* wave (2000, 2005, 2010, 2015). Trend medians use it so that changes over time aren't caused by countries entering or leaving the data. |
| **Cross-section** | A comparison of many countries at one point in time (here, 2015/16). |
| **DIOC** | OECD Database on Immigrants in OECD Countries. Census and survey counts of the migrant and native populations of each destination country, by education, labor-force status, duration of stay and occupation. Released in waves (2000/01, 2005/06, 2010/11, 2015/16). |
| **Employment gap** | Native-born employment rate minus foreign-born employment rate, in percentage points. Positive values mean migrants are employed *less* often than natives. Reported mainly for the tertiary-educated. |
| **Employment rate** | Employed people ÷ total population in the age group. Ages 15–64 for 2010/2015; ages 15+ for trends, because 2000/2005 have no age variable. |
| **Exemplar country** | A country chosen as a representative case of one typology group (e.g., Sweden for high inflow with weak integration). |
| **Foreign-born** | A resident born outside the destination country, regardless of citizenship. DIOC's definition of a migrant. |
| **GDP per capita (PPP)** | Economic output per person, adjusted for differences in price levels between countries (World Bank code `NY.GDP.PCAP.PP.KD`). Used as a control for national income. |
| **Inflow proxy** | Recent arrivals per 1,000 residents aged 15+. Stands in for migration inflows, because DIOC counts the migrants living in each country, not annual arrivals. |
| **Integration index** | The negative of the average standardized employment gap
| **Typology** | A grouping of countries by shared characteristics: here inflow intensity (recent arrivals per 1,000), integration outcomes (integration index) and innovation (R&D intensity). Countries are split at the medians into groups such as "high inflow / weak integration", "successful inclusion" (high inflow / strong integration) and "low inflow / strong innovation". |

## 1. Key findings

> **Bottom line:** whether skilled migration pays off depends on **integration after arrival**, not on how
> many migrants arrive or how skilled they are on paper. Several high-R&D countries are among the
> *worst* at using the skilled migrants they already have.

### Q1 — How have inflows by skill level changed (2000→2015)?
Medians for a fixed set of 21–23 OECD countries observed in every wave:

| Indicator | 2000 | 2005 | 2010 | 2015 |
|---|---|---|---|---|
| Recent arrivals (≤5 yrs) per 1,000 residents 15+ | 22.3 | 26.5 | 36.3 | 33.9 |
| Tertiary-educated share, recent arrivals (%) | 29.1 | 31.8 | 36.0 | 37.3 |
| Tertiary-educated share, all foreign-born (%) | 23.0 | 24.4 | 29.2 | 32.4 |
| Tertiary-educated share, native-born (%) | 19.9 | 23.0 | 26.1 | 28.5 |
| Employment gap, tertiary-educated, natives − migrants (pp, age 15+) | 8.1 | 7.7 | 7.9 | 6.2 |
| Overqualification gap, migrants − natives (pp) | 3.9 | 7.6 | 9.2 | 9.3 |

- Inflows rose about 50% and peaked around 2010.
- Migrants became more educated, but **natives rose at about the same pace**, so migrants kept pace rather than pulling ahead.
- The employment gap for tertiary-educated migrants **barely narrowed**, and the overqualification gap **more than doubled**. Underuse of migrants' skills grew as inflows grew.

### Q2 — Skill composition vs labour-market integration (2015/16, ~32 countries)
- The tertiary share of recent arrivals has **no relationship** with the employment gap (Spearman ρ = −0.03) or the overqualification gap (ρ = 0.07). OLS controlling for GDP per capita confirms this (R² ≤ 0.06).
- Countries with more-skilled migrant populations have **higher migrant employment** (ρ = 0.37, p = 0.04) and slightly **higher native employment** (ρ = 0.33, p = 0.07). There is no sign of natives being displaced.
- For the typical OECD country, tertiary-educated migrants are about **8 pp less likely to be employed** than tertiary-educated natives, and about **7.5 pp more likely to be overqualified** for their job.

### Q3 — Skilled migration vs innovation (long differences 2000→2015, n = 23)
- We found no detectable relationship between skilled migration and R&D intensity, either in levels (2015: Spearman ρ = 0.23, p = 0.20, n = 32) or in changes from 2000 to 2015 (ρ = 0.07, p = 0.75, n = 23; ρ = −0.04 without reweighted-data countries). R&D spending rose in most OECD countries regardless of migration trends, and the countries with the largest gains in migrant skill share, Canada and Luxembourg, saw R&D intensity *fall*. With about 20–30 countries, these tests can only detect strong relationships, so we conclude that skilled migration did not measurably drive innovation spending over this period, rather than that it has no effect.

### Q4 — Typology and exemplar countries (2015/16)
The quadrant chart (`output/figures/typology_quadrant.png`) is the main typology. A k-means check found no strong natural grouping (silhouette 0.24–0.28).

| Role | Country | Recent arrivals /1,000 | Tertiary share, recent | Employment gap (pp) | Overqual. gap (pp) | R&D % GDP | Native employment |
|---|---|---|---|---|---|---|---|
| High inflow, **weak** integration | **Sweden** | 58.0 | 39.8% | 21.2 | 21.3 | 3.25 | 78.1% |
| High inflow, **strong** integration (benchmark) | **Canada** | 37.6 | 64.8% | 4.4 | 2.3 | 1.71 | 71.7% |
| Low inflow, strong innovation, good native outcomes | **Netherlands** | 13.6 | 27.5% | 10.9 | 7.1 | 2.13 | 76.9% |

- **Sweden vs Canada:** both take in large numbers of migrants, but Sweden's integration gaps are about five times Canada's, even though Sweden spends nearly twice as much on R&D. **Innovation capacity does not integrate migrants by itself.**
- **Finland** confirms this from the other direction: low inflow and high R&D (2.9%), yet a 22 pp employment gap.
- Denmark and Norway look like Sweden. The US, Australia and the UK look like Canada.
- **Israel** has the highest R&D (4.5%) and a small employment gap, but a 16 pp overqualification gap. Its Law of Return makes it a poor model for other countries, so it is noted only as a footnote.
- **Interpretation (not measured by DIOC):** the countries with weak integration took in large shares of refugees and family migrants, while the countries with strong integration select migrants on economic criteria. Entry channel is the most likely explanation, but this dataset cannot test it directly.

### Policy implications for IMF members
1. **Prioritise integration over admission volume.** Admitting more skilled migrants does not raise their employment by itself.
2. **Reduce skill underuse:** faster recognition of foreign qualifications, bridging programmes, and language training aimed at the workplace. Overqualification is the main problem, and it is growing.
3. **Match migrants to jobs at entry:** selection tied to employer demand or skills (the Canadian-style benchmark) is associated with the smallest gaps.
4. **Avoid assuming R&D will absorb migrants' talent.** High-innovation economies with weak integration policies leave skilled migrants underused.

---

## 2. Data

| Source | Use | Why |
|---|---|---|
| **OECD DIOC** 2000/01, 2005/06, 2010/11, 2015/16 (Files B, C, D) | Skill composition, recent arrivals, employment, occupation, overqualification | The only cross-country source that breaks migrants and natives down by education, labour-force status and occupation, consistently across waves |
| **World Bank WDI**, `GB.XPD.RSDV.GD.ZS` | R&D spending (% GDP), the innovation axis | Downloaded automatically. The OECD Main Science and Technology Indicators portal was unreachable (504 errors) |
| **World Bank WDI**, `NY.GDP.PCAP.PP.KD` | GDP per capita (PPP), a control | Separates income level from integration effects |

**Considered but not used:** OECD International Migration Database (annual flows; portal unreachable), MIPEX policy scores, and wage data. DIOC has no income variable, so **overqualification is our measure of underused skills.**

**Key definitions**
- *Recent arrivals*: foreign-born residents in the country 5 years or less. This stands in for inflows, because DIOC counts the migrants living in a country, not annual arrivals.
- *Employment gap*: native minus migrant employment rate, in percentage points; positive means migrants do worse.
- *Overqualification*: tertiary-educated workers in low- or medium-skill jobs (ISCO major groups 4–9).
- *Integration index*: the negative of the average standardised employment gap and overqualification gap. Higher means better inclusion.

---

## 3. Limitations
- DIOC counts migrants living in each country, not flows. Recent arrivals are a proxy for inflows.
- There is no wage information. Overqualification stands in for underused skills.
- Overqualification is computed from occupation codes (ISCO-88) for 2000/05 and taken from DIOC's own flag for 2010/15. Part of the jump between 2005 and 2010 may come from this change in method.
- 2000/05 have no age variable, so trends use ages 15+. The 2015 cross-section uses ages 15–64.
- Recent-arrival rates are adjusted for countries with many unknown durations of stay (e.g. Ireland ~46%, Iceland ~77%), assuming the unknowns split like the knowns.
- The 2015 data for AUT, BEL, CZE, EST, GRC, HUN, ISL, POL, SVK, SVN and TUR is 2010 data reweighted to 2015 totals. These countries are flagged and excluded in robustness checks.
- JPN and KOR are excluded because they define migrants by citizenship. US occupation data is incomplete. Canada counts some post-secondary non-tertiary education as tertiary, which inflates its skill share. Switzerland's inflow (138 per 1,000) is an unexplained outlier.
- With about 30 countries, all results are **correlational** and have limited statistical power.

---

## 4. How to run the notebook (new user)

### Requirements
- Python **3.10+**
- Packages:
  ```bash
  pip install -r requirements.txt
  ```

### Folder layout
```
DAEN400_Case-Study-6/
├── CS6_OECD_Migration_Analysis.ipynb
├── README.md
└── data/
    ├── dioc/
    │   ├── 2000-01/   FILE_B_T.csv, FILE_C_T.csv, FILE_D_T.csv  (+ other 2000 files, ignored)
    │   ├── 2005-06/   T1.4_2005.CSV, T1.5_2005.CSV, T1.6_2005.CSV  (+ other T-tables, ignored)
    │   ├── 2010-11/   DIOC_2010_11_File_B_quater_REV.csv, ..._File_C_quater_REV.csv, ..._File_D_bis_REV.csv
    │   └── 2015-16/   DIOC_2015_16_File_B_1.csv, ..._File_C_1.csv, ..._File_D_1.csv
    └── external/      (optional — see step 3)
```
The wave is read from the folder name, so keep the four folders named `2000-01`, `2005-06`, `2010-11`, `2015-16`. Download the DIOC files from the OECD DIOC database page. Unzip any archives that hold more than one file.

### Steps
1. **Open the notebook** in Jupyter or VS Code from the project folder, so that `data/dioc` resolves.
2. **Run Sections 1–2 first** and check:
   - the file table: every B, C and D file has a wave and a letter;
   - the column printout. If a file uses a column name the notebook does not recognise, add it to `COLUMN_ALIASES` (Section 3). File-letter mapping can be fixed in `FILE_OVERRIDES` (Section 2). The 2005 mapping is already included.
3. **External data (R&D, GDP):** downloaded automatically from the World Bank the first time and cached in `~/.cache/cs6_oecd`. If the download fails, put a World Bank CSV (or a `country, year, value` CSV) at `data/external/rd_gdp.csv` and `data/external/gdp_pc.csv`. A hand-entry template is written automatically if R&D is missing.
4. **Run all cells.** A full run takes about 1–3 minutes. Outputs:
   - `output/cs6_panel_country_wave.csv`: all metrics, country × wave
   - `output/cs6_crosssection_2015.csv`: 2015 cross-section with integration index and clusters
   - `output/figures/`: `q1_skill_trend.png`, `q2_skill_vs_integration.png`, `typology_quadrant.png`

### Optional: run on another machine without downloading the files again
1. On a machine that has the data, set `PACKAGE = True` in **Section 12** and run it. It writes compressed copies plus a `manifest.csv` to `upload/`.
2. Upload everything in `upload/` as assets of a GitHub **Release** (e.g. tag `v1`).
3. On the new machine, in **Section 1b**, set:
   ```python
   DATA_MODE    = "url"
   RELEASE_BASE = "https://github.com/<user>/<repo>/releases/download/v1/"
   ```
   Files download once into `~/.cache/cs6_oecd`, and later runs use the cache. Set `FORCE_REFRESH = True` to download again. For a private repo, set the `GITHUB_TOKEN` environment variable.

### Notebook map
| Section | Contents |
|---|---|
| 1 / 1b | Setup, paths, country flags; data source (local or URL) |
| 2–3 | File discovery, schema inspection, harmonised loading |
| 4 | Data-quality checks (coverage, unknown shares, age overlap) |
| 5 | Metric construction → country × wave panel |
| 6 | External indicators (R&D, GDP per capita) |
| 7–9 | Q1 trends, Q2 integration, Q3 long differences |
| 10 | Typology (quadrant + k-means) and exemplar candidates |
| 11 | Export |
| 12 | One-time packaging for hosting (not part of the analysis) |

---

**Data attribution:** OECD, Database on Immigrants in OECD Countries (DIOC); World Bank, World Development Indicators.


# FOR ZACH (To write the report): Feel free to delete once done.
Hopefully the above is sufficient enough to write the results section of the report.  Here are some additional parts of the report for you to write the rest of the document. 

## Methodologies
### Data Sources & Metric Construction

Our primary dataset is the OECD Database on Immigrants in OECD Countries (DIOC), which counts the migrant and native populations of each destination country by education, labor-force status, duration of stay and occupation. We used four waves (2000/01, 2005/06, 2010/11, 2015/16) and treated 2015/16, the most recent wave released, as the anchor year for the cross-country comparison. The analysis is limited to OECD member destinations; Japan and Korea are excluded because they define migrants by citizenship rather than country of birth. Innovation and income come from the World Bank World Development Indicators: R&D spending as a share of GDP and GDP per capita (PPP), each averaged over a ±1-year window around each wave.

Because each DIOC file is a separate breakdown that cannot be cross-tabulated with the others, every metric is built within a single file:

- **Skilled migration:** the tertiary-educated share of all foreign-born residents, and of *recent arrivals* (in the country 5 years or less). DIOC counts the migrants living in a country rather than annual flows, so recent arrivals per 1,000 residents serve as our proxy for inflows.
- **Receptiveness / labor-market integration:** the *employment gap* (native minus migrant employment rate, among the tertiary-educated) and the *overqualification gap* (the share of tertiary-educated workers in low- or medium-skill jobs, migrants minus natives). We use overqualification as our measure of underused skills because DIOC contains no wage data.
- **Integration index:** the negative of the average standardized employment and overqualification gaps, so higher means better inclusion.

Harmonizing the four waves required mapping inconsistent file names and column names onto one set of variables, using the broad three-level education classification throughout, and building two versions of the employment metrics. The 2000 and 2005 waves have no age variable, so trends use the 15+ population, while the 2015 cross-section uses ages 15–64. Overqualification comes from DIOC's own flag in 2010/15 and is computed from the older ISCO-88 occupation codes in 2000/05. Countries with many unknown durations of stay had their recent-arrival counts scaled up, assuming the unknowns split like the known cases. Countries whose 2015 data is 2010 data reweighted to 2015 totals are flagged for robustness checks.

### Analytical & Statistical Methods
#### MY WRITING

We relied on inferential and descriptive statistics rather than predictive modeling.  Each guiding question matched a specific method.

1. **Trends in skilled inflows (Q1).** Medians across OECD countries for each wave, computed on a balanced panel: only countries observed in all four waves, so changes reflect real movement and not a shifting of countries.

2. **Skill composition vs. integration (Q2):** Spearman rank correlations.  With around 30 countries a few outliers can dominate a Pearson correlation.  We backed these with OLS regressions of the integration gaps on the recent arrival skill share, controlling for log GDP per capida. 

3. **Skilled migration vs. innovation (Q3):** Spearman correlations in two forms:
   - **Levels (2015):** each country's tertiary share of recent arrivals vs. its R&D spending (% of GDP).
   - **Changes (2000→2015):** each country's change in the tertiary share of its foreign-born population vs. its change in R&D spending. Using changes compares each country with itself over time, which filters out fixed differences between countries such as national wealth, size or institutions.

   A robustness check repeats the changes test without the countries whose 2015 data is reweighted 2010 data. A regression on the same changes, controlling for income growth, was run as a secondary check and gave the same result.

4. **Typology & exemplay selection (Q4):** Countries were placed in quadrants using the inegration index against R&D intensity, with bubble size showing inflow intensity, and classified by rules based on the medians (high or low inflow $\times$ strong or weak integration $\times$ high or low R&D).  K-means clustering on the standardized features was a secondary check, scored by silhouette.  Exemplar countries were chosen from those groups, preferring countries whose 2015/16 data was actually observed rather than reweighted.


#### Claude Writing

Following our original plan, we relied on inferential and descriptive statistics rather than predictive modeling. Each guiding question was matched to a specific method:

1. **Trends in skilled inflows (Q1):** medians across OECD countries for each wave, computed on a *balanced panel*: only countries observed in all four waves, so changes reflect real movement and not a shifting set of countries.
2. **Skill composition vs. integration (Q2):** Spearman rank correlations, chosen because with about 30 countries a few outliers could dominate a Pearson correlation. We backed these with OLS regressions of the integration gaps on the recent-arrival skill share, controlling for log GDP per capita, with heteroskedasticity-robust (HC1) standard errors.
3. **Skilled migration vs. innovation (Q3):** a *long-difference* regression, Δ(R&D % GDP) on Δ(tertiary share of the foreign-born) from 2000 to 2015, controlling for income growth. Differencing removes fixed country characteristics such as institutions, language and size. A robustness check drops the countries with reweighted 2015 data.
4. **Typology & exemplar selection (Q4):** countries were placed in quadrants using the integration index against R&D intensity, with bubble size showing inflow intensity, and classified by rules based on the medians (high or low inflow × strong or weak integration × high or low R&D). K-means clustering on the standardized features was a secondary check, scored by silhouette. Exemplar countries were chosen from those groups, preferring countries whose 2015/16 data was actually observed rather than reweighted.

Because the sample is small (about 30 countries cross-sectionally, 23 in the long differences), we interpret all results as correlational and treat null results as "no detectable relationship" rather than evidence of no effect.


## Deviations from the Original Plan

Our original plan stated that we wanted to make our decisions based on inferential statistics rather than predictive modeling.  The final implementation matched our plan in many areas, however, there are 4 notable deviations from this plan.
- **Policy was evaluated qualitatively, not statistically.** The OECD and MIPEX policy sources were unreachable (data request yielded 504 errors) or didn't cover the fill time span.  Policy enters through comparisons rather than variables in regression.
- **"Number of skilled migrants" became shares and rates.**. DIOC counts the migrants living in each country rather than annual in/out flow.  We measured the tertiary-educated share of recent arrivals and recent arrivals per 1,000 residents.  
- **Our economic indicators shifted towards innovation.** Our plan called for the manufacturing index and GDP per capita as outcomes.  These were used as reference points rather than outcomes, opting to use R&D intensity as the innovation measure, since the case study's central question focuses on the realationship between innovation ecosystems and the benefits of skilled migrants.
- **We expected statistically significant results, but most were null.** Migrant skill composition did not predict integration gaps, and skilled-migration growth did not track R&D growth.  

We also added an additional unsupervised clustering step for the typpology, which the plan did not include.