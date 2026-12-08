> Esta guía reúne los pasos documentados. La URI de MongoDB y cualquier contraseña deben permanecer en `.env` y no deben publicarse en la wiki ni en GitHub.

## Requisitos previos

- Python 3.12 o superior.
- Git.
- VS Code.
- Acceso al repositorio y a MongoDB Atlas.

## Obtener el código

```bash
git clone https://github.com/joelaguilar200305-ux/movidata.git
cd movidata
```

## Crear y activar el entorno virtual

En Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la activación del entorno, sigue la configuración indicada por las políticas de tu equipo o consulta al docente. No cambies políticas del sistema sin entender su alcance.

## Instalar dependencias

```bash
pip install -r requirements.txt
```

## Generar el conjunto de datos

El script original se conserva sin modificar. El resultado se guarda localmente en `data/` y no se versiona porque el CSV pesa cerca de 300 MB.

```powershell
New-Item -ItemType Directory -Force data
Set-Location data
python ..\scripts\generar_dataset_movidata.py
Set-Location ..
```

La semilla fija permite que cada integrante genere el mismo conjunto. La salida esperada documentada es `data/viajes_movidata.csv`, con 2,000,000 de viajes y 120,000 tarjetas.

## Configurar MongoDB Atlas

1. Crear o seleccionar el proyecto y clúster de Atlas del equipo.
2. Crear las credenciales de base de datos y autorizar las direcciones IP que necesiten conectarse.
3. Guardar la URI de conexión en `.env`, según los nombres que lea la configuración del proyecto.
4. Mantener `.env` fuera del control de versiones.
5. Comprobar la conexión desde el proyecto.

**Nombre de la variable de entorno que utiliza la versión actual:** 

**Nombre de la base de datos y colección:** `movidata.viajes` en la evidencia de ingesta.

> No incluir credenciales, URI completas ni capturas que las expongan.

---

# 5. Estructura del proyecto

La organización sigue una arquitectura por capas. Los módulos de código usan nombres en inglés y `snake_case`; las explicaciones de esta wiki están en español.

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

> La estructura refleja los archivos mencionados en las evidencias. Conviene compararla con la rama vigente de GitHub antes de usarla como árbol definitivo, porque algunas fuentes presentan variantes como `exceptions/` y `domain/exceptions.py`.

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
