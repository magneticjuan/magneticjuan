# Juan Sebastián Maldonado

<a href="https://github.com/magneticjuan"><img src="assets/read-in-english.svg" width="142" height="42" alt="Read in English"></a>

**Analista de datos · SQL, Python y Power BI · CTO en Puebliando por Colombia**

Trabajo con datos de ventas, reservas y CRM. Construyo reportes que el equipo puede usar y reviso la calidad de los datos que los alimentan. Como CTO de Puebliando por Colombia he trabajado en el tablero comercial interno y en la plataforma pública de reservas.

[Ver un análisis](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/README.es.md) · [Probar mi tablero](https://magneticjuan.github.io/booking-funnel-lab/?lang=es) · [Abrir el producto en producción](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=es)

<a href="https://github.com/magneticjuan/steam/blob/main/main.py"><img src="assets/python.svg" width="100" height="30" alt="Código de la API en Python"></a>
<a href="https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb"><img src="assets/jupyter.svg" width="105" height="30" alt="Notebook de análisis en Jupyter"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql"><img src="assets/sqlite.svg" width="102" height="30" alt="Consulta del embudo en SQLite"></a>
<a href="https://github.com/magneticjuan/booking-funnel-lab/blob/main/app.py"><img src="assets/fastapi.svg" width="110" height="30" alt="Implementación en FastAPI"></a>

[Análisis de datos](#análisis-de-datos) · [Ingeniería de datos](#ingeniería-de-datos) · [Calidad de datos](#calidad-de-datos) · [Salesforce CRM](#salesforce-crm)

## Análisis de datos

**Siniestros viales en Buenos Aires.** Entregué un informe en Power BI y notebooks de limpieza y exploración. La Comuna 1 tuvo el mayor conteo de la tabla de hechos con lesiones de 2019 a 2021, con **2.526 registros**. Un equipo de movilidad podría usar ese conteo para decidir qué zonas revisar primero y luego incorporar el volumen de tránsito para comparar el riesgo entre comunas.

<a href="https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/README.es.md"><img src="https://raw.githubusercontent.com/magneticjuan/Siniestros_Viales_BA/main/assets/borough-counts.png" width="640" alt="Registros de siniestros con lesiones por comuna. La Comuna 1 encabeza la gráfica con 2.526 registros"></a>

[Análisis y metodología](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/README.es.md) · [Informe en Power BI](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/Dashboard.pbix)

**Airbnb en Argentina.** Construí un informe en Power BI y un flujo en Python para anuncios, calendarios y reseñas. Una tabla intermedia quedó con **8.661.181 filas** tras unir el calendario con los anuncios y retirar las filas con datos faltantes en ese paso. Un operador de alojamientos podría comparar tarifas de propiedades similares para las mismas fechas antes de fijar su precio. [Proyecto e informe de Power BI](https://github.com/magneticjuan/Proyecto_Integrador) · [Notebook](https://github.com/magneticjuan/Proyecto_Integrador/blob/main/EDA.ipynb)

## Ingeniería de datos

**Booking Funnel Lab.** Construí un tablero interactivo y una API en FastAPI que comparten el cálculo en SQL. En la cohorte ficticia de marzo se pagaron **34 de 76 cotizaciones directas (44,7 %)** y **18 de 78 provenientes de búsqueda (23,1 %)**. Un equipo comercial podría usar esa diferencia para elegir qué canal investigar primero y revisar el seguimiento de cotizaciones y el proceso de pago antes de decidir qué cambiar.

<a href="https://magneticjuan.github.io/booking-funnel-lab/?lang=es"><img src="assets/booking-preview.es.png" width="640" alt="Ejemplo del embudo con 666 cotizaciones enviadas, 403 reservas confirmadas y 230 pagadas"></a>

[Probar el tablero](https://magneticjuan.github.io/booking-funnel-lab/?lang=es) · [Consulta SQL](https://github.com/magneticjuan/booking-funnel-lab/blob/main/sql/funnel.sql) · [Generación de datos estáticos](https://github.com/magneticjuan/booking-funnel-lab/blob/main/build_pages.py)

**API de Steam.** Transformé datos de juegos y reseñas de JSON a tablas Parquet consultables con FastAPI. Un endpoint devuelve el porcentaje de juegos gratuitos por año y estudio. Otro devuelve títulos similares. Un estudio independiente podría usar ambos para armar una lista de juegos comparables y ver con qué frecuencia otros estudios publican títulos gratuitos. [Notebook de limpieza de reseñas](https://github.com/magneticjuan/steam/blob/main/2.%20ETL%20Reviews.ipynb) · [Rutas de FastAPI](https://github.com/magneticjuan/steam/blob/main/main.py)

## Calidad de datos

Escribí pruebas automatizadas para pagos repetidos, pagos fallidos y eventos posteriores al corte. En una prueba, varios registros de pago para la misma cotización siguen produciendo **una sola reserva pagada**. Ese control protege la tasa de conversión que usa un equipo comercial al comparar canales. El notebook de siniestros muestra cómo revisé valores faltantes y duplicados antes del análisis.

<details>
<summary>Ver qué validan las pruebas del embudo</summary>

- Varios registros válidos de pago para una cotización cuentan como una sola reserva pagada.
- Los pagos fallidos, los anteriores a la confirmación y los eventos posteriores al corte quedan fuera del conteo de pagos.
- Una cohorte vacía tiene conteos de cero y conversión indefinida. Los datos publicados deben coincidir con la API para cada período disponible.

</details>

[Leer las pruebas automatizadas](https://github.com/magneticjuan/booking-funnel-lab/blob/main/tests/test_funnel.py) · [Ver las comprobaciones en Jupyter](https://github.com/magneticjuan/Siniestros_Viales_BA/blob/main/3.%20EDA.ipynb)

## Salesforce CRM

<img src="assets/salesforce.jpg" width="120" alt="Salesforce">

He revisado reglas de clasificación de leads en Salesforce. Un equipo de operaciones comerciales puede usar este tipo de revisión para investigar por qué un lead llegó a determinada cola y decidir qué regla ajustar. El caso público propuesto compararía las asignaciones esperadas con las observadas usando datos ficticios.

## Trabajo como CTO

**Intranet.** Implementé la conversión a pesos colombianos antes de sumar ventas y pagos. El tablero presenta esos totales y listados en una moneda común. Si en un período hay cotizaciones en COP y USD, un gerente comercial puede comparar la actividad en la misma unidad.

**KIT.** Trabajé con el equipo de Puebliando en el catálogo bilingüe y en la integración de pagos. El constructor permite explorar experiencias en un mapa y agregarlas al itinerario. Un viajero que planea un fin de semana cerca de Bogotá puede usar la versión en inglés, ver dónde queda cada parada y elegir qué experiencias combinar. [Abrir el constructor en producción](https://www.puebliandoporcolombia.net/arma-tu-experiencia?idioma=es)
