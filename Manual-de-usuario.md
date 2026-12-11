# Manual de usuario

Este manual explica cómo instalar y usar MoviData Panamá, paso a paso. Está dirigido a quien va a **usar** el proyecto, no a modificarlo.

## 1. ¿Qué hace el sistema?

MoviData Panamá analiza 1,000,000 de viajes del Metro y el Metrobus guardados en MongoDB Atlas. Calcula la demanda por hora y día, los perfiles de usuario, las rutas más transitadas y la recaudación, guarda los resultados en archivos CSV y JSON, y los muestra en un tablero de Power BI.

El recorrido completo es:

```text
CSV  ->  MongoDB Atlas  ->  Python (análisis)  ->  carpeta exports/  ->  Power BI
```

## 2. Requisitos previos

| Requisito | Detalle |
| --- | --- |
| Python | Versión 3.14 (https://www.python.org/downloads/) |
| Git | https://git-scm.com/downloads |
| Visual Studio Code | Opcional, recomendado (https://code.visualstudio.com/) |
| Power BI Desktop | Gratuito, solo Windows (https://powerbi.microsoft.com/desktop/) |
| MongoDB Atlas | La cadena de conexión que entrega el líder técnico del equipo |
| Internet | Necesario para conectarse a Atlas y para instalar las dependencias |

## 3. Instalación

Abre una terminal de PowerShell y ejecuta estos comandos, uno por uno.

Clonar el repositorio:

```powershell
git clone https://github.com/joelaguilar200305-ux/movidata.git
```

```powershell
cd movidata
```

Crear el entorno virtual:

```powershell
python -m venv .venv
```

Activarlo. Al terminar debe aparecer `(.venv)` al inicio de la línea:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instalar las dependencias:

```powershell
python -m pip install -r requirements.txt
```

## 4. Configuración

La conexión a MongoDB Atlas se configura en un archivo llamado `.env`, en la carpeta principal del proyecto. Este archivo contiene credenciales privadas: **no se sube a GitHub ni se comparte**.

1. Crea un archivo nuevo llamado `.env` en la carpeta `movidata`.
2. Escribe estas tres líneas, reemplazando la primera por la cadena de conexión que te dio el líder técnico (en Atlas se obtiene en *Connect → Drivers*):

```dotenv
MONGODB_URI=TU_CADENA_DE_CONEXION_DE_ATLAS
MONGODB_DATABASE=movidata
MONGODB_COLLECTION=viajes
```

3. Guarda el archivo.

## 5. Datos

Los 1,000,000 de viajes ya están cargados en Atlas, así que **no necesitas cargarlos de nuevo**. Para comprobar que la conexión funciona y ver los datos:

```powershell
python -m tests.probar_repository
```

Debe mostrar 5 viajes y los totales por modo de transporte (Metrobus 550,533 y Metro 449,467). Si aparece un error de conexión, revisa la sección de solución de problemas.

El dataset es sintético: lo genera el script `scripts/generar_dataset_movidata.py` y se carga a Atlas con `load_to_mongo.py`. El clúster gratuito de Atlas tiene 512 MB, por eso la base se mantiene en 1,000,000 de registros y no se hacen nuevas cargas masivas.

## 6. Ejecutar los análisis y exportar los resultados

Con el entorno activo y el archivo `.env` configurado, ejecuta:

```powershell
python -m scripts.export_reports
```

El proceso lee los viajes por páginas, ejecuta los cuatro análisis (demanda, perfiles, rutas y recaudación) y escribe una línea `Archivo generado:` por cada archivo. Con 1,000,000 de viajes tarda unos minutos, así que espera a que termine sin cerrar la terminal.

Al final, la carpeta `exports/` contiene 22 archivos:

| Prefijo | Contenido |
| --- | --- |
| `demand_` | Viajes por hora y por día, horas pico y mapa de calor hora por día |
| `profiles_` | Viajes por modo, tipo de usuario y distrito |
| `routes_` | Rutas, orígenes y destinos más transitados |
| `revenue_` | Recaudación por modo, día, tipo de usuario y ruta |
| `*.json` | Resultado completo de cada análisis |

Estos archivos no se suben a GitHub: se entregan al equipo de Power BI en un archivo zip.

## 7. Abrir el tablero en Power BI

1. Abre **Power BI Desktop**.
2. Abre el archivo del tablero (`.pbix`): `MOVIDATA.pbix`, en la carpeta principal del repositorio.
3. Si Power BI no encuentra los datos, ve a *Inicio → Transformar datos → Configuración de origen de datos*, elige **Cambiar origen** y selecciona la carpeta `exports/` de tu computador.
4. Presiona **Actualizar** en la pestaña *Inicio* para cargar los archivos más recientes.

### Cómo interpretar el tablero

| Visualización | Qué muestra |
| --- | --- |
| Tarjetas superiores | Total de viajes (1,000,000), recaudación total (252,450.16 PAB), hora pico (17:00) y día pico (Saturday) |
| Botones de densidad (hora, día, zona) | Filtran por nivel Alta, Media o Baja |
| Botones de transporte | Filtran por Metro o Metrobus |
| Mapa de calor interactivo | Dónde se concentran los viajes en el mapa de Panamá |
| Demanda por hora | Viajes de cada hora del día |
| Demanda por día | Viajes de cada día de la semana |
| Rutas más utilizadas | Ranking de rutas con más viajes |
| Recaudación por transporte | Reparto de los ingresos entre Metro y Metrobus |

Más detalle en la página [Dashboard en Power BI](Dashboard-Power-BI).

Los gráficos son interactivos: al hacer clic en una barra o en un filtro, el resto del tablero se ajusta.

## 8. Ejecutar las pruebas

Para verificar que el código funciona (no necesita internet ni Atlas):

```powershell
python -m pytest
```

## 9. Solución de problemas

| Problema | Causa probable | Solución |
| --- | --- | --- |
| `The DNS query name does not exist: _mongodb._tcp...` | No hay internet o el DNS no resuelve Atlas | Reconecta el Wi-Fi o usa los datos del celular, y vuelve a ejecutar |
| `No se pudo conectar con MongoDB` | `.env` ausente o con la cadena de conexión incorrecta | Revisa que `.env` exista en la carpeta principal y que `MONGODB_URI` sea correcta |
| `ModuleNotFoundError` | El entorno virtual no está activo o faltan dependencias | Activa el entorno (`.\.venv\Scripts\Activate.ps1`) y ejecuta `python -m pip install -r requirements.txt` |
| PowerShell no deja activar el entorno | Política de ejecución de scripts | Ejecuta `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` y vuelve a intentar |
| `La escritura esta deshabilitada por seguridad` | La escritura en Atlas está bloqueada a propósito | Es el comportamiento esperado; el sistema solo lee datos |
| La carpeta `exports/` está vacía | La exportación no terminó o falló | Vuelve a ejecutar `python -m scripts.export_reports` y revisa los mensajes |
| Power BI muestra datos vacíos | La ruta de `exports/` cambió | Cambia el origen de datos (paso 3 de la sección 7) y actualiza |

## 10. ¿Dónde pedir ayuda?

Abre un issue en https://github.com/joelaguilar200305-ux/movidata o escribe al líder técnico del equipo, Yoel Aguilar.


**Ver también:** [Uso del sistema](Uso-del-sistema), la guía de uso complementaria del equipo.

