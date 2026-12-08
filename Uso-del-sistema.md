## Generar datos

```powershell
Set-Location data
python ..\scripts\generar_dataset_movidata.py
Set-Location ..
```

## Ejecutar el análisis exploratorio

```bash
python scripts/eda.py
```

El EDA documentado genera tablas y gráficos en `docs/`.

## Exportar reportes

Con el entorno virtual activo y `.env` configurado:

```bash
python -m scripts.export_reports
```

La evidencia de SCRUM-34 indica que, para un millón de viajes, la exportación tardó cerca de cuatro minutos y produjo 22 archivos en `exports/`. El tiempo puede variar según el equipo y la conexión.

## Consultar o filtrar viajes

**Comando de ejecución de consultas:** 

**Parámetros disponibles en la versión actual:** 
