# Diagrama de clases

El diagrama UML presenta la estructura propuesta para **MoviData Panamá** y las relaciones entre sus clases principales. Separa los datos del negocio, el acceso a MongoDB y los análisis para que cada componente tenga una responsabilidad definida.

## Clases y responsabilidades

* **Tarjeta** : representa al usuario mediante su identificador, tipo de usuario y distrito. Una tarjeta puede estar asociada a varios viajes.

* **Viaje** : contiene los viajes de cada recorrido, como el modo de transporte, la ruta, el origen, el destino, la fecha, la duración y la tarifa.

* **DataLouder** : carga el archivo CSV y prepara los registros para convertirlos en objetos de tipo Viaje.

* **Viaje Repository** : define las operaciones para guardar, consultar y filtrar viajes. MongoViajeRepository implementa esta interfaz para trabajar con mongoDB.

* **Conexión Mongo** : centraliza la conexión a la base de datos mediante el patrón Singleton.

* **Estrategia Análisis** : establece una interface común para los análisis. Análisis demanda, análisis rutas y análisis recaudación, implementa esa interfaz como estrategia intercambiable.

* **Estrategia Factory** : crea la estrategia solicitada, mientras que Report Service coordina la consulta, el analisis y la generación del reporte.

* **Exportador Resultados**: se encarga de guardar los resultados para su uso posterior, por ejemplo, en Power BI.

<img width="1084" height="661" alt="WhatsApp Image 2026-11-17 at 7 24 36 PM" src="https://github.com/user-attachments/assets/71eb285e-957a-4463-98d9-a6fa97fe8a6e" />

_Figura 1. Diccionario de datos, modelo de almacenamiento y controles del conjunto de viajes_ .

# **Flujo general**

El DataLoader prepara los datos de viajes. El repositrio permite guardarlos o consultarlos en MongoDB, Luego, ReporteService solicita la estrategia de analisis mediante EstrategiaFactory, ejecuta el analisis sobre los datos y envia el resultado a ExportadorResultados.

Esta organizacion aplica los patrones **Repositry** , **Strategy** ,  **Factory** , **Method** , **Singleton** y facilita agregar analaisis o cambiar la forma de acceder a los datos sin concentrar toda la logica en una sola clase.

Los datos son sintéticos y se utilizan con fines académicos; no representan registros reales ni cifras oficiales del transporte público.