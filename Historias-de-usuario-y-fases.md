El backlog tiene seis épicas, 16 historias y un total de 70 puntos estimados. Jira se organiza con las columnas Por hacer, En progreso y Hecho. La evidencia muestra cinco integrantes y dos sprints visibles al inicio de la planificación; las fechas de cada sprint son: 

## Fase 1 — Datos y dominio

| ID | Historia | Puntos | Prioridad | Evidencia resumida |
|---|---|---:|---|---|
| HU-01 | Crear el repositorio y la estructura por capas. | 3 | Alta | Se documentan carpetas, `requirements.txt`, `README.md`, `.gitignore`, commits y reglas de ramas/PR. |
| HU-02 | Configurar Jira para dar seguimiento al proyecto. | 2 | Media | Se documentan seis épicas, 16 historias, cinco integrantes y dos sprints iniciales. |
| HU-03 | Centralizar la conexión a MongoDB con Singleton. | 3 | Alta | Existe una guía de configuración de Atlas y VS Code; el estado del código Singleton se debe confirmar. |
| HU-04 | Generar dos millones de viajes con el script. | 2 | Alta | Se documenta la salida de 2,000,000 de viajes y 120,000 tarjetas con `SEED = 2025`. |
| HU-05 | Cargar y limpiar el CSV con `DataLoader`. | 5 | Alta | Se documentan validaciones, `DataLoadError`, tres pruebas y una validación de la colección. |
| HU-06 | Modelar las entidades `Viaje` y `Tarjeta`. | 3 | Media | Se documentan atributos, encapsulamiento y relación de tarjeta con varios viajes. |

## Fase 2 — Acceso y análisis inicial

| ID | Historia | Puntos | Prioridad | Evidencia resumida |
|---|---|---:|---|---|
| HU-07 | Insertar y consultar viajes mediante el repositorio. | 5 | Alta | Evidencia de paginación, inserción por lotes, conversión de documentos y objetos `Viaje`, excepciones, logging y pruebas simuladas/consultas reales. El PR conjunto con HU-08 figura abierto en la captura. |
| HU-08 | Filtrar viajes por modo, ruta, fecha y hora. | 3 | Media | Evidencia de filtros combinados, validación de parámetros y límites, y pruebas con MongoDB Atlas. El PR conjunto con HU-07 figura abierto en la captura. |
| HU-09 | Medir demanda por hora y día de la semana. | 8 | Alta | SCRUM-31 documenta un EDA de un millón de viajes y SCRUM-34 agrega horas pico y matriz hora-día. Las horas pico reportadas son 7, 8, 17 y 18. |
| — | Jerarquía de excepciones, logging y EDA. | — | — | SCRUM-29, SCRUM-30 y SCRUM-31 documentan trabajo adicional de soporte y exploración de datos. El EDA reporta que las horas 7, 8, 17 y 18 concentran el 68.88 % de los viajes; que estudiantes y jubilados pagan una tarifa promedio de 0.147 PAB frente a 0.295 PAB para usuarios regulares y turistas; y que los usuarios regulares representan el 68.27 % de los viajes. También reporta que Metro se concentra en las líneas 1 y 2, que Tarjeta Metro representa el 77.98 % de los medios de pago y que las distribuciones de distancia y duración están sesgadas a la derecha.

![Validación de filtros y consultas para HU-08](MoviData_Wiki_Borrador/assets/HU-08-evidencia.png)\n\n![Validación de filtros y consultas para HU-08](MoviData_Wiki_Borrador/assets/HU-08-evidencia.png) |

## Fase 3 — Análisis avanzado y visualización

| ID | Historia | Puntos | Prioridad | Evidencia resumida |
|---|---|---:|---|---|
| HU-10 | Identificar rutas y estaciones más transitadas. | 5 | Media | Evidencia de consultas de top 10 de rutas y orígenes; SCRUM-34 agrega top de destinos. |
| HU-11 | Calcular recaudación por modo, ruta y usuario. | 5 | Media | Evidencia de agregaciones y validación con un millón de viajes. |
| HU-12 | Crear una fábrica para seleccionar estrategias. | 3 | Media | `StrategyFactory` y `AnalysisResult` están documentados; en la evidencia inicial aún faltaba registrar estrategias. SCRUM-34 documenta su uso posterior para demanda, rutas y perfiles. |
| HU-13 | Coordinar reportes y exportarlos para Power BI. | 5 | Alta | Se documenta `ReportService`, resumen y CSV por modo; para un millón de viajes reporta 252,450.16 PAB y duración promedio de 23.7 minutos. SCRUM-34 documenta 22 exportaciones CSV/JSON. |
| HU-14 | Construir el tablero en Power BI. | 8 | Alta | La documentación acredita archivos preparados para el dashboard; estado del informe final:  |

## Fase final — Calidad y entrega

| ID | Historia | Puntos | Prioridad | Evidencia resumida |
|---|---|---:|---|---|
| HU-15 | Crear pruebas unitarias para las clases principales. | 5 | Media | Hay pruebas específicas descritas en HU-05 y SCRUM-34; el estado de la suite completa:  |
| HU-16 | Completar documentación técnica y manual de usuario. | 5 | Alta | Se proporcionaron documentos técnicos e informes de historias; ubicación final en el repositorio:  |

![Prueba simulada de inserción del repositorio para HU-07](MoviData_Wiki_Borrador/assets/HU-07-evidencia.png)

![Resultados de las consultas de rutas y orígenes para HU-10](MoviData_Wiki_Borrador/assets/HU-10-evidencia.png)

![Validación de resultados de recaudación para HU-11](MoviData_Wiki_Borrador/assets/HU-11-evidencia.png)