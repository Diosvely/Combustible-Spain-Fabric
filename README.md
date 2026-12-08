# ⛽ CombustibleSpain: análisis de precios de carburante en España

> **En Canarias, el carburante sale de media 0,228 € más barato que en la Península.**
> Este proyecto lo mide con los precios oficiales de 11.758 gasolineras, y además
> compara provincias, marcas y tipos de combustible.

Solución analítica de extremo a extremo sobre **Microsoft Fabric**, construida como proyecto
de preparación para la certificación **DP-600** (*Implementing Analytics Solutions Using Microsoft Fabric*).

Analiza los precios oficiales de los carburantes en las estaciones de servicio de España:
evolución temporal, comparativa geográfica (con Canarias como caso de estudio), rankings de
provincias y marcas, y diferencias entre tipos de combustible.

## 📌 Cifras clave

| Indicador | Valor |
|---|---|
| Precio actual | 1,78 € |
| Media histórica | 1,51 € |
| Ahorro de Canarias frente a la Península | 0,228 € |
| Diferencial del combustible premium | 0,115 € |
| Gasolineras analizadas | 11.758 |

Datos hasta el 15/08/2026.

## 📊 Arquitectura

Arquitectura medallion (**Bronze → Silver → Gold**) sobre Lakehouses de Fabric, con un modelo
semántico en **Direct Lake** encima de la capa Gold.

<img width="691" height="469" alt="Arquitectura del proyecto en Fabric" src="https://github.com/user-attachments/assets/86f54672-626a-4587-be9a-e5d2475daa85" />

Orquestación mediante un *task flow* de Fabric que refleja el flujo Bronze → Silver → Gold → Visualize.

## ⭐ Modelo semántico

Esquema en estrella con `fact_precios` en el centro y cuatro dimensiones. Todas las tablas de
datos en modo Direct Lake; la tabla de medidas es calculada.

Relaciones (todas activas, Many → One, filtro unidireccional):

<img width="699" height="221" alt="Relaciones del modelo semántico" src="https://github.com/user-attachments/assets/816b19c4-7e2f-4f0d-8a36-b02211f20975" />

<img width="689" height="338" alt="Esquema en estrella del modelo" src="https://github.com/user-attachments/assets/90ea44ba-9cf9-44e9-9cf3-2166f23917b5" />

## 📈 Informe

`rpt_CombustibleSpain_Analisis`: *thin report* conectado en vivo al modelo, con cuatro páginas:

- **Resumen Ejecutivo**: KPIs (precio actual, variación YoY, nº de gasolineras, última fecha), tendencia con media móvil, precio por provincia y slicer de combustible.
- **Análisis Temporal**: precio medio frente al año anterior, YTD y variación YoY % por mes.
- **Análisis Geográfico**: Canarias frente a Península, ahorro, diferencia frente a la media nacional por provincia y tabla con ranking y semáforo.
- **Marcas y Combustibles**: ranking de marcas, precio por tipo de combustible y diferencial premium.

## 🧩 Decisiones técnicas

### 1. Direct Lake en lugar de Import

El modelo consulta directamente los Parquet de `lh_Gold` sin importar datos. Consultas rápidas
sobre volúmenes grandes y sin duplicar el almacenamiento. Contrapartida: el modelo depende de
que el Lakehouse exista (ver «Limitaciones y estado» más abajo).

### 2. Corrección del desajuste entre calendario y datos

`dim_calendario` llega hasta el 31/12/2026, pero `fact_precios` solo tiene datos hasta el
15/08/2026. Dos medidas (`Precio Actual` y `Ultima Fecha`) usaban `MAX(dim_calendario[Fecha])`
y devolvían una fecha sin datos (BLANK / 31-dic). Se corrigieron tomando el máximo del hecho y
liberando el filtro de calendario:

<img width="615" height="84" alt="Medida DAX corregida para tomar la última fecha con datos" src="https://github.com/user-attachments/assets/1fdd3233-7f79-4386-bdce-e4a5b0b5685a" />

### 3. Geolocalización cruzando dimensiones (CROSSFILTER)

