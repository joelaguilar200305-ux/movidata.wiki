MoviData se organiza en capas para separar los datos del negocio, el acceso a MongoDB, los análisis y la presentación de resultados.

## Capas

1. **Configuración:** parámetros y conexión a MongoDB.
2. **Dominio:** entidades `Trip` y `Card`, además de excepciones propias.
3. **Acceso a datos:** interfaz `ITripRepository` e implementación `MongoTripRepository`.
4. **Análisis:** estrategias intercambiables para demanda, rutas, perfiles y recaudación.
5. **Servicios:** coordinación de repositorio, estrategias y exportación.
6. **Presentación:** Power BI consume los archivos generados.

## Clases y responsabilidades

| Componente | Responsabilidad |
|---|---|
| `Trip` | Representar un viaje y sus atributos. |
| `Card` | Representar el tipo de usuario y el distrito asociados a una tarjeta. |
| `ITripRepository` | Definir operaciones de acceso a los viajes. |
| `MongoTripRepository` | Consultar e insertar viajes en MongoDB. |
| `IAnalysisStrategy` | Definir el contrato común de los análisis. |
| `AnalysisResult` | Estandarizar los resultados de las estrategias. |
| `DemandAnalysisStrategy` | Analizar demanda por hora y día. |
| `RoutesAnalysisStrategy` | Agrupar viajes por rutas, orígenes y destinos. |
| `RevenueAnalysisStrategy` | Calcular la recaudación por modo, día, tipo de usuario y ruta. |
| `ProfilesAnalysisStrategy` | Calcular perfiles por modo, tipo de usuario y distrito. |
| `StrategyFactory` | Crear la estrategia solicitada. |
| `ReportService` | Cargar los viajes, ejecutar el análisis y exportar los resultados a CSV y JSON. |
| `MongoConnection` | Centralizar la conexión a MongoDB mediante Singleton. |
| `DataLoader` | Leer, limpiar y validar el CSV. |

## Patrones y principios

- **Repository:** separa el acceso a MongoDB del resto de la aplicación.
- **Strategy:** permite intercambiar los algoritmos de análisis mediante una interfaz común.
- **Factory Method:** selecciona y construye la estrategia solicitada.
- **Singleton:** centraliza una instancia de conexión a MongoDB.
- **SOLID:** la documentación propone responsabilidad única, apertura a extensión, sustitución de Liskov, segregación de interfaces e inversión de dependencias.

## Diagrama de clases

El diagrama completo está en la página [[Diagrama‐de‐clases]]. Muestra las entidades `Trip` y `Card`, el repositorio, las cuatro estrategias con su fábrica, `ReportService`, `MongoConnection` y la jerarquía de excepciones `AppError`. El detalle de los patrones está en [Patrones de diseño y SOLID](Patrones-de-diseno-y-SOLID).
