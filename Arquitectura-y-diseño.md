MoviData se organiza en capas para separar los datos del negocio, el acceso a MongoDB, los análisis y la presentación de resultados.

## Capas

1. **Configuración:** parámetros y conexión a MongoDB.
2. **Dominio:** entidades `Viaje` y `Tarjeta`, además de excepciones propias.
3. **Acceso a datos:** interfaz `IViajeRepository` e implementación `MongoViajeRepository`.
4. **Análisis:** estrategias intercambiables para demanda, rutas, perfiles y recaudación.
5. **Servicios:** coordinación de repositorio, estrategias y exportación.
