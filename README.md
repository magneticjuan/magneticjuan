# Juan Sebastián Maldonado

**Data Analyst · SQL, Python & Power BI · CTO at Puebliando por Colombia**

I work with data from sales, reservations and CRM. I build reports people can use and check the data behind them. As CTO at Puebliando por Colombia, I’ve worked on the internal sales dashboard and the public booking platform.

[Explore an analysis](https://github.com/magneticjuan/Siniestros_Viales_BA) · [Try my dashboard](https://magneticjuan.github.io/booking-funnel-lab/) · [Open a live product](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=en) · [Español](README.es.md)

<a href="https://github.com/magneticjuan/steam/blob/main/main.py"><img src="assets/python.svg" width="100" height="30" alt="Python API code"></a>
<a href="https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb"><img src="assets/jupyter.svg" width="105" height="30" alt="Jupyter analysis notebook"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql"><img src="assets/sqlite.svg" width="102" height="30" alt="SQLite funnel query"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/app.py"><img src="assets/fastapi.svg" width="110" height="30" alt="FastAPI implementation"></a>

[Data Analysis](#data-analysis) · [Data Engineering](#data-engineering) · [Data Quality](#data-quality) · [Salesforce CRM](#salesforce-crm)

## Data Analysis

**Road crashes in Buenos Aires.** In the 2019–2021 injury incidents table I analyzed, Comuna 1 had the most records among named boroughs, at **2,526**. The notebook shows how the data was cleaned and grouped. The Power BI report lets you explore the indicators by borough and other dimensions.

<a href="https://github.com/magneticjuan/Siniestros_Viales_BA"><img src="https://raw.githubusercontent.com/magneticjuan/Siniestros_Viales_BA/main/assets/borough-counts.png" width="640" alt="Road crash injury records by borough, led by Comuna 1 with 2,526 records"></a>

[Analysis and methodology](https://github.com/magneticjuan/Siniestros_Viales_BA) · [Power BI report](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/Dashboard.pbix) · [Airbnb analysis notebook](https://github.com/magneticjuan/Proyecto_Integrador/blob/main/EDA.ipynb)

## Data Engineering

**Booking Funnel Lab.** One SQL query feeds the local FastAPI endpoint and generates the data for the public static dashboard. You can download the code, run the reporting pipeline and check the output against the live demo. All booking records in this project are fictional.

<a href="https://magneticjuan.github.io/booking-funnel-lab/"><img src="assets/booking-preview.en.png" width="640" alt="Booking Funnel Lab sample: 666 quotes sent, 403 bookings confirmed, and 230 paid"></a>

[Try the dashboard](https://magneticjuan.github.io/booking-funnel-lab/) · [SQL query](https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql) · [Static data build](https://github.com/magneticjuan/booking-funnel-lab/blob/main/build_pages.py)

**Steam API.** A second example goes from raw game and review JSON through Python transformations to Parquet files queried by FastAPI. [Review ETL notebook](https://github.com/magneticjuan/steam/blob/main/2.%20ETL%20Reviews.ipynb) · [API routes](https://github.com/magneticjuan/steam/blob/main/main.py)

## Data Quality

How do I tell whether a conversion number is trustworthy? In Booking Funnel Lab I tested the cases that can change the answer, including repeated payments, failed payments and events after the observation cutoff. The road-crash notebook also shows missing-value and duplicate checks before analysis.

<details>
<summary>See what the funnel tests check</summary>

- Several valid payment records for one quote still count as one paid booking.
- Failed payments, payments before confirmation and events after the cutoff stay out of the paid count.
- An empty cohort has zero counts and an undefined conversion. The published data must match the API for every supported period.

</details>

[Read the automated tests](https://github.com/magneticjuan/booking-funnel-lab/blob/main/tests/test_funnel.py) · [See the data checks in Jupyter](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb)

## Salesforce CRM

<img src="assets/salesforce.jpg" width="120" alt="Salesforce">

I’ve reviewed lead classification rules in Salesforce. The portfolio case I’d build from that experience is a lead audit with fictional CRM data: compare expected and actual classification, review duplicates and trace the reason each lead was assigned to a queue.

## CTO work

**Intranet.** I implemented conversion to Colombian pesos before aggregating sales and payments recorded in different currencies, so the totals and rankings use a common currency.

**KIT.** I worked with the Puebliando team on the bilingual catalog and payment integration. The live itinerary builder lets you explore experiences on a map and put together a trip. [Open the live itinerary builder](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=en)
