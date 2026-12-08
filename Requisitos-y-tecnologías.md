| Tecnología | Versión documentada | Uso |
|---|---:|---|
| Python | 3.12 o superior | Lenguaje principal y procesamiento de datos. |
| VS Code | Versión estable | Entorno de desarrollo. |
| MongoDB | 7.x en la documentación técnica; Atlas documenta un clúster 8.0.34 | Almacenamiento y consulta de viajes. |
| PyMongo | 4.x; dependencia `>=4,<5` | Conexión de Python con MongoDB. |
| pandas | La versión depende del entorno | Lectura, limpieza y análisis tabular. |
| NumPy | La versión depende del entorno | Generación y procesamiento numérico. |
| matplotlib | 3.11.2 en la evidencia del EDA | Gráficos del análisis exploratorio. |
| Git y GitHub |  | Control de versiones y colaboración. |
| Jira Software | Cloud | Planificación de épicas, historias y sprints. |
| Power BI Desktop |  | Visualización de los archivos exportados. |

Las versiones exactas instaladas pueden variar. Para preparar el entorno se recomienda seguir `requirements.txt`, que es la referencia del repositorio.

## Interacción de las herramientas

El equipo desarrolla en VS Code y controla los cambios en GitHub mediante ramas y Pull Requests. Python procesa los datos y utiliza PyMongo para conectarse a MongoDB. Los análisis producen archivos CSV o JSON para Power BI. Jira se utiliza para organizar las historias y el avance.
