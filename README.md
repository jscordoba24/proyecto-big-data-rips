# Demanda de atenciones en salud en Colombia con Big Data (RIPS 2009–2021)

Proyecto aplicado de Big Data que integra, depura y analiza los Registros Individuales de Prestación de Servicios de Salud (RIPS) del Ministerio de Salud y Protección Social, para caracterizar y proyectar la demanda de atenciones por territorio, tipo de servicio y diagnóstico.

La base publicada tiene 38 millones de filas, que suman 3.833 millones de atenciones. Cada fila es un conteo agregado, no un paciente, y no contiene datos personales.

## Resultados principales

- **Calidad de los datos.** El 34,2 % de las filas publicadas son copias exactas y el 51 % tenía tildes dañadas. La base depurada queda en 24,8 millones de filas.
- **Proyección.** Un método simple, que combina el valor del año anterior con la media de tres años, obtuvo un WAPE medio del 40,0 %, frente al 45,5 % del mejor modelo de MLlib. Para 2022 proyecta 216 millones de atenciones.
- **Segmentación.** K-means identificó cuatro perfiles de demanda entre 1.054 municipios.

## Contenido

| Archivo | Contenido |
|---|---|
| [Fase 1](notebooks/fase_1_entendimiento_del_negocio.ipynb) | Entendimiento del negocio |
| [Fase 2](notebooks/fase_2_tecnologias.ipynb) | Tecnologías y descarga de los datos |
| [Fase 3](notebooks/fase_3_entendimiento_de_los_datos.ipynb) | Exploración y calidad de los datos |
| [Fase 4](notebooks/fase_4_preparacion_de_los_datos.ipynb) | Limpieza y construcción de la capa oro |
| [Fase 5](notebooks/fase_5_analisis_de_resultados.ipynb) | Modelos, evaluación y conclusiones |
| [Panel departamental](datos/panel_departamental.parquet) | Atenciones por territorio, tipo, capítulo CIE-10 y año (29.900 filas) |
| [Perfil municipal](datos/perfil_municipal.parquet) | Composición de diagnósticos de 1.054 municipios |

## Arquitectura

Los datos se guardan en Parquet en Google Drive y se procesan con Apache Spark en tres capas.

| Capa | Contenido |
|---|---|
| Bronce | Datos tal como llegan de la API de datos.gov.co |
| Plata | Tipos corregidos, tildes reparadas y códigos separados de los nombres |
| Oro | Base depurada y tablas agregadas para el análisis y los modelos |

## Cómo ejecutarlo

Los notebooks están hechos para Google Colab y se ejecutan en orden, de la fase 1 a la fase 5. Piden acceso a Google Drive para guardar las capas de datos. La descarga completa puede tardar cerca de una hora o más, según la carga del portal, y no requiere llave ni cuenta en datos.gov.co.

## Limitaciones

- La base publicada está truncada. Faltan siete departamentos y Casanare está incompleto, por lo que el análisis cubre 24 departamentos y Bogotá.
- No hay datos de población, edad, sexo ni costo. Los municipios se comparan por proporciones, no por tasas.
- Parte de la variación anual refleja cambios en el reporte y no en la demanda.

## Fuente y licencia de los datos

Ministerio de Salud y Protección Social. [Registros Individuales de Prestación de Servicios de Salud – RIPS](https://www.datos.gov.co/d/4k9h-8qiu), datos.gov.co. Licencia [Creative Commons Atribución-CompartirIgual 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es). Las tablas de `datos/` son derivadas de esa base, fueron depuradas y agregadas, y se distribuyen con la misma licencia.
