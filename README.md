# data-peru
miniproyectos con datos publicos de Peru

Lista bastante completa y actualizada (2026) de fuentes de datos públicos en Perú útiles para ciencia de datos, machine learning, GIS, econometría, periodismo de datos y analítica espacial.

# Fuentes de Datos Públicos para Ciencia de Datos en Perú (2026)

## 1. INEI — Microdatos Oficiales del Perú

### Portal principal
- https://www.inei.gob.pe/bases-de-datos/

### Catálogo oficial 2026
- https://www.gob.pe/institucion/inei/informes-publicaciones/2727403-catalogo-de-base-de-datos-2026

El INEI ofrece datasets en:
- CSV
- STATA (.dta)
- SPSS (.sav)
- DBF

Incluye:
- diccionarios de variables
- documentación metodológica
- cuestionarios

---

## Principales datasets del INEI

### ENAHO — Encuesta Nacional de Hogares

Usos:
- pobreza
- ingresos
- empleo
- informalidad
- educación
- consumo

Ideal para:
- machine learning socioeconómico
- clustering regional
- dashboards

---

### ENDES — Encuesta Demográfica y de Salud Familiar

Usos:
- salud pública
- anemia
- nutrición
- mortalidad infantil
- embarazo adolescente

Ideal para:
- modelos epidemiológicos
- causal inference
- análisis geoespacial

---

### ENAPRES

Programas presupuestales
Datos sobre:
- acceso a servicios
- educación
- salud
- seguridad ciudadana

---

### EPEN

Encuesta Permanente de Empleo Nacional.

---

### RENAMU

Registro Nacional de Municipalidades.

---

### EEA — Encuesta Económica Anual

Datos empresariales y productividad.

---

### Censos Nacionales

Incluye:
- población
- vivienda
- agropecuario
- mercados
- comisarías

---

# 2. Infraestructura de Datos Espaciales (IDE INEI)

## Geoportal oficial
- https://ide.inei.gob.pe/

Incluye:
- shapefiles
- mapas censales
- capas geográficas
- centros poblados
- límites administrativos
- servicios WMS/WFS
- metadata

Ideal para:
- GeoPandas
- QGIS
- PostGIS
- mapas choropleth
- análisis espacial
- clustering geográfico
- modelos de accesibilidad

---

# 3. Geo Perú — Plataforma Geoespacial Nacional

## Portal
- https://www.geoidep.gob.pe/

Incluye:
- hidrografía
- carreteras
- catastros
- ecosistemas
- riesgos naturales
- capas ministeriales
- minería

Ideal para:
- GIS analytics
- remote sensing
- modelos territoriales

---

# 4. Portal Nacional de Datos Abiertos

## Portal
- https://www.datosabiertos.gob.pe/

Contiene datasets de:
- transporte
- salud
- educación
- criminalidad
- turismo
- presupuesto público
- municipalidades
- clima

Formatos:
- CSV
- XLSX
- API CKAN

---

# 5. BCRP — Banco Central de Reserva del Perú

## Estadísticas oficiales
- https://estadisticas.bcrp.gob.pe/estadisticas/series/

Incluye:
- inflación
- PBI
- tipo de cambio
- tasas de interés
- exportaciones
- commodities

Ideal para:
- forecasting
- econometría
- ARIMA
- Prophet
- macroeconomía

---

# 6. MINSA — Salud Pública

## REUNIS
- https://www.minsa.gob.pe/reunis/

Incluye:
- mortalidad
- vacunación
- COVID-19
- anemia
- enfermedades

---

# 7. ESCALE — MINEDU

## Portal
- https://escale.minedu.gob.pe/

Datos:
- colegios
- matrícula
- docentes
- infraestructura
- rendimiento escolar

Ideal para:
- educación analytics
- mapas educativos
- inequidad territorial

---

# 8. SENAMHI — Datos Climáticos

## Portal
- https://www.senamhi.gob.pe/

Incluye:
- lluvia
- temperatura
- humedad
- estaciones meteorológicas

Ideal para:
- climate analytics
- agricultura
- forecasting climático

---

# 9. ANA — Autoridad Nacional del Agua

## Portal
- https://www.ana.gob.pe/

Datos:
- recursos hídricos
- cuencas
- monitoreo de agua

---

# 10. OSINERGMIN

## Portal
- https://www.osinergmin.gob.pe/

Datos:
- energía
- minería
- combustibles
- electricidad

---

# 11. INGEMMET — Geología y Minería

## GeoCatmin
- https://geocatmin.ingemmet.gob.pe/

Incluye:
- concesiones mineras
- geología
- geoquímica
- fallas geológicas

Ideal para:
- spatial ML
- geociencia
- minería

---

# 12. MINAM — Ministerio del Ambiente

## GeoBosques
- https://geobosques.minam.gob.pe/

Datos:
- deforestación
- bosques
- Amazonía
- cambio de uso de suelo

---

# 13. Transporte y Movilidad

## ATU Lima
- https://www.atu.gob.pe/

Datos:
- rutas
- corredores
- movilidad urbana

---

# 14. APIs y Librerías Útiles (2026)

## inei-microdatos
- https://pypi.org/project/inei-microdatos/

Permite descargar microdatos automáticamente.

---

## PyPeruStats
- https://pypi.org/project/perustats/

Integra:
- INEI
- BCRP

---

# 15. Ideas de Proyectos de Ciencia de Datos

## Machine Learning
- predicción de pobreza
- abandono escolar
- anemia infantil
- informalidad laboral

---

## GIS / Spatial Data Science
- mapas de criminalidad
- accesibilidad hospitalaria
- desigualdad territorial
- expansión urbana

---

## NLP
- análisis de normas del Estado
- minería de noticias peruanas
- análisis político

---

## Forecasting
- inflación
- empleo
- lluvias
- tipo de cambio

---

# Stack Recomendado (2026)

## Python
- pandas
- polars
- geopandas
- duckdb
- statsmodels
- xgboost

---

## GIS
- QGIS
- PostGIS
- Kepler.gl

---

## Visualización
- Power BI
- Tableau
- Plotly
- Streamlit

---

# Recomendación Práctica

Ruta sugerida:

1. Aprender ENAHO
2. Aprender manejo de UBIGEO
3. Aprender GeoPandas + shapefiles del INEI
4. Integrar microdatos + geodatos
5. Construir dashboards territoriales

Esto permite desarrollar proyectos avanzados de ciencia de datos aplicada al Perú.
