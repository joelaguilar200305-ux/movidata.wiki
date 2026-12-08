```text
movidata/
├── config/
│   └── conexion_mongo.py          # Configuración y conexión a MongoDB
├── domain/
│   ├── viaje.py                   # Entidad Viaje
│   └── tarjeta.py                 # Entidad Tarjeta
├── repositories/
│   ├── i_viaje_repository.py      # Contrato del repositorio
│   └── mongo_viaje_repository.py  # Implementación para MongoDB
├── analysis/
│   ├── i_analysis_strategy.py     # Interfaz de análisis
│   ├── analysis_result.py        # Resultado común
│   ├── demand_analysis.py
│   ├── routes_analysis.py
│   ├── profiles_analysis.py
│   └── strategy_factory.py
├── services/
│   └── reporte_service.py        # Coordinación y exportación de reportes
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
