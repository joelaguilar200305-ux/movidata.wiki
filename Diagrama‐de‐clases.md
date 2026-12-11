# Diagrama de clases (UML)

El diagrama muestra las clases principales y cómo se relacionan. Las entidades del dominio (`Trip` y `Card`) representan los datos; el repositorio aísla el acceso a MongoDB detrás de una interfaz (`ITripRepository`); las estrategias de análisis comparten una misma interfaz (`IAnalysisStrategy`) y se construyen con una fábrica (`StrategyFactory`); la conexión a la base de datos (`MongoConnection`) es un Singleton.

[![Diagrama de clases de MoviData Panamá](images/class-diagram.png)](images/class-diagram.png)

*Figura 1. Diagrama de clases del proyecto, con los nombres tal como están en el código.*

## Clases principales

| Clase | Capa | Responsabilidad |
| --- | --- | --- |
| `Trip` y `Card` | Dominio | Entidades: un viaje y la tarjeta del usuario |
| `AppError` y sus derivadas | Dominio | Jerarquía de excepciones: `DataLoadError`, `RepositoryError`, `AnalysisError` |
| `ITripRepository` y `MongoTripRepository` | Repositorio | Acceso a los datos sin exponer MongoDB |
| `MongoConnection` | Configuración | Conexión única a Atlas (Singleton) |
| `IAnalysisStrategy` y 4 estrategias | Análisis | Demanda, perfiles, rutas y recaudación |
| `StrategyFactory` | Análisis | Crea la estrategia según su nombre (Factory Method) |
| `AnalysisResult` | Análisis | Resultado común de cualquier análisis |
| `ReportService` | Servicios | Carga los viajes, ejecuta el análisis y exporta CSV y JSON |

Más detalle en [Patrones de diseño y SOLID](Patrones-de-diseno-y-SOLID).

---
[Volver al índice](Home)

