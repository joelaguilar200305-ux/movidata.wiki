# Descripción de los análisis

Los análisis siguen el patrón **Strategy**: todos implementan `IAnalysisStrategy.analyze(data)` y devuelven un `AnalysisResult` con un `kind` (nombre del análisis) y un diccionario `data`. Se crean con `StrategyFactory.create("demand" | "profiles" | "routes" | "revenue")`.

Cada análisis se calcula sobre **1,000,000 de viajes** leídos de MongoDB Atlas por páginas, y se exporta a la carpeta `exports/` para Power BI.

## 1. Demanda (`DemandAnalysisStrategy`, HU-09)

Mide cuándo viaja la gente.

| Resultado | Qué contiene |
| --- | --- |
| `trips_by_hour` | Viajes por hora del día (0 a 23) |
| `trips_by_day` | Viajes por día de la semana |
| `peak_hour`, `peak_day` | La hora y el día con más viajes |
| `peak_hours` | Todas las horas pico |
| `hour_day_matrix` | Una fila por combinación día-hora (base del mapa de calor) |

**Regla de hora pico:** una hora es pico si sus viajes igualan o superan el promedio por hora multiplicado por `PEAK_FACTOR = 1.5`. Con el dataset completo, las horas pico son **7, 8, 17 y 18**.

## 2. Perfiles (`ProfilesAnalysisStrategy`)

Mide quién viaja. Para cada categoría devuelve cantidad de viajes y porcentaje (`share_percent`).

| Resultado | Agrupa por |
| --- | --- |
| `by_mode` | Metro / Metrobus |
| `by_user_type` | Regular, Estudiante, Jubilado, Turista |
| `by_district` | Distrito de residencia |

Resultados con el dataset completo: Metrobus 55.05 % y Metro 44.95 %. Por tipo de usuario: Regular 68.27 %, Estudiante 19.84 %, Jubilado 8.88 % y Turista 3.01 %. Un valor vacío se agrupa como `Unknown`.

## 3. Rutas (`RoutesAnalysisStrategy`, HU-10)

Mide por dónde viaja la gente. Devuelve los **10 primeros** (parámetro `top_n`) de cada ranking:

| Resultado | Contenido |
| --- | --- |
| `top_routes` | Rutas con más viajes, con su porcentaje del total |
| `top_origins` | Orígenes más frecuentes |
| `top_destinations` | Destinos más frecuentes |

En el dataset completo, los 10 destinos principales son del Metrobus, con Corredor Sur en primer lugar (32,710 viajes).

## 4. Recaudación (`RevenueAnalysisStrategy`, HU-11)

Mide cuánto dinero se recauda, en balboas (PAB). La tarifa de cada viaje ya incluye el descuento de 50 % para estudiantes y jubilados, por lo que la suma refleja el efecto de esos descuentos.

| Resultado | Contenido |
| --- | --- |
| `total_revenue`, `average_fare` | Recaudación total y tarifa promedio |
| `by_mode` | Por modo de transporte, de mayor a menor |
| `by_day` | Por día, ordenado de lunes a domingo |
| `by_user_type` | Por tipo de usuario |
| `by_route` | Por ruta |

Cada tabla trae `trips`, `revenue` y `average_fare` por grupo.

## Cómo se ejecuta un análisis

```mermaid
sequenceDiagram
    participant S as export_reports.py
    participant R as ReportService
    participant F as StrategyFactory
    participant Repo as Repository
    participant A as Estrategia
    S->>R: run_analysis("demand")
    R->>F: create("demand")
    F-->>R: DemandAnalysisStrategy
    R->>Repo: get_page() por páginas de 1000
    Repo-->>R: lista de Trip
    R->>A: analyze(viajes)
    A-->>R: AnalysisResult
    S->>R: export_result(result)
    R-->>S: archivos CSV y JSON
```

## Archivos exportados

`ReportService.export_result` convierte cada resultado en CSV (tablas planas, UTF-8 con BOM para que Excel y Power BI lean bien los acentos) y en un JSON completo. Los valores sueltos (totales, hora pico) van juntos en `<análisis>_summary.csv`. En total son **22 archivos** en `exports/`: `demand_*`, `profiles_*`, `routes_*` y `revenue_*`.

Los archivos se nombran `<análisis>_<resultado>.csv`, por ejemplo `routes_top_destinations.csv`.


---
[Volver al índice](Home) · Anterior: Flujo de datos · Siguiente: Manejo de excepciones y logging
