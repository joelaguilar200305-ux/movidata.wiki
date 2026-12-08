```text
Script generador
      ↓
CSV local en data/
      ↓
DataLoader: lectura, limpieza y validación
      ↓
MongoDB: colección de viajes
      ↓
Repositorio: consultas y filtros
      ↓
Estrategias de análisis
      ↓
ReportService / export_reports.py
      ↓
CSV y JSON en exports/
      ↓
Power BI
```

## Pasos

1. `generar_dataset_movidata.py` produce el archivo sintético.
2. `DataLoader` lee el CSV y valida sus registros.
3. El repositorio inserta o consulta los viajes en MongoDB.
4. Las estrategias calculan demanda, rutas, perfiles o recaudación.
5. El servicio o script de exportación guarda resultados CSV/JSON en `exports/`.
6. Power BI importa esos resultados para construir el tablero.

El proceso documentado se ejecuta localmente; GitHub guarda el código y la documentación, no el dataset grande ni las exportaciones.
