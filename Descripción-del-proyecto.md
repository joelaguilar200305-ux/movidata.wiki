## Propósito

MoviData representa una operadora ficticia de transporte público en Panamá. El proyecto permite analizar viajes del Metro y las rutas troncales de Metrobus para explorar cómo se distribuye la movilidad y apoyar decisiones de planificación.

## Objetivos

- Generar, cargar y limpiar un conjunto de viajes.
- Almacenar y consultar los datos mediante MongoDB.
- Medir la demanda por hora y día de la semana.
- Identificar rutas, orígenes y destinos con mayor cantidad de viajes.
- Calcular la recaudación por modo de transporte, ruta y tipo de usuario.
- Exportar los resultados para visualizarlos en Power BI.

## Alcance y fuente de los datos

El conjunto se genera de forma sintética mediante un script de Python con semilla fija `SEED = 2025`. El archivo local documentado contiene 2,000,000 de viajes y 120,000 tarjetas. Los análisis y la colección de MongoDB descritos en algunas evidencias utilizan un subconjunto de 1,000,000 de viajes.

Los datos son simulados y se utilizan con fines académicos. No representan registros ni cifras oficiales del transporte público de Panamá.