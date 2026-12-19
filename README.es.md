# Juan Sebastián Maldonado

**Analista de datos · SQL, Python y Power BI · CTO en Puebliando por Colombia**

Trabajo con datos de ventas, reservas y CRM. Construyo reportes que el equipo puede usar y reviso la calidad de los datos que los alimentan. Como CTO de Puebliando por Colombia he trabajado en el tablero comercial interno y en la plataforma pública de reservas.

[Ver un análisis](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/README.es.md) · [Probar mi tablero](https://magneticjuan.github.io/booking-funnel-lab/?lang=es) · [Abrir el producto en producción](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=es) · [English](README.md)

<a href="https://github.com/magneticjuan/steam/blob/main/main.py"><img src="assets/python.svg" width="100" height="30" alt="Código de la API en Python"></a>
<a href="https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb"><img src="assets/jupyter.svg" width="105" height="30" alt="Notebook de análisis en Jupyter"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql"><img src="assets/sqlite.svg" width="102" height="30" alt="Consulta del embudo en SQLite"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/app.py"><img src="assets/fastapi.svg" width="110" height="30" alt="Implementación en FastAPI"></a>

[Análisis de datos](#análisis-de-datos) · [Ingeniería de datos](#ingeniería-de-datos) · [Calidad de datos](#calidad-de-datos) · [Salesforce CRM](#salesforce-crm)

## Análisis de datos

**Siniestros viales en Buenos Aires.** En la tabla de hechos con lesiones de 2019 a 2021, la Comuna 1 tuvo el mayor conteo entre las comunas, con **2.526 registros**. El notebook muestra cómo limpié y agrupé los datos. El informe en Power BI permite explorar los indicadores por comuna y otras dimensiones.

<a href="https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/README.es.md"><img src="https://raw.githubusercontent.com/magneticjuan/Siniestros_Viales_BA/main/assets/borough-counts.png" width="640" alt="Registros de siniestros con lesiones por comuna. La Comuna 1 encabeza la gráfica con 2.526 registros"></a>

[Análisis y metodología](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/README.es.md) · [Informe en Power BI](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/Dashboard.pbix) · [Notebook de Airbnb](https://github.com/magneticjuan/Proyecto_Integrador/blob/main/EDA.ipynb)

## Ingeniería de datos

**Booking Funnel Lab.** Una misma consulta SQL alimenta la API local en FastAPI y genera los datos del tablero público. Puedes descargar el código, ejecutar el proceso y comparar los resultados con la demo. Todos los registros de reservas de este proyecto son ficticios.

<a href="https://magneticjuan.github.io/booking-funnel-lab/?lang=es"><img src="assets/booking-preview.es.png" width="640" alt="Ejemplo del embudo con 666 cotizaciones enviadas, 403 reservas confirmadas y 230 pagadas"></a>

[Probar el tablero](https://magneticjuan.github.io/booking-funnel-lab/?lang=es) · [Consulta SQL](https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql) · [Generación de datos estáticos](https://github.com/magneticjuan/booking-funnel-lab/blob/main/build_pages.py)

**API de Steam.** Otro ejemplo parte de juegos y reseñas en JSON, los transforma con Python y guarda el resultado en archivos Parquet que consulta la API. [Notebook de limpieza de reseñas](https://github.com/magneticjuan/steam/blob/main/2.%20ETL%20Reviews.ipynb) · [Rutas de FastAPI](https://github.com/magneticjuan/steam/blob/main/main.py)

## Calidad de datos

¿Cómo sé si puedo confiar en un indicador de conversión? Para el embudo probé los casos que pueden cambiar el resultado, incluidos pagos repetidos, pagos fallidos y eventos posteriores al corte. El notebook de siniestros también muestra las comprobaciones de valores faltantes y duplicados antes del análisis.

<details>
<summary>Ver qué validan las pruebas del embudo</summary>

- Varios registros válidos de pago para una cotización cuentan como una sola reserva pagada.
- Los pagos fallidos, los anteriores a la confirmación y los eventos posteriores al corte quedan fuera del conteo de pagos.
- Una cohorte vacía tiene conteos de cero y conversión indefinida. Los datos publicados deben coincidir con la API para cada período disponible.

</details>

[Leer las pruebas automatizadas](https://github.com/magneticjuan/booking-funnel-lab/blob/main/tests/test_funnel.py) · [Ver las comprobaciones en Jupyter](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb)

## Salesforce CRM

<img src="assets/salesforce.jpg" width="120" alt="Salesforce">

He revisado reglas de clasificación de leads en Salesforce. El caso que construiría para el portafolio es una auditoría con datos ficticios de CRM que compare la clasificación esperada con la observada, revise duplicados y permita rastrear por qué cada lead se asignó a una cola.

## Trabajo como CTO

**Intranet.** Implementé la conversión a pesos colombianos antes de sumar ventas y pagos registrados en distintas monedas, de modo que los totales y los listados se puedan comparar en la misma moneda.

**KIT.** Trabajé con el equipo de Puebliando en el catálogo bilingüe y en la integración de pagos. El constructor de itinerarios permite explorar experiencias en un mapa y armar un viaje. [Abrir el constructor en producción](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=es)
