# Juan Sebastián Maldonado

<a href="README.es.md"><img src="assets/read-in-spanish.svg" width="142" height="42" alt="Leer en español"></a>

**Data Analyst · SQL, Python & Power BI · CTO at Puebliando por Colombia**

I work with data from sales, reservations and CRM. I build reports people can use and check the data behind them. As CTO at Puebliando por Colombia, I’ve worked on the internal sales dashboard and the public booking platform.

[Explore an analysis](https://github.com/magneticjuan/Siniestros_Viales_BA) · [Try my dashboard](https://magneticjuan.github.io/booking-funnel-lab/) · [Open a live product](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=en)

<a href="https://github.com/magneticjuan/steam/blob/main/main.py"><img src="assets/python.svg" width="100" height="30" alt="Python API code"></a>
<a href="https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb"><img src="assets/jupyter.svg" width="105" height="30" alt="Jupyter analysis notebook"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql"><img src="assets/sqlite.svg" width="102" height="30" alt="SQLite funnel query"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/app.py"><img src="assets/fastapi.svg" width="110" height="30" alt="FastAPI implementation"></a>

[Data Analysis](#data-analysis) · [Data Engineering](#data-engineering) · [Data Quality](#data-quality) · [Salesforce CRM](#salesforce-crm)

## Data Analysis

**Road crashes in Buenos Aires.** I delivered a Power BI report and notebooks for cleaning and exploring crash records. Comuna 1 had the largest count in the 2019–2021 injury incidents table, with **2,526 records**. A mobility team could use this count to choose where to review crash locations first and add traffic volumes to compare risk across boroughs.

<a href="https://github.com/magneticjuan/Siniestros_Viales_BA"><img src="https://raw.githubusercontent.com/magneticjuan/Siniestros_Viales_BA/main/assets/borough-counts.png" width="640" alt="Road crash injury records by borough, led by Comuna 1 with 2,526 records"></a>

[Analysis and methodology](https://github.com/magneticjuan/Siniestros_Viales_BA) · [Power BI report](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/Dashboard.pbix)

**Airbnb in Argentina.** I built a Power BI report and a Python workflow for listings, calendars and reviews. An intermediate calendar table contained **8,661,181 rows** after I joined it with listings and removed rows with missing values at that step. A property manager could compare listed nightly prices for similar properties on the same dates before setting a rate. [Project and Power BI report](https://github.com/magneticjuan/Proyecto_Integrador) · [Notebook](https://github.com/magneticjuan/Proyecto_Integrador/blob/main/EDA.ipynb)

## Data Engineering

**Booking Funnel Lab.** I built an interactive dashboard and a FastAPI endpoint that share one SQL calculation. In the fictional March cohort, **34 of 76 direct quotes were paid (44.7%)**, compared with **18 of 78 quotes from search (23.1%)**. A sales team could use that gap to decide which channel to investigate first, then look at quote follow-up and checkout before changing its approach.

<a href="https://magneticjuan.github.io/booking-funnel-lab/"><img src="assets/booking-preview.en.png" width="640" alt="Booking Funnel Lab sample: 666 quotes sent, 403 bookings confirmed, and 230 paid"></a>

[Try the dashboard](https://magneticjuan.github.io/booking-funnel-lab/) · [SQL query](https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql) · [Static data build](https://github.com/magneticjuan/booking-funnel-lab/blob/main/build_pages.py)

**Steam API.** I turned game and review JSON into Parquet tables and a FastAPI service. One endpoint shows the share of free titles by developer and year. Another returns similar games for a given title. An indie studio could use both to shortlist comparable games and see how often similar studios release free titles. [Review ETL notebook](https://github.com/magneticjuan/steam/blob/main/2.%20ETL%20Reviews.ipynb) · [API routes](https://github.com/magneticjuan/steam/blob/main/main.py)

## Data Quality

I wrote automated checks for repeated payments, failed payments and events after the cutoff. In one test, multiple payment records for one quote still produce **one paid booking**. That check protects the conversion rate a sales team uses to compare channels. The road-crash notebook shows how I check missing values and duplicates before analysis.

<details>
<summary>See what the funnel tests check</summary>

- Several valid payment records for one quote still count as one paid booking.
- Failed payments, payments before confirmation and events after the cutoff stay out of the paid count.
- An empty cohort has zero counts and an undefined conversion. The published data must match the API for every supported period.

</details>

[Read the automated tests](https://github.com/magneticjuan/booking-funnel-lab/blob/main/tests/test_funnel.py) · [See the data checks in Jupyter](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb)

## Salesforce CRM

<img src="assets/salesforce.jpg" width="120" alt="Salesforce">

I’ve reviewed lead classification rules in Salesforce. A sales operations team can use that type of review to investigate why a lead landed in a particular queue and decide which rule to revisit. The proposed public case would compare expected and actual assignments using fictional CRM data.

## CTO work

**Intranet.** I implemented conversion to Colombian pesos before aggregating sales and payments. The dashboard reports totals and rankings in a common currency. A sales manager can compare activity in a period with both COP and USD quotes using the same reporting unit.

**KIT.** I worked with the Puebliando team on the bilingual catalog and payment integration. The live builder lets travelers browse experiences on a map and add them to an itinerary. A visitor planning a weekend near Bogotá can open the English version, see where each stop is and choose which experiences to combine. [Open the live itinerary builder](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=en)
