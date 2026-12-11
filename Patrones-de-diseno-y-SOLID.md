# Patrones de diseño y principios SOLID

## Patrones aplicados

| Patrón | Dónde | Para qué |
| --- | --- | --- |
| **Repository** | `ITripRepository` (interfaz) y `MongoTripRepository` (implementación) | El resto del código pide viajes sin saber que hay MongoDB detrás. Para cambiar de base de datos se escribe otra implementación de la interfaz. |
| **Strategy** | `IAnalysisStrategy` y sus cuatro implementaciones (demanda, perfiles, rutas, recaudación) | Cada análisis es intercambiable. Para agregar uno nuevo se crea una clase nueva. |
| **Factory Method** | `StrategyFactory.create(kind)` con un registro `_registry` | Crea la estrategia a partir de su nombre. Un nombre inválido lanza `AnalysisError`. |
| **Singleton** | `MongoConnection` | Garantiza una sola conexión a Atlas en toda la aplicación. |

Además se usa **inyección de dependencias**: `ReportService(repository, folder, factory)` recibe el repositorio y la fábrica desde fuera, en lugar de crearlos por dentro. Por eso las pruebas pueden darle un repositorio falso en memoria, sin internet ni MongoDB.

### Diagrama de las relaciones

```mermaid
classDiagram
    class ITripRepository {
        <<interface>>
        +find_by_id()
        +find_by_filter()
        +count_documents()
        +aggregate()
        +get_page()
        +filter_trips()
    }
    class MongoTripRepository
    class IAnalysisStrategy {
        <<interface>>
        +analyze(data) AnalysisResult
    }
    class DemandAnalysisStrategy
    class ProfilesAnalysisStrategy
    class RoutesAnalysisStrategy
    class RevenueAnalysisStrategy
    class StrategyFactory {
        +create(kind)$
    }
    class ReportService
    class MongoConnection {
        <<singleton>>
    }
    ITripRepository <|.. MongoTripRepository
    IAnalysisStrategy <|.. DemandAnalysisStrategy
    IAnalysisStrategy <|.. ProfilesAnalysisStrategy
    IAnalysisStrategy <|.. RoutesAnalysisStrategy
    IAnalysisStrategy <|.. RevenueAnalysisStrategy
    StrategyFactory ..> IAnalysisStrategy : crea
    ReportService --> ITripRepository : usa
    ReportService --> StrategyFactory : usa
    MongoTripRepository --> MongoConnection : usa
```

## Principios SOLID

| Principio | Cómo se cumple en el proyecto |
| --- | --- |
| **S**: responsabilidad única | Cada clase hace una cosa: el repositorio consulta datos, cada estrategia analiza un tema, `ReportService` coordina y exporta, `MongoConnection` solo conecta. |
| **O**: abierto/cerrado | Se agregan análisis nuevos creando una estrategia y registrándola en la fábrica, sin modificar las existentes. |
| **L**: sustitución de Liskov | Cualquier estrategia puede usarse donde se espera `IAnalysisStrategy` y cualquier repositorio donde se espera `ITripRepository`. |
| **I**: segregación de interfaces | Las interfaces son pequeñas y específicas: `IAnalysisStrategy` tiene un único método (`analyze`). |
| **D**: inversión de dependencias | `ReportService` y las estrategias dependen de abstracciones (la interfaz del repositorio y `IAnalysisStrategy`), no de MongoDB directamente. |

## Flujo entre las capas

```text
scripts/export_reports.py
      │  crea
      ▼
ReportService ──pide viajes──► ITripRepository ◄── MongoTripRepository ──► MongoDB Atlas
      │
      ├──pide estrategia──► StrategyFactory ──► IAnalysisStrategy (demanda / perfiles / rutas / recaudación)
      │
      └──exporta──► exports/ (CSV y JSON) ──► Power BI
```

## Preguntas típicas de la sustentación

- **¿Qué pasa si cambiamos de MongoDB a otra base de datos?** Se crea otra clase que implemente `ITripRepository`; las estrategias y `ReportService` no cambian.
- **¿Cómo se agrega un análisis nuevo?** Se crea una clase que implemente `IAnalysisStrategy` y se registra en `StrategyFactory._registry`. No se toca el código existente (abierto/cerrado).
- **¿Por qué un Singleton para la conexión?** Para no abrir una conexión nueva a Atlas en cada consulta.
- **¿Por qué las pruebas no necesitan MongoDB?** Porque el repositorio es una interfaz: en las pruebas se sustituye por un objeto en memoria.


---
[Volver al índice](Home) · Anterior: Arquitectura y diseño · Siguiente: Diagrama de clases
