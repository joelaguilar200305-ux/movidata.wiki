```text
movidata/
├── config/
│   └── mongo_connection.py         # Configuración y conexión a MongoDB (Singleton)
├── domain/
│   ├── trip.py                    # Entidad Trip
│   ├── card.py                    # Entidad Card
│   └── exceptions.py              # Jerarquía de excepciones (AppError)
├── repositories/
│   ├── i_trip_repository.py       # Contrato del repositorio
│   └── mongo_trip_repository.py   # Implementación para MongoDB
├── analysis/
│   ├── i_analysis_strategy.py     # Interfaz de análisis
│   ├── analysis_result.py        # Resultado común
│   ├── demand_analysis.py
│   ├── routes_analysis.py
│   ├── profiles_analysis.py
│   ├── revenue_analysis.py
│   └── strategy_factory.py
├── services/
│   └── report_service.py         # Coordinación y exportación de reportes
├── utils/
│   ├── data_loader.py            # Lectura y limpieza del CSV
│   └── logging_config.py         # Configuración de registros
├── scripts/
│   ├── generar_dataset_movidata.py
│   ├── export_reports.py
│   └── eda.py
├── data/                         # Datos locales, excluidos de Git
├── exports/                      # Resultados locales, excluidos de Git
├── docs/                         # Documentación y resultados del EDA
├── tests/                        # Pruebas y validaciones
├── MOVIDATA.pbix                 # Dashboard de Power BI
├── load_to_mongo.py              # Carga progresiva del CSV a Atlas
├── .gitignore
├── requirements.txt
└── README.md
```
| Carpeta | Responsabilidad |
|---|---|
| `config/` | Parámetros y conexión con la base de datos. |
| `domain/` | Entidades y excepciones del dominio. |
| `repositories/` | Contrato e implementación del acceso a datos. |
| `analysis/` | Estrategias de demanda, rutas, perfiles y recaudación. |
| `services/` | Coordinación de procesos y generación de reportes. |
| `utils/` | Carga de datos, registro de eventos y utilidades. |
| `scripts/` | Generación de datos, análisis exploratorio y exportación. |
| `data/` | Conjunto local; no se sube al repositorio. |
| `exports/` | Archivos de salida; no se suben al repositorio. |
| `tests/` | Pruebas unitarias y validaciones. |
| `docs/` | Documentación del EDA y materiales de apoyo. |
