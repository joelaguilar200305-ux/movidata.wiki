# Manejo de excepciones y logging

## Jerarquía de excepciones

Todas las excepciones propias viven en `domain/exceptions.py` y heredan de una base común, `AppError`. Así, quien llama puede capturar cualquier error del proyecto con un solo `except AppError`.

```text
Exception
  └── AppError                 Excepción base de la aplicación
        ├── DataLoadError      Error al leer o cargar datos (CSV ausente, formato inválido)
        ├── RepositoryError    Error de acceso a la base de datos (conexión, consulta, agregación)
        └── AnalysisError      Error durante el análisis o la exportación de resultados
```

| Excepción | Cuándo se lanza | Ejemplo |
| --- | --- | --- |
| `DataLoadError` | Falla la lectura o carga de datos | El archivo CSV no existe |
| `RepositoryError` | Falla la conexión o una consulta a MongoDB | Atlas no responde |
| `AnalysisError` | Falla un análisis o su exportación | Lista de viajes vacía, tipo de análisis no soportado, error al escribir un CSV |

```mermaid
classDiagram
    Exception <|-- AppError
    AppError <|-- DataLoadError
    AppError <|-- RepositoryError
    AppError <|-- AnalysisError
```

## Dónde se usan

- **Estrategias de análisis:** si reciben una lista vacía lanzan `AnalysisError` (por ejemplo, "Cannot analyze profiles: no trips provided"). Así no se calculan promedios ni porcentajes sobre cero datos.
- **`StrategyFactory.create`:** si piden un tipo que no existe lanza `AnalysisError("Unsupported analysis kind: ...")`, en lugar de dejar escapar un `KeyError` interno.
- **`ReportService`:** al exportar o resumir captura los errores de bajo nivel (`OSError`, `TypeError`, `ValueError`, `KeyError`) y los convierte en `AnalysisError`, conservando la causa original con `raise ... from error`.
- **Conexión (`MongoConnection`):** si faltan variables en `.env` lanza un error claro, y si Atlas no responde al `ping` cierra el cliente y propaga el error en vez de dejar una conexión a medias.

## Logging

La configuración está en `utils/logging_config.py`. La función `get_logger(nombre, nivel)` devuelve un logger que escribe en **dos destinos a la vez**:

- la consola;
- el archivo `logs/movidata.log` (en UTF-8).

Formato de cada línea:

```text
2026-12-11 12:00:00 | INFO | services.report_service | Loaded 1000000 trips from the repository
```

| Nivel | Uso en el proyecto |
| --- | --- |
| `INFO` | Avances normales: viajes cargados, análisis terminado, archivo exportado |
| `ERROR` | Fallos: no se pudo exportar un CSV o generar un resumen |

Cada módulo pide su logger con `get_logger(__name__)`, de modo que el nombre en el log indica de dónde viene el mensaje. La función evita duplicar mensajes si se llama varias veces con el mismo nombre.

Al ejecutar `python -m scripts.export_reports` se puede seguir el progreso en la consola, y el historial queda en `logs/movidata.log`. La carpeta `logs/` no se sube a GitHub.


---
[Volver al índice](Home) · Anterior: Descripción de los análisis · Siguiente: Dashboard en Power BI
