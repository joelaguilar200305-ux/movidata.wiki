MoviData se organiza en capas para separar los datos del negocio, el acceso a MongoDB, los análisis y la presentación de resultados.

## Capas

1. **Configuración:** parámetros y conexión a MongoDB.
2. **Dominio:** entidades `Viaje` y `Tarjeta`, además de excepciones propias.
3. **Acceso a datos:** interfaz `IViajeRepository` e implementación `MongoViajeRepository`.
4. **Análisis:** estrategias intercambiables para demanda, rutas, perfiles y recaudación.
5. **Servicios:** coordinación de repositorio, estrategias y exportación.
6. **Presentación:** Power BI consume los archivos generados.

## Clases y responsabilidades

| Componente | Responsabilidad |
|---|---|
| `Viaje` | Representar un viaje y sus atributos. |
| `Tarjeta` | Representar el tipo de usuario y el distrito asociados a una tarjeta. |
| `IViajeRepository` | Definir operaciones de acceso a los viajes. |
| `MongoViajeRepository` | Consultar e insertar viajes en MongoDB. |
| `IAnalysisStrategy` | Definir el contrato común de los análisis. |
| `AnalysisResult` | Estandarizar los resultados de las estrategias. |
| `DemandAnalysis` | Analizar demanda por hora y día. |
| `RoutesAnalysis` | Agrupar viajes por rutas, orígenes y destinos. |
| `ProfilesAnalysisStrategy` | Calcular perfiles por modo, tipo de usuario y distrito. |
| `StrategyFactory` | Crear la estrategia solicitada. |
| `ReportService` / `ReporteService` | Coordinar el análisis y exportar resultados. Confirmar el nombre usado actualmente en el repositorio. |
| `ConexionMongo` | Centralizar la conexión mediante Singleton, según la documentación técnica. |
| `DataLoader` | Leer, limpiar y validar el CSV. |

## Patrones y principios

- **Repository:** separa el acceso a MongoDB del resto de la aplicación.
- **Strategy:** permite intercambiar los algoritmos de análisis mediante una interfaz común.
- **Factory Method:** selecciona y construye la estrategia solicitada.
- **Singleton:** centraliza una instancia de conexión a MongoDB.
- **SOLID:** la documentación propone responsabilidad única, apertura a extensión, sustitución de Liskov, segregación de interfaces e inversión de dependencias.

## Diagrama de clases

La wiki ya incluye una página titulada [[FASE1: Diagrama‐de‐clases]]. Se recomienda conservar el diagrama allí y actualizar la descripción para reflejar `Tarjeta` con `card_id`, `user_type` y `district`, la relación de uno a muchos con `Viaje`, y las estrategias añadidas posteriormente.