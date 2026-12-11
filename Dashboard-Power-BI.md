# Dashboard en Power BI

El dashboard **MoviData Panamá: Inteligencia de movilidad urbana** no se conecta a MongoDB. Lee los **22 archivos CSV y JSON** de la carpeta `exports/`, que genera Python con `python -m scripts.export_reports`.

```mermaid
flowchart LR
    A[(MongoDB Atlas)] --> B[Python: 4 análisis]
    B --> C[exports/ CSV y JSON]
    C --> D[Power BI]
```

![Dashboard MoviData Panamá](images/dashboard-movidata.png)

*Figura 1. Vista general del dashboard en Power BI Desktop (página MOVIDATA).*

## Visualizaciones

| Zona | Visualización | Qué muestra |
| --- | --- | --- |
| Indicadores | **Total viajes** | 1,000,000 de viajes analizados |
| Indicadores | **Recaudación** | 252,450.16 PAB en total |
| Indicadores | **Hora pico** | 17:00 |
| Indicadores | **Día pico** | Saturday (sábado) |
| Filtros | **Densidad por hora, por día y por zona** | Botones Alta / Media / Baja para filtrar por nivel de densidad |
| Filtros | **Transporte** | Botones Metro / Metrobus para filtrar el modo |
| Mapa | **Mapa de calor interactivo** | Concentración de viajes en el mapa de Panamá, con leyenda Alta, Media y Baja |
| Gráficos | **Demanda por hora** | Viajes en cada hora del día; las barras se colorean según la densidad |
| Gráficos | **Demanda por día** | Viajes por día de la semana |
| Gráficos | **Rutas más utilizadas** | Ranking de rutas: Línea 1, Línea 2, C800-Albrook, C500-Tocumen, M500-Las Cumbres |
| Gráficos | **Recaudación por transporte** | Gráfico circular: Metro B/. 135,380.05 (53.63 %) y Metrobus B/. 117,070.11 (46.37 %) |

## Cómo usarlo

- Los gráficos son **interactivos**: al hacer clic en una barra, un botón de densidad o un modo de transporte, el resto del tablero se filtra.
- Las tarjetas superiores resumen el estado general.
- El código de colores es el mismo en todo el tablero: **naranja = densidad alta**, **amarillo = media**, **verde = baja**.

## Relación con los análisis de Python

| Visual | Archivos de `exports/` |
| --- | --- |
| Demanda por hora, por día, hora y día pico, mapa de calor | `demand_*.csv` |
| Rutas más utilizadas | `routes_top_routes.csv` |
| Recaudación por transporte | `revenue_by_mode.csv` |
| Filtro y distribución por modo | `profiles_by_mode.csv` |

## Archivo y actualización de datos

**Archivo:** `MOVIDATA.pbix`, en la carpeta principal del repositorio

1. Ejecutar `python -m scripts.export_reports` para regenerar `exports/`.
2. En Power BI abrir el `.pbix` y presionar **Actualizar**.
3. Si no encuentra los archivos: *Transformar datos → Configuración de origen de datos → Cambiar origen* y apuntar a la carpeta `exports/`.

---
[Volver al índice](Home) · Anterior: Manejo de excepciones y logging · Siguiente: Instalación y configuración


**Ver también:** [Visualización en Power BI](Visualización-en-Power-BI), con el detalle de las visualizaciones del tablero.

