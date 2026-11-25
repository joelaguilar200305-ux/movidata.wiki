### Descripción del diccionario de datos

Esta documentación describe los **16 campos** del archivo Viajes_Movidata.csv. Para cada campo indica su tipo en Python y MongoDB, si es obligatorio, qué información representa, sus reglas de validacion, un ejemplo y la entidad del diagrama UML a la que pertenece: Viaje o Targeta.

<img width="1013" height="877" alt="WhatsApp Image 2026-11-17 at 7 25 14 PM" src="https://github.com/user-attachments/assets/a75f4cfe-a6b8-4474-9819-10c064fdb4c0" />

_Figura 1. Diccionario de datos, modelo de almacenamiento y controles del conjunto de viajes._

## Organización de MongoDB

Los viajes se almacenan e la base de datos movidata, dentro de la colección trips. Cada documento representa un viaje. para facilitar las consultas, se recomienda índices en card_id, boarding_datatime, route_line y transport_mode. La carga se realiza por lotes con insert_many.

## Tamaño y controles del dataset

El archivo CSV contiene **2,000,000 de viajes** y **120,000 tarjetas unicas** , generados con la semilla fija SEED = 2025. El conjunto cubre el periodo de junio a noviembre de 2024. Sus estadisticas incluyen una duracion promedio simulada de **23.7 minutos** y una recaudacion total simulada de **B/. 504,910.51** .

Los datos son sintéticos y se utilizan con fines académicos; no representan registros reales ni cifras oficiales del transporte público.