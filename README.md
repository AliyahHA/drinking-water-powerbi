# Where should an NGO invest in drinking water? A Power BI study

**One project, one country, a limited budget. Which country, and which kind of project?**

This is a Power BI dashboard I built for *Drinking Water For All* (DWFA), a fictional NGO from my OpenClassrooms Data Analyst course. It turns five public datasets on water access, health, population and political stability into one clear recommendation.

![Data model in Power BI: two dimensions (RegionCountry, Year) linked one-to-many to five fact tables](schema.PNG)

---

## The question

DWFA asked a donor for funding. If it is granted, it pays for **one activity in one country**:

| Activity | What it means |
|---|---|
| **Create** | Build water access where people have none |
| **Modernise** | Upgrade water that exists but isn't safe |
| **Consult** | Advise a government whose water policy isn't working |

The head of mission needed to see **where people struggle most** and **where DWFA can realistically work**, meaning the country has to be stable enough to run a project safely.

## What I found

- **Africa is where the need is.** In 2017, 70% of people in Africa had basic water, compared with 98% in Europe. Only 37% had safely managed water, compared with 94% in Europe. Deaths from unsafe water: 36 per 100,000 in Africa, 0.16 in Europe.
- **The gap is in the countryside.** In the ten lowest-access African countries, rural areas are always far behind the cities.
- **Each activity points to a different country:**

| Activity | Country | Why |
|---|---|---|
| Create | **Madagascar** | 54% basic access, 70% rural, stable (−0.3) |
| Modernise | **Ghana** | 81% basic access but only 36% safe, stable (+0.09) |
| Consult | **Sierra Leone** | Stable, yet 81 deaths per 100,000 |

**Recommendation: create water services in Madagascar.** About 12 million people have no basic water, most of them in rural areas, and the country is stable enough to run a project.

## How I did it

**1. Planned before building.** I turned every need in the kick-off meeting into a blueprint (which measure, which chart, which page), then sketched a mockup. See `Blueprint.docx`.

**2. Cleaned the data in Power Query.** Every step is recorded, so one click on Refresh repeats all of it. Examples:
- Removed a "China" row that already included Hong Kong, Macao and Taiwan. Keeping it would have counted about 100 million people twice.
- Kept missing safely managed values **blank, not zero**, because zero would mean "nobody has safe water" and drag the averages down.
- Converted population from thousands to people, and fixed country names so the files join correctly.

**3. Enriched it with two public sources.**
- **UN M49** country list: the original file grouped countries by WHO health regions, not continents.
- **World Bank** urban population (SP.URB.TOTL.IN.ZS): calculating it from the population file gave impossible values above 100%.

**4. Built a star schema.** Two dimensions (countries, years) filter five fact tables with one-to-many relationships, so a single slicer updates every page.

**5. Designed three pages that zoom in.** World → Continent → Country. The same six KPI cards sit on every page. The country page has one scatter plot per activity, which is where the decision is made.

**Key DAX measures:** basic and safely managed access %, a 2016 mortality snapshot (`ALL('Year')`), a policy-effectiveness score (access minus mortality), service-level tiers, and a 2017 access tier (Critical / Low / Medium / High).

## Accessibility and performance

- A consistent palette, a title on every chart, labelled values, and no text under 12 pt
- A small star model, cleaning done once in Power Query, and measures instead of extra columns

## Limits, honestly

- Figures are **averages of countries**, not weighted by population.
- Safely managed water is reported by only about half the countries (9 in Africa).
- Mortality data exists for **2016 only**, so it's shown as a snapshot, not a trend.

## What's in this repository

| File / folder | Content |
|---|---|
| `Aliyah_ELGAILY_p10_dashboard_112026.pbix` | The Power BI dashboard (open with Power BI Desktop, free) |
| `Aliyah_ELGAILY_p10_presentation_112026.pptx` | The presentation to the head of mission |
| `Blueprint.docx` | From business needs to charts |
| `DAN-P8-donnees/` | Source data provided for the project |
| `external_data/` | The two public datasets I added |

## Skills shown

Power BI · Power Query (M) · DAX · data modelling (star schema) · data cleaning · data storytelling · dashboard accessibility · turning a business question into a recommendation

## About me

I'm Aliyah, a data analyst with seven years of experience in the humanitarian sector. I know what a decision like this means on the ground, and I like building tools that make it clearer.