Al construir el mapa por provincia, todas las provincias devolvían la misma coordenada (el
centro de España). Causa: `dim_geografia` y `dim_estacion` cuelgan ambas de `fact_precios` con
relaciones unidireccionales, así que el filtro de provincia no llega a la tabla de estaciones
(donde están las coordenadas). Solución sin tocar el diseño del modelo: filtrado bidireccional
local en la medida.

<img width="612" height="160" alt="Medida DAX con CROSSFILTER para las coordenadas por provincia" src="https://github.com/user-attachments/assets/85d15d2d-0206-4ea8-9420-aee7eba88d57" />

### 4. Barras por provincia en vez de mapa (alternativa)

Los visuales de mapa estaban deshabilitados a nivel de tenant durante gran parte del desarrollo.
El análisis geográfico se resolvió con barras y tabla; el modelo quedó preparado
(`dataCategories` de Latitud/Longitud/Provincia/Municipio/C_P) para migrar a mapa cuando se habilite.

### 5. Edición del modelo con TMDL y `ref table`

Las medidas se modificaron desde la vista TMDL usando `ref table _Medidas` (referencia a la
tabla), no `createOrReplace table`, que habría reemplazado la tabla entera y borrado el resto de medidas.

## 🗂️ Contenido del repositorio

| Prefijo | Tipo de elemento de Fabric |
|---|---|
| `lh_` | Lakehouses (Bronze, Silver y Gold) |
| `nb_` | Notebooks: ingesta, EDA, limpieza, optimización, pruebas, calendario y modelo dimensional |
| `pl_` | Pipelines de datos (ingesta semanal y optimización de Bronze y Silver) |
| `ms_` | Modelo semántico `ms_Combustible` en formato TMDL |
| `rpt_` | Informe `rpt_CombustibleSpain_Analisis` |
| `map_` | Mapa |

## 🔁 Control de versiones (Git)

Workspace conectado a este repositorio mediante la integración Git de Fabric.

- **Qué se versiona:** definición del modelo semántico (TMDL), definición del informe (páginas y visuales) y metadatos de los Lakehouses (esquema y nombres de tabla).
- **Qué NO se versiona:** los datos físicos de los Lakehouses (los Parquet de Bronze/Silver/Gold). Git guarda la definición del proyecto, no los datos.

> **Nota de configuración inicial:** Fabric no puede conectar contra un repositorio completamente
> vacío. Si el primer commit falla, inicializa el repo con una rama `main` que tenga al menos este
> README, y vuelve a conectar el workspace apuntando a esa rama.

## ⚠️ Limitaciones y estado

- **Entorno de trial.** Construido sobre una capacidad de prueba de Fabric. El trial ha expirado: `lh_Gold` ya no está disponible y, por ser Direct Lake, el informe no se puede abrir en vivo. Este repositorio conserva la definición del proyecto, no los datos.
- **Ventana de datos:** hasta el 15/08/2026.
- **Mapa geográfico:** pendiente de conectar las medidas Latitud/Longitud Provincia al visual (habilitar antes "Upgrade map" → mapa de Azure).

## 📚 Relación con el DP-600

Este proyecto cubre elementos de las cuatro áreas del examen:

| Área del examen | Cubierto en el proyecto |
|---|---|
| Preparar y servir datos | Arquitectura medallion, Lakehouses, Direct Lake |
| Implementar y gestionar modelos | Star schema, relaciones, 34 medidas DAX, TMDL |
| Explorar y analizar datos | Consultas DAX con funciones INFO, análisis del modelo |
| Mantener la solución | Integración Git, versionado, ciclo de vida (ALM) |

**Conceptos DAX aplicados:** contexto de filtro, `CALCULATE`, `ALL`/`ALLSELECTED`/`ALLEXCEPT`,
`CROSSFILTER`, inteligencia de tiempo (`TOTALYTD`, `SAMEPERIODLASTYEAR`, `DATESINPERIOD`),
`RANKX`, `SWITCH`, `DIVIDE`.

<img width="709" height="311" alt="Captura del proyecto relacionada con el DP-600" src="https://github.com/user-attachments/assets/c5d60045-594a-4e52-87ab-30905186d6a5" />
