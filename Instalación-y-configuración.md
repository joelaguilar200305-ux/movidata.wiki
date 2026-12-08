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
