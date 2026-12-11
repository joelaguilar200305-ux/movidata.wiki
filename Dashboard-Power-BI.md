# Dashboard en Power BI

El dashboard no se conecta a MongoDB. Lee los **22 archivos CSV y JSON** de la carpeta `exports/`, que genera Python con `python -m scripts.export_reports`.

```text
MongoDB Atlas -> Python (análisis) -> exports/ -> Power BI
```

## Archivo

**[COMPLETAR: nombre y ubicación del .pbix]**

## Fuentes de datos

| Página del dashboard | Archivos que usa |
| --- | --- |
| **[COMPLETAR: página 1]** | `demand_*.csv` |
| **[COMPLETAR: página 2]** | `profiles_*.csv` |
| **[COMPLETAR: página 3]** | `routes_*.csv` |
| **[COMPLETAR: página 4]** | `revenue_*.csv` |

## Cómo actualizar los datos

1. Ejecutar `python -m scripts.export_reports` para regenerar `exports/`.
2. En Power BI, abrir el `.pbix` y presionar **Actualizar**.
3. Si no encuentra los archivos: *Transformar datos → Configuración de origen de datos → Cambiar origen* y apuntar a la carpeta `exports/`.

> Rodrigo: completa las filas marcadas con las páginas y visuales reales del PR #26 y agrega capturas de pantalla.


---
[Volver al índice](Home) · Anterior: Manejo de excepciones y logging · Siguiente: Instalación y configuración
